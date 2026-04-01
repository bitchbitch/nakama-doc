# Nakama 服务器架构概述

## 项目简介

**Nakama** 是一个开源的分布式游戏服务器后端，专为社交和实时多人游戏设计。它提供了完整的后端服务，包括用户认证、实时多人游戏、聊天、排行榜、存储系统等功能。

- **版本**: 3.0.0+
- **许可证**: Apache 2.0
- **开发语言**: Go
- **官方文档**: https://heroiclabs.com/docs

---

## 整体架构

Nakama 采用模块化设计，核心架构可分为四个层次：

```
┌─────────────────────────────────────────────────────────────┐
│                    协议接入层 (Protocol Layer)               │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  gRPC    │  │ HTTP/REST│  │ WebSocket│  │   rUDP   │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    业务逻辑层 (Business Logic)               │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Pipeline │  │  Match   │  │  Party   │  │ Leaderboard│   │
│  │ 消息管道  │  │  匹配系统 │  │  组队系统 │  │  排行榜   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Session  │  │  Tracker │  │  Router  │  │  Runtime │    │
│  │ 会话管理  │  │ 状态追踪  │  │ 消息路由  │  │ 运行时   │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    数据存储层 (Data Storage)                 │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │PostgreSQL│  │  Redis   │  │  Bluge   │                  │
│  │ 主数据库  │  │ 缓存层   │  │ 全文索引  │                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 服务器启动流程

Nakama 服务器的启动流程在 `main.go` 中定义，组件按以下顺序初始化：

```go
// 1. 基础组件
metrics := server.NewLocalMetrics(logger, startupLogger, db, config)

// 2. 会话与状态管理
sessionRegistry := server.NewLocalSessionRegistry(metrics)
statusRegistry := server.NewLocalStatusRegistry(logger, config, sessionRegistry)
tracker := server.StartLocalTracker(logger, config, sessionRegistry, statusRegistry, metrics, jsonpbMarshaler)

// 3. 消息路由
router := server.NewLocalMessageRouter(sessionRegistry, tracker, metrics)

// 4. 游戏系统组件
matchRegistry := server.NewLocalMatchRegistry(...)
matchmaker := server.NewLocalMatchmaker(...)
partyRegistry := server.NewLocalPartyRegistry(...)

// 5. 运行时系统
runtime, err := server.NewRuntime(ctx, ...)

// 6. 消息处理管道
pipeline := server.NewPipeline(logger, config, db, jsonpbMarshaler, jsonpbUnmarshaler, ...)

// 7. 服务器启动
apiServer := server.StartApiServer(...)
consoleServer := server.StartConsoleServer(...)
socketServer := server.StartSocketServer(...)
```

---

## 核心组件概览

| 组件 | 文件 | 职责 | 关键特性 |
|------|------|------|----------|
| **SessionRegistry** | `session_registry.go` | 管理所有活跃客户端会话 | 线程安全的会话存储，支持批量操作 |
| **Tracker** | `tracker.go` | 追踪用户在线状态和 Presence | Stream 概念，双索引结构 |
| **MatchRegistry** | `match_registry.go` | 管理权威匹配（Authoritative Match） | 支持标签索引，Bluge 全文搜索 |
| **Matchmaker** | `matchmaker.go` | 玩家配对系统 | 复杂查询匹配，属性过滤 |
| **PartyRegistry** | `party_registry.go` | 组队系统管理 | 开放/隐藏队伍，申请加入机制 |
| **Pipeline** | `pipeline.go` | 消息处理管道 | 协调所有实时消息处理 |
| **MessageRouter** | `message_router.go` | 消息路由分发 | 延迟序列化优化 |
| **LeaderboardCache** | `leaderboard_cache.go` | 排行榜缓存管理 | 支持动态和赛季排行榜 |
| **Runtime** | `runtime.go` | 运行时扩展系统 | 支持 Go/Lua/JavaScript |

---

## 通信协议支持

Nakama 支持多种通信协议，满足不同客户端需求：

### 1. gRPC (端口: 7349)
- 高性能二进制协议
- 自动生成客户端代码
- 支持流式调用

### 2. HTTP/REST + JSON (端口: 7350)
- 基于 gRPC-Gateway 自动生成
- 兼容所有 gRPC 服务
- 便于调试和测试

### 3. WebSocket (端口: 7350)
- 实时双向通信
- 用于游戏实时消息
- 支持二进制和文本帧

### 4. rUDP (端口: 7350)
- 可靠的 UDP 传输
- 低延迟游戏数据
- 基于 WebRTC 数据通道

---

## Stream 模式

Nakama 使用 **Stream** 概念来组织 Presence 追踪，支持 8 种流模式：

```go
const (
    StreamModeNotifications    uint8 = 0  // 通知流
    StreamModeStatus           uint8 = 1  // 状态流（好友在线状态）
    StreamModeChannel          uint8 = 2  // 频道聊天流
    StreamModeGroup            uint8 = 3  // 群组聊天流
    StreamModeDM               uint8 = 4  // 私聊流
    StreamModeMatchRelayed     uint8 = 5  // 中继匹配流
    StreamModeMatchAuthoritative uint8 = 6 // 权威匹配流
    StreamModeParty            uint8 = 7  // 队伍流
)
```

每个 Stream 由四个字段唯一标识：
- **Mode**: 流模式（上述 8 种之一）
- **Subject**: 主体 ID（如用户 ID、匹配 ID）
- **Subcontext**: 子上下文（如频道名称）
- **Label**: 标签（用于额外分类）

---

## 关键设计决策

### 1. 接口抽象
核心组件都定义了接口，便于测试和扩展：
- `SessionRegistry` / `LocalSessionRegistry`
- `Tracker` / `LocalTracker`
- `MessageRouter` / `LocalMessageRouter`

### 2. 双索引结构
Tracker 使用双索引实现高效的 Presence 查询：
- `presencesByStream`: 按 Stream 索引，快速查找某流中的所有用户
- `presencesBySession`: 按 Session 索引，快速查找某用户的所有流

### 3. 异步事件处理
大量使用 Go Channel 进行异步事件处理，避免阻塞主流程：
- Tracker 的 `presenceEventsCh`
- MatchRegistry 的 `stoppedCh`
- Matchmaker 的 `entriesCh`

### 4. 延迟序列化
MessageRouter 采用延迟序列化策略，只在需要时才将消息序列化为字节，减少内存分配。

### 5. Bluge 全文索引
使用 Bluge 搜索引擎为 MatchRegistry、PartyRegistry 和 Matchmaker 提供高效的标签查询和属性过滤。

---

## 扩展性设计

Nakama 提供了强大的扩展机制：

### 1. 钩子系统（Hooks）
- **Before Hooks**: 在操作前执行，可修改或拒绝请求
- **After Hooks**: 在操作后执行，用于触发副作用
- 支持 100+ 种钩子类型

### 2. 运行时模块（Runtime Modules）
- **Go 模块**: 编译为共享库，性能最佳
- **Lua 模块**: 轻量级脚本，热重载
- **JavaScript 模块**: 基于 Otto 引擎，易上手

### 3. 权威匹配（Authoritative Match）
开发者可以完全控制匹配逻辑，实现复杂的游戏服务器逻辑。

---

## 总结

Nakama 的架构设计体现了以下特点：

1. **模块化**: 清晰的组件边界，易于理解和维护
2. **高性能**: 双索引、延迟序列化、异步处理等优化
3. **可扩展**: 接口抽象、钩子系统、多运行时支持
4. **多协议**: 同时支持 gRPC、HTTP、WebSocket、rUDP
5. **实时性**: 基于 Stream 的 Presence 系统，适合实时游戏

接下来的文档将深入介绍各个核心组件的详细设计。
