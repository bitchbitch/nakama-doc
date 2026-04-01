# AWS GameLift 集成指南（第2部分）：Nakama + GameLift 集成方案

> 本文档基于 Nakama v3.37.0 + AWS GameLift Servers 编写  
> 官方集成插件：`github.com/heroiclabs/nakama-gamelift/fleetmanager`

---

## 目录

1. [集成架构总览](#1-集成架构总览)
2. [Nakama 在集成中的角色](#2-nakama-在集成中的角色)
3. [GameLift 插件的功能边界](#3-gamelift-插件的功能边界)
4. [集成原理：Nakama Fleet Manager 接口](#4-集成原理nakama-fleet-manager-接口)
5. [状态同步机制：SNS + SQS](#5-状态同步机制sns--sqs)
6. [Fleet Manager API 详解](#6-fleet-manager-api-详解)
7. [状态同步 RPC 接口](#7-状态同步-rpc-接口)
8. [匹配与游戏会话创建流程](#8-匹配与游戏会话创建流程)
9. [完整流程时序图](#9-完整流程时序图)
10. [参考资源](#10-参考资源)

---

## 1. 集成架构总览

```
┌──────────┐     ┌──────────────┐     ┌────────────────┐     ┌──────────────────┐
│          │     │              │     │                │     │                  │
│  玩家客户端│────►│ Nakama 服务器 │────►│  GameLift API  │────►│  GameLift Fleet  │
│  (Unity/  │     │  (独立部署)   │     │  (放置队列)     │     │  (Headless Server)│
│  Unreal)  │     │              │     │                │     │                  │
│          │◄────│              │◄────│  SNS → SQS     │◄────│                  │
└──────────┘     └──────┬───────┘     └────────────────┘     └──────────────────┘
                        │
                        ▼
                 ┌──────────────┐
                 │  Aurora RDS  │
                 │  PostgreSQL  │
                 └──────────────┘
```

### 通信方式说明

| 通信链路 | 方向 | 协议 | 说明 |
|---------|------|------|------|
| 客户端 → Nakama | 双向 | gRPC / WebSocket | 账户、匹配、通知 |
| Nakama → GameLift API | 请求/响应 | HTTPS (AWS SDK) | 创建/查询/加入游戏会话 |
| GameLift → SNS → SQS | 异步事件 | AWS 消息服务 | 会话状态变更通知 |
| Nakama → SQS | 轮询 | HTTPS (AWS SDK) | 读取事件通知 |
| 客户端 → Headless Server | 双向 | TCP/UDP | 游戏内实时通信 |
| Headless Server → Nakama | RPC | gRPC | 状态上报 |

---

## 2. Nakama 在集成中的角色

### Nakama 负责的部分（"元游戏"层面）

```
✅ 玩家身份认证与授权
✅ 社交系统（好友、群组、聊天）
✅ 匹配系统（Matchmaker）
✅ 数据持久化（存档、道具、货币）
✅ 排行榜
✅ 战斗结算（接收结果、发放奖励）
✅ 游戏会话状态记录（IP/端口/玩家数）
✅ 充值与内购（IAP）
✅ 运营功能（公告、活动、礼包）
```

### Nakama 不负责的部分（"游戏内"层面）

```
❌ 帧同步/状态同步（由 Headless Server 负责）
❌ 物理引擎计算（由 Headless Server 负责）
❌ 碰撞检测（由 Headless Server 负责）
❌ 游戏画面渲染（由客户端负责）
```

---

## 3. GameLift 插件的功能边界

### 插件 ≠ Headless Server

这是一个常见的误解。它们是**完全独立**的两个东西：

```
Nakama 插件（.so 文件）
  ├── 跑在 Nakama 进程内部
  ├── 用 Go 语言编写
  ├── 告诉 Nakama "如何与 GameLift API 通信"
  └── 编译后放入 Nakama 的 data/modules/ 目录

Headless Server（可执行文件）
  ├── 跑在 GameLift 托管的 EC2 实例上
  ├── 用 Unity/Unreal/Godot 的 Dedicated Server Build 导出
  ├── 包含你的游戏战斗逻辑
  └── 打包为 ZIP 上传到 S3，由 GameLift 部署
```

### 插件实际做的事

```
1. 注册 Fleet Manager（让 Nakama 能调用 GameLift API）
2. 监听 SQS 队列（接收 GameLift 的事件通知）
3. 提供 RPC 端点（让 Headless Server 向 Nakama 报告状态）
4. 在匹配成功后，自动调用 Fleet Manager 分配游戏服务器
5. 将游戏会话元数据持久化到 Nakama 数据库
```

### 插件之外需要做的事

```
插件之外还需要你做的：
├── 编写 Headless Server 的游戏逻辑（Unity/Unreal/Godot 项目）
├── 在 AWS 控制台创建各种资源（RDS、SNS、SQS、GameLift 等）
├── 配置 Headless Server 的生命周期回调
└── 在客户端实现连接 Headless Server 的逻辑
```

---

## 4. 集成原理：Nakama Fleet Manager 接口

### 什么是 Fleet Manager？

Fleet Manager 是 Nakama v3.21+ 引入的一个**抽象接口**，用于统一管理不同平台的游戏服务器会话。

```go
// Nakama 定义了通用的 Fleet Manager 接口
type FleetManager interface {
    Create(...)   // 创建游戏会话
    List(...)     // 查询游戏会话
    Get(...)      // 获取单个会话详情
    Join(...)     // 玩家加入会话
    Delete(...)   // 删除会话记录
}
```

### GameLift 插件实现了这个接口

```go
// nakama-gamelift/fleetmanager 包实现了这个接口
// 内部通过 AWS SDK 调用 GameLift API

fm, err := fleetmanager.NewGameLiftFleetManager(ctx, logger, db, initializer, nk, cfg)
initializer.RegisterFleetManager(fm)  // 注册到 Nakama
```

注册后，在任何地方都可以通过 `nk.GetFleetManager()` 获取实例使用。

### 为什么这样设计？

这意味着你可以**替换底层实现**而不改业务代码：
- 今天用 GameLift → 用 GameLift 插件
- 明天换自己托管 → 写一个自托管的 Fleet Manager 实现
- 后天用 Azure PlayFab → 写一个 PlayFab 的实现

业务代码只需要调用 `fm.Create()`、`fm.Join()` 等通用方法。

---

## 5. 状态同步机制：SNS + SQS

### 为什么需要状态同步？

Nakama 和 GameLift 是两个独立系统，各自维护自己的状态。需要一种机制让它们保持同步：

```
问题：Nakama 怎么知道 GameLift 上的会话创建成功了？
答案：通过 SNS → SQS 异步通知链路
```

### 通知链路

```
GameLift 创建/更新游戏会话
        │
        ▼
GameLift 发送事件到 SNS 主题（FIFO）
  ├── 事件类型：Game Session Placement
  ├── 包含：会话 ID、状态、IP/端口、所在实例信息
  └── 名称：fleet-game-session-placement.fifo
        │
        ▼
SNS 将事件转发到 SQS 队列（FIFO）
  └── 名称：fleet-placement-events.fifo
        │
        ▼
Nakama 插件后台轮询 SQS 队列
  ├── 读取新消息
  ├── 解析事件内容
  ├── 更新本地数据库中的会话状态
  └── 删除已处理的消息
```

### 为什么用 FIFO？

FIFO（先进先出）保证事件按顺序处理，避免状态不一致。例如：
- 会话创建事件 → 会话终止事件，必须按顺序处理

### 为什么 Nakama 不直接调 API 轮询？

- GameLift API 有请求频率限制（Rate Limit）
- SQS 长轮询更高效、延迟更低
- 事件驱动比轮询更实时

---

## 6. Fleet Manager API 详解

### 6.1 Create — 创建游戏会话（异步）

```go
err := fm.Create(
    ctx,
    10,                      // maxPlayers: 最大玩家数
    []string{"user123"},     // playerIds: 预留的玩家列表（可选）
    nil,                     // latencies: 各区域延迟数据（可选）
    map[string]any{          // metadata: 自定义元数据（可选）
        "mode": "team-deathmatch",
        "map": "desert",
    },
    callback,                // 创建完成的回调函数
)
```

**回调函数签名：**

```go
callback := func(
    status runtime.FmCreateStatus,       // 创建状态
    instanceInfo *runtime.InstanceInfo,   // 会话信息（成功时有值）
    sessionInfo []*runtime.SessionInfo,   // 玩家会话信息（成功时有值）
    metadata map[string]any,              // 元数据
    createErr error,                      // 错误信息（失败时有值）
) {
    switch status {
    case runtime.CreateSuccess:
        // 创建成功，instanceInfo 包含 IP/端口等信息
        logger.Info("游戏会话创建成功: %v", instanceInfo)
    case runtime.CreateTimeout:
        // 30秒超时，没有可用资源
        logger.Warn("游戏会话创建超时")
    case runtime.CreateFailed:
        // 创建失败
        logger.Error("游戏会话创建失败: %v", createErr)
    }
}
```

**重要：Create 是异步操作！** 提交请求后立即返回，结果通过回调通知。这因为 GameLift 可能需要启动新实例（冷启动需要几十秒）。

### 6.2 List — 查询游戏会话

```go
// 查询语法示例
query := "+value.playerCount:<=5"  // 当前玩家数不超过5的会话
limit := 10                         // 最多返回10条
cursor := ""                        // 分页游标

instances, nextCursor, err := fm.List(ctx, query, limit, cursor)
```

**常用查询语法：**

| 查询条件 | 说明 |
|---------|------|
| `+value.playerCount:2` | 当前玩家数等于 2 |
| `+value.playerCount:<=5` | 当前玩家数不超过 5 |
| `+value.maxPlayers:10` | 最大玩家数为 10 |
| `+value.mode:team-deathmatch` | 游戏模式为团队死斗 |

**注意：** List 查询的是 **Nakama 本地数据库** 中的记录，不是直接查 GameLift。这是为了性能考虑。

### 6.3 Get — 获取单个会话详情

```go
instance, err := fm.Get(ctx, "<GameSession ARN>")
// 返回：IP、端口、当前玩家数、最大玩家数、元数据等
```

### 6.4 Join — 玩家加入会话

```go
joinInfo, err := fm.Join(
    ctx,
    "<GameSession ARN>",                    // 目标会话
    []string{"user123", "user456"},         // 要加入的玩家 ID 列表
    map[string]string{                      // 每个玩家的自定义数据
        "user123": "player-data-1",
        "user456": "player-data-2",
    },
)
// 返回每个玩家的连接信息：IP、端口、Player Session ID
```

### 6.5 Delete — 删除会话记录

```go
err := fm.Delete(ctx, "<GameSession ARN>")
// 从 Nakama 数据库中删除对应的会话记录
// 通常在 GameLift 会话终止时调用
```

---

## 7. 状态同步 RPC 接口

Headless Server 需要调用以下 RPC 来保持 Nakama 的状态同步。

### 7.1 update_instance_info — 更新会话信息

**调用时机：** 玩家加入/离开、自定义属性变更时

**请求格式：**

```json
{
  "id": "<GameSession ARN>",
  "playerCount": 5,
  "metadata": {
    "GameSessionData": "自定义数据字符串",
    "GameSessionName": "会话名称",
    "GameProperties": {
      "mode": "team-deathmatch",
      "map": "desert"
    }
  }
}
```

**RPC ID：** `update_instance_info`

**调用方式（从 Headless Server）：**

```csharp
// Unity Headless Server 示例
var payload = JsonUtility.ToJson(new {
    id = gameSessionId,
    playerCount = currentPlayers,
    metadata = new {
        GameSessionData = customData,
        GameSessionName = sessionName,
        GameProperties = new { mode = "tdm", map = "desert" }
    }
});
// 使用 Nakama SDK 调用 RPC
await client.RpcAsync("update_instance_info", payload);
```

### 7.2 delete_instance_info — 删除会话信息

**调用时机：** 游戏会话终止时（在 `OnProcessTerminate` 中调用）

**请求格式：**

```json
{
  "id": "<GameSession ARN>"
}
```

**RPC ID：** `delete_instance_info`

---

## 8. 匹配与游戏会话创建流程

### 典型实现模式

```go
// 注册匹配成功后的处理函数
initializer.RegisterMatchmakerMatched(matchmakerMatchedHandler)

func matchmakerMatchedHandler(ctx context.Context, logger runtime.Logger,
    db *sql.DB, nk runtime.NakamaModule, entries []runtime.MatchmakerEntry) (string, error) {

    fm, err := nk.GetFleetManager()
    if err != nil {
        return "", err
    }

    // 1. 提取匹配到的玩家 ID
    playerIds := make([]string, 0)
    for _, entry := range entries {
        playerIds = append(playerIds, entry.GetPresence().GetUserId())
    }

    // 2. 先查找是否有可加入的现有会话
    instances, _, err := fm.List(ctx, "+value.playerCount:<=5", 1, "")
    if err == nil && len(instances) > 0 {
        // 找到了，直接加入
        sessionInfos, err := fm.Join(ctx, instances[0].GetId(), playerIds, nil)
        if err != nil {
            return "", err
        }
        // 通知玩家连接信息
        notifyPlayers(ctx, nk, logger, playerIds, sessionInfos)
        return "", nil
    }

    // 3. 没有可用会话，创建新的（异步）
    err = fm.Create(ctx, 10, playerIds, nil, nil,
        func(status runtime.FmCreateStatus, instanceInfo *runtime.InstanceInfo,
            sessionInfos []*runtime.SessionInfo, metadata map[string]any, createErr error) {

            if createErr != nil {
                logger.Error("创建会话失败: %v", createErr)
                // 通知匹配失败
                return
            }
            // 创建成功，通知玩家
            notifyPlayers(ctx, nk, logger, playerIds, sessionInfos)
        })

    return "", err
}

// 通知玩家连接信息
func notifyPlayers(ctx context.Context, nk runtime.NakamaModule,
    logger runtime.Logger, playerIds []string, sessionInfos []*runtime.SessionInfo) {

    for i, playerId := range playerIds {
        if i >= len(sessionInfos) {
            break
        }
        si := sessionInfos[i]
        content := map[string]interface{}{
            "ip":                  si.GetIpAddress(),
            "port":                si.GetPort(),
            "player_session_id":   si.GetSessionId(),
        }
        nk.NotificationSend(ctx, playerId, "game_server_ready", content, 1, "", true)
        logger.Info("通知玩家 %s 连接 %s:%d", playerId, si.GetIpAddress(), si.GetPort())
    }
}
```

---

## 9. 完整流程时序图

```
客户端A          客户端B          Nakama          GameLift          SNS/SQS          Headless
  │                │                │                │                │                │
  │──匹配请求──────►│                │                │                │                │
  │                │──匹配请求──────►│                │                │                │
  │                │                │                │                │                │
  │                │                │──fm.List()────►│                │                │
  │                │                │◄──(无可用会话)──│                │                │
  │                │                │                │                │                │
  │                │                │──fm.Create()──►│                │                │
  │                │                │  (提交放置请求) │                │                │
  │                │                │                │                │                │
  │                │                │                │──启动服务器────►│                │
  │                │                │                │◄──就绪通知──────│                │
  │                │                │                │                │                │
  │                │                │                │──事件通知──────►│                │
  │                │                │                │  (SNS → SQS)   │                │
  │                │                │                │                │                │
  │                │                │◄──轮询 SQS──────│                │                │
  │                │                │ (更新本地DB)   │                │                │
  │                │                │                │                │                │
  │                │                │──fm.Join()────►│                │                │
  │                │                │◄──PlayerSession│                │                │
  │                │                │                │                │                │
  │◄──通知(ip:port)│                │                │                │                │
  │                │◄──通知(ip:port)│                │                │                │
  │                │                │                │                │                │
  │═══════════════════════════════════════════════════════════════════════► (直连游戏)
  │                │═══════════════════════════════════════════════════════► (直连游戏)
  │                │                │                │                │                │
  │                │                │                │                │◄──update_rpc──│
  │                │                │◄──(更新DB)─────│                │  (玩家数变更)  │
  │                │                │                │                │                │
  │═══════════════════════════════════════════════════════════════════════► (游戏进行中)
  │                │                │                │                │                │
  │                │                │                │                │◄──delete_rpc──│
  │                │                │◄──(清理DB)─────│                │  (游戏结束)    │
  │                │                │                │◄──终止进程──────│                │
  │                │                │                │──fm.Delete()──►│                │
  │                │                │                │                │                │
```

---

## 10. 参考资源

| 资源 | 地址 |
|------|------|
| Nakama Fleet Manager 接口文档 | https://heroiclabs.com/docs/nakama/runtime/plugin-basics/fleet-manager/ |
| nakama-gamelift 插件源码 | https://github.com/heroiclabs/nakama-gamelift |
| GameLift API 参考 | https://docs.aws.amazon.com/gamelift/latest/apireference/ |
| Nakama Go 插件开发指南 | https://heroiclabs.com/docs/nakama/runtime/plugin-basics/ |

---

> 上一篇：[第1部分 - GameLift 概述与核心概念](./01-GameLift概述与核心概念.md)  
> 下一篇：[第3部分 - 数据库持久化方案](./03-数据库持久化方案.md)
