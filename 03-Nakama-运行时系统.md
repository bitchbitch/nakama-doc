# Nakama 运行时系统详解

本文档深入介绍 Nakama 的运行时系统（Runtime System），包括钩子机制、多运行时支持（Go/Lua/JavaScript）以及扩展开发模式。

---

## 1. 运行时系统概述

### 职责
运行时系统是 Nakama 的扩展机制，允许开发者通过自定义代码扩展服务器功能，无需修改 Nakama 核心代码。

### 核心特性

| 特性 | 说明 |
|------|------|
| **多语言支持** | Go、Lua、JavaScript |
| **钩子系统** | Before/After 钩子实现零侵入式扩展 |
| **权威匹配** | 完全自定义匹配逻辑 |
| **RPC 函数** | 暴露自定义 HTTP/gRPC 接口 |
| **定时任务** | 支持 Cron 表达式定时执行 |
| **事件处理** | 监听服务器内部事件 |

### 架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      Nakama 核心层                           │
├─────────────────────────────────────────────────────────────┤
│  Pipeline │ MatchRegistry │ API Server │ Event System       │
└───────────┴───────────────┴────────────┴────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      运行时接口层                            │
├─────────────────────────────────────────────────────────────┤
│  RuntimeModule │ RuntimeBeforeHook │ RuntimeAfterHook       │
└────────────────┴───────────────────┴────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌─────────┐     ┌─────────┐     ┌─────────┐
        │   Go    │     │  Lua    │     │   JS    │
        │ 运行时   │     │ 运行时   │     │ 运行时   │
        └─────────┘     └─────────┘     └─────────┘
```

---

## 2. 钩子系统（Hooks）

### 钩子类型

Nakama 支持 100+ 种钩子类型，分为两大类：

#### Before Hooks（前置钩子）
在操作执行前调用，可以：
- 修改请求参数
- 验证请求权限
- 完全拒绝请求

#### After Hooks（后置钩子）
在操作执行后调用，可以：
- 触发副作用
- 记录日志
- 发送通知

### 钩子分类

| 类别 | Before Hooks | After Hooks |
|------|--------------|-------------|
| **认证** | BeforeAuthenticateEmail, BeforeAuthenticateDevice | AfterAuthenticateEmail, AfterAuthenticateDevice |
| **用户** | BeforeGetAccount, BeforeUpdateAccount | AfterGetAccount, AfterUpdateAccount |
| **存储** | BeforeStorageWrite, BeforeStorageRead | AfterStorageWrite, AfterStorageRead |
| **好友** | BeforeAddFriends, BeforeDeleteFriends | AfterAddFriends, AfterDeleteFriends |
| **组** | BeforeCreateGroup, BeforeUpdateGroup | AfterCreateGroup, AfterUpdateGroup |
| **聊天** | BeforeChannelMessageSend, BeforeChannelMessageUpdate | AfterChannelMessageSend, AfterChannelMessageUpdate |
| **匹配** | BeforeMatchCreate, BeforeMatchJoin | AfterMatchCreate, AfterMatchJoin |
| **排行榜** | BeforeWriteLeaderboardRecord | AfterWriteLeaderboardRecord |
| **钱包** | BeforeWalletUpdate | AfterWalletUpdate |

### 钩子签名示例

```go
// Before Hook 签名
func BeforeChannelMessageSend(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    channelMessageSend *api.ChannelMessageSend) (*api.ChannelMessageSend, error)

// After Hook 签名
func AfterChannelMessageSend(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    channelMessageSend *api.ChannelMessageSend, 
    ack *api.ChannelMessageAck)
```

### 钩子使用示例

```go
// 消息过滤钩子
func BeforeChannelMessageSend(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    message *api.ChannelMessageSend) (*api.ChannelMessageSend, error) {
    
    // 检查消息内容
    if strings.Contains(message.Content, "spam") {
        return nil, errors.New("message contains spam")
    }
    
    // 修改消息内容
    message.Content = strings.ToLower(message.Content)
    
    return message, nil
}

// 消息审计钩子
func AfterChannelMessageSend(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    message *api.ChannelMessageSend, ack *api.ChannelMessageAck) {
    
    // 记录到审计日志
    logger.Info("message sent", 
        zap.String("channel_id", ack.ChannelId),
        zap.String("message_id", ack.MessageId),
        zap.String("content", message.Content))
}
```

---

## 3. Go 运行时

### 特点

| 优点 | 说明 |
|------|------|
| 性能最佳 | 编译为机器码，无解释开销 |
| 类型安全 | 编译时类型检查 |
| 完整功能 | 访问所有 Nakama API |
| 热重载 | 支持动态重新加载（开发模式） |

### 模块结构

```go
// main.go
package main

import (
    "context"
    "database/sql"
    
    "github.com/heroiclabs/nakama-common/runtime"
    "go.uber.org/zap"
)

// InitModule 是模块入口点
func InitModule(ctx context.Context, logger *zap.Logger, db *sql.DB, 
    nk runtime.NakamaModule, initializer runtime.Initializer) error {
    
    // 注册钩子
    if err := initializer.RegisterBeforeChannelMessageSend(BeforeChannelMessageSend); err != nil {
        return err
    }
    
    // 注册 RPC 函数
    if err := initializer.RegisterRpc("healthcheck", HealthCheck); err != nil {
        return err
    }
    
    // 注册权威匹配处理器
    if err := initializer.RegisterMatch("my_match", MatchHandlers); err != nil {
        return err
    }
    
    // 注册定时任务
    if err := initializer.RegisterTicker(Tick, 1000); err != nil {
        return err
    }
    
    logger.Info("Module loaded successfully")
    return nil
}
```

### 权威匹配实现

```go
// MatchHandlers 定义匹配生命周期处理器
var MatchHandlers = &runtime.MatchHandlers{
    Init:       MatchInit,
    JoinAttempt: MatchJoinAttempt,
    Join:       MatchJoin,
    Leave:      MatchLeave,
    Loop:       MatchLoop,
    Terminate:  MatchTerminate,
    Signal:     MatchSignal,
}

// MatchInit 初始化匹配状态
func MatchInit(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, params map[string]interface{}) (interface{}, int, string) {
    
    state := &MatchState{
        Players: make(map[string]*Player),
        Started: false,
    }
    
    tickRate := 10 // 每秒 10 次 Tick
    label := "my_match_label"
    
    return state, tickRate, label
}

// MatchJoinAttempt 处理加入尝试
func MatchJoinAttempt(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    dispatcher runtime.MatchDispatcher, tick int64, 
    state interface{}, presence runtime.Presence, 
    metadata string) (interface{}, bool, string) {
    
    mState := state.(*MatchState)
    
    // 检查是否可以加入
    if mState.Started {
        return state, false, "Match already started"
    }
    
    return state, true, ""
}

// MatchJoin 处理玩家加入
func MatchJoin(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    dispatcher runtime.MatchDispatcher, tick int64, 
    state interface{}, presences []runtime.Presence) interface{} {
    
    mState := state.(*MatchState)
    
    for _, p := range presences {
        mState.Players[p.GetUserId()] = &Player{
            ID:   p.GetUserId(),
            Name: p.GetUsername(),
        }
        
        // 广播玩家加入消息
        dispatcher.BroadcastMessage(1, []byte(p.GetUsername()+" joined"), nil, nil, true)
    }
    
    return state
}

// MatchLeave 处理玩家离开
func MatchLeave(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    dispatcher runtime.MatchDispatcher, tick int64, 
    state interface{}, presences []runtime.Presence) interface{} {
    
    mState := state.(*MatchState)
    
    for _, p := range presences {
        delete(mState.Players, p.GetUserId())
        dispatcher.BroadcastMessage(2, []byte(p.GetUsername()+" left"), nil, nil, true)
    }
    
    return state
}

// MatchLoop 匹配主循环
func MatchLoop(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    dispatcher runtime.MatchDispatcher, tick int64, 
    state interface{}, messages []runtime.MatchData) interface{} {
    
    mState := state.(*MatchState)
    
    // 处理玩家消息
    for _, msg := range messages {
        // 处理消息逻辑
        handleMessage(mState, msg)
    }
    
    // 游戏逻辑更新
    updateGame(mState, dispatcher)
    
    return state
}

// MatchTerminate 匹配终止
func MatchTerminate(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    dispatcher runtime.MatchDispatcher, tick int64, 
    state interface{}, graceSeconds int) interface{} {
    
    // 清理资源
    return state
}

// MatchSignal 处理信号
func MatchSignal(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, 
    dispatcher runtime.MatchDispatcher, tick int64, 
    state interface{}, data string) (interface{}, string) {
    
    // 处理外部信号
    return state, "signal processed"
}
```

### RPC 函数实现

```go
// HealthCheck 简单的健康检查 RPC
func HealthCheck(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, payload string) (string, error) {
    
    return `{"status":"ok"}`, nil
}

// GetUserProfile 获取用户资料的 RPC
func GetUserProfile(ctx context.Context, logger *zap.Logger, 
    db *sql.DB, nk runtime.NakamaModule, payload string) (string, error) {
    
    // 解析请求
    var request struct {
        UserID string `json:"user_id"`
    }
    if err := json.Unmarshal([]byte(payload), &request); err != nil {
        return "", err
    }
    
    // 获取用户信息
    userID, err := uuid.FromString(request.UserID)
    if err != nil {
        return "", err
    }
    
    account, err := nk.AccountGetId(ctx, userID.String())
    if err != nil {
        return "", err
    }
    
    // 构造响应
    response := struct {
        UserID   string `json:"user_id"`
        Username string `json:"username"`
        DisplayName string `json:"display_name"`
        AvatarUrl string `json:"avatar_url"`
    }{
        UserID:   account.User.Id,
        Username: account.User.Username,
        DisplayName: account.User.DisplayName,
        AvatarUrl: account.User.AvatarUrl,
    }
    
    result, _ := json.Marshal(response)
    return string(result), nil
}
```

---

## 4. Lua 运行时

### 特点

| 优点 | 说明 |
|------|------|
| 轻量级 | 解释执行，快速启动 |
| 热重载 | 支持运行时重新加载 |
| 简单易学 | 语法简洁，易于上手 |
| 沙箱安全 | 受限的执行环境 |

### 模块结构

```lua
-- main.lua

local nk = require("nakama")

-- 模块初始化
local M = {}

-- 钩子函数
function M.before_channel_message_send(context, payload)
    -- 检查消息内容
    if string.find(payload.content, "spam") then
        error("message contains spam")
    end
    
    -- 修改消息内容
    payload.content = string.lower(payload.content)
    
    return payload
end

-- RPC 函数
function M.healthcheck(context, payload)
    return nk.json_encode({status = "ok"})
end

-- 权威匹配
local Match = {}

function Match.init(context, params)
    local state = {
        players = {},
        started = false
    }
    local tick_rate = 10
    local label = "lua_match"
    
    return state, tick_rate, label
end

function Match.join_attempt(context, dispatcher, tick, state, presence, metadata)
    if state.started then
        return state, false, "Match already started"
    end
    return state, true, ""
end

function Match.join(context, dispatcher, tick, state, presences)
    for _, p in ipairs(presences) do
        state.players[p.user_id] = {
            id = p.user_id,
            username = p.username
        }
        dispatcher.broadcast_message(1, p.username .. " joined", nil, nil)
    end
    return state
end

function Match.leave(context, dispatcher, tick, state, presences)
    for _, p in ipairs(presences) do
        state.players[p.user_id] = nil
        dispatcher.broadcast_message(2, p.username .. " left", nil, nil)
    end
    return state
end

function Match.loop(context, dispatcher, tick, state, messages)
    -- 处理消息
    for _, msg in ipairs(messages) do
        nk.logger_info("Received message from " .. msg.sender.user_id)
    end
    
    return state
end

function Match.terminate(context, dispatcher, tick, state, grace_seconds)
    return state
end

function Match.signal(context, dispatcher, tick, state, data)
    return state, "signal processed"
end

-- 注册匹配
M.match = Match

return M
```

### 注册模块

```lua
-- 在 nakama 配置中注册
nk.register_rpc(M.healthcheck, "healthcheck")
nk.register_rt_before(M.before_channel_message_send, "ChannelMessageSend")
nk.register_matchmaker_matched(M.on_matchmaker_matched)
nk.register_match("lua_match", M.match)
```

---

## 5. JavaScript 运行时

### 特点

| 优点 | 说明 |
|------|------|
| 广泛流行 | 开发者众多，生态丰富 |
| 异步支持 | 原生支持 Promise/async-await |
| 现代语法 | ES6+ 特性支持 |
| 易上手 | 前端开发者可快速上手 |

### 模块结构

```javascript
// main.js

// 钩子函数
function beforeChannelMessageSend(ctx, logger, nk, message) {
    // 检查消息内容
    if (message.content.includes('spam')) {
        throw new Error('message contains spam');
    }
    
    // 修改消息内容
    message.content = message.content.toLowerCase();
    
    return message;
}

// RPC 函数
function healthcheck(ctx, logger, nk, payload) {
    return JSON.stringify({ status: 'ok' });
}

// 权威匹配
const Match = {
    init(ctx, logger, nk, params) {
        const state = {
            players: {},
            started: false
        };
        const tickRate = 10;
        const label = 'js_match';
        
        return { state, tickRate, label };
    },
    
    joinAttempt(ctx, logger, nk, dispatcher, tick, state, presence, metadata) {
        if (state.started) {
            return { state, accept: false, rejectMessage: 'Match already started' };
        }
        return { state, accept: true };
    },
    
    join(ctx, logger, nk, dispatcher, tick, state, presences) {
        for (const p of presences) {
            state.players[p.userId] = {
                id: p.userId,
                username: p.username
            };
            dispatcher.broadcastMessage(1, `${p.username} joined`, null, null);
        }
        return { state };
    },
    
    leave(ctx, logger, nk, dispatcher, tick, state, presences) {
        for (const p of presences) {
            delete state.players[p.userId];
            dispatcher.broadcastMessage(2, `${p.username} left`, null, null);
        }
        return { state };
    },
    
    loop(ctx, logger, nk, dispatcher, tick, state, messages) {
        // 处理消息
        for (const msg of messages) {
            logger.info(`Received message from ${msg.sender.userId}`);
        }
        
        return { state };
    },
    
    terminate(ctx, logger, nk, dispatcher, tick, state, graceSeconds) {
        return { state };
    },
    
    signal(ctx, logger, nk, dispatcher, tick, state, data) {
        return { state, data: 'signal processed' };
    }
};

// 注册模块
initializer.registerBeforeChannelMessageSend(beforeChannelMessageSend);
initializer.registerRpc('healthcheck', healthcheck);
initializer.registerMatch('js_match', Match);
```

---

## 6. NakamaModule API

`runtime.NakamaModule` 提供了丰富的 API，供运行时代码调用：

### 用户管理

```go
// 获取用户账号
AccountGetId(ctx context.Context, userID string) (*api.Account, error)

// 获取多个用户
UsersGetId(ctx context.Context, userIDs []string, facebookIDs []string) ([]*api.User, error)

// 获取用户资料
UsersGetUsername(ctx context.Context, usernames []string) ([]*api.User, error)

// 更新用户
AccountUpdateId(ctx context.Context, userID string, metadata string, 
    username string, displayName string, timezone string, 
    location string, langTag string, avatarUrl string) error
```

### 存储系统

```go
// 写入存储对象
StorageWrite(ctx context.Context, writes []*runtime.StorageWrite) ([]*api.StorageObjectAck, error)

// 读取存储对象
StorageRead(ctx context.Context, reads []*runtime.StorageRead) ([]*api.StorageObject, error)

// 删除存储对象
StorageDelete(ctx context.Context, deletes []*runtime.StorageDelete) error

// 列出存储对象
StorageList(ctx context.Context, userID, collection string, limit int, cursor string) (*api.StorageObjectList, error)
```

### 好友系统

```go
// 添加好友
FriendsAdd(ctx context.Context, userID string, username string, friendIDs []string, usernames []string) error

// 删除好友
FriendsDelete(ctx context.Context, userID string, friendIDs []string, usernames []string) error

// 拉黑用户
FriendsBlock(ctx context.Context, userID string, friendIDs []string, usernames []string) error

// 列出好友
FriendsList(ctx context.Context, userID string, limit int, state int, cursor string) (*api.FriendList, error)
```

### 组系统

```go
// 创建组
GroupCreate(ctx context.Context, userID, name string, creatorID string, langTag, description string, avatarUrl string, open bool, metadata string, maxCount int) (*api.Group, error)

// 更新组
GroupUpdate(ctx context.Context, groupID string, userID string, name, description, langTag, avatarUrl *string, open *bool, metadata *string, maxCount *int) error

// 删除组
GroupDelete(ctx context.Context, groupID string, userID string) error

// 加入组
GroupUserJoin(ctx context.Context, groupID string, userID string, username string) error

// 离开组
GroupUserLeave(ctx context.Context, groupID string, userID string, username string) error

// 列出组成员
GroupUsersList(ctx context.Context, groupID string, limit int, state int, cursor string) (*api.GroupUserList, error)
```

### 聊天系统

```go
// 创建频道
ChannelMessageSend(ctx context.Context, channelID string, content string, senderID string, senderUsername string, persist bool) (*api.ChannelMessageAck, error)

// 更新消息
ChannelMessageUpdate(ctx context.Context, channelID string, messageID string, content string, senderID string, senderUsername string, persist bool) (*api.ChannelMessageAck, error)

// 删除消息
ChannelMessageRemove(ctx context.Context, channelID string, messageID string, senderID string, senderUsername string, persist bool) error
```

### 排行榜

```go
// 创建排行榜
LeaderboardCreate(ctx context.Context, id string, sortOrder, operator string, resetSchedule string, metadata string, authoritative bool, duration int64, maxSize int, maxNumScore int) error

// 删除排行榜
LeaderboardDelete(ctx context.Context, id string) error

// 提交分数
LeaderboardRecordWrite(ctx context.Context, id string, ownerID string, username string, score, subscore int64, metadata string, overrideOperator string) (*api.LeaderboardRecord, error)

// 删除记录
LeaderboardRecordDelete(ctx context.Context, id string, ownerID string) error

// 列出记录
LeaderboardRecordsList(ctx context.Context, id string, ownerIDs []string, limit int, cursor string, overrideExpiry int64) (*api.LeaderboardRecordList, error)

// 列出周围记录
LeaderboardRecordsListAroundOwner(ctx context.Context, id string, limit int, ownerID string, overrideExpiry int64) (*api.LeaderboardRecordList, error)
```

### 通知系统

```go
// 发送通知
NotificationSend(ctx context.Context, userID string, subject string, content string, code int, sender string, persistent bool) error

// 发送批量通知
NotificationsSend(ctx context.Context, notifications []*runtime.NotificationSend) error
```

### 钱包系统

```go
// 更新钱包
WalletUpdate(ctx context.Context, userID string, changeset map[string]int64, metadata string, updateLedger bool) (map[string]int64, error)

// 批量更新钱包
WalletsUpdate(ctx context.Context, updates []*runtime.WalletUpdate, updateLedger bool) ([]map[string]int64, error)

// 获取钱包
WalletLedgerList(ctx context.Context, userID string, limit int, cursor string) (*api.WalletLedgerList, error)
```

### 匹配系统

```go
// 创建匹配
MatchCreate(ctx context.Context, module string, params map[string]interface{}) (string, error)

// 获取匹配信息
MatchGet(ctx context.Context, matchID string) (*api.Match, error)

// 列出匹配
MatchList(ctx context.Context, limit int, authoritative bool, label string, minSize, maxSize int, query string) (*api.MatchList, error)

// 信号
MatchSignal(ctx context.Context, matchID string, data string) (string, error)
```

### 多人匹配器

```go
// 添加匹配请求
MatchmakerAdd(ctx context.Context, userID string, sessionID string, partyID string, query string, minCount, maxCount int, stringProperties map[string]string, numericProperties map[string]float64) (string, error)

// 移除匹配请求
MatchmakerRemove(ctx context.Context, userID string, sessionID string, ticket string) error
```

### 队伍系统

```go
// 创建队伍
PartyCreate(ctx context.Context, userID string, sessionID string, open bool, maxSize int) (*api.Party, error)

// 加入队伍
PartyJoin(ctx context.Context, partyID string, userID string, sessionID string) error

// 离开队伍
PartyLeave(ctx context.Context, partyID string, userID string, sessionID string) error

// 获取队伍信息
PartyGet(ctx context.Context, partyID string) (*api.Party, error)

// 列出队伍
PartyList(ctx context.Context, limit int, open bool, partyID string) (*api.PartyList, error)
```

---

## 7. 运行时选择建议

| 场景 | 推荐运行时 | 理由 |
|------|-----------|------|
| 高性能匹配 | Go | 编译执行，性能最佳 |
| 快速原型 | Lua | 热重载，开发效率高 |
| 前端团队 | JavaScript | 语法熟悉，易于上手 |
| 复杂逻辑 | Go | 类型安全，易于维护 |
| 简单钩子 | Lua/JS | 轻量级，快速部署 |
| 生产环境 | Go | 性能稳定，资源占用低 |

---

## 8. 最佳实践

### 1. 错误处理

```go
// 始终检查错误并记录
result, err := nk.StorageRead(ctx, reads)
if err != nil {
    logger.Error("storage read failed", zap.Error(err))
    return nil, err
}
```

### 2. 上下文使用

```go
// 使用传入的 context，支持超时和取消
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()
```

### 3. 日志记录

```go
// 使用结构化日志
logger.Info("player joined match",
    zap.String("match_id", matchID),
    zap.String("user_id", userID),
    zap.Int("player_count", len(players)))
```

### 4. 状态管理

```go
// 匹配状态要简洁，避免存储大量数据
type MatchState struct {
    Players map[string]*Player `json:"players"`
    Started bool               `json:"started"`
    // 不要存储完整游戏世界状态
}
```

### 5. 性能优化

```go
// 批量操作优于多次单条操作
// 好：批量读取
objects, err := nk.StorageRead(ctx, reads)

// 避免：循环单条读取
for _, id := range ids {
    obj, err := nk.StorageRead(ctx, []*runtime.StorageRead{{ObjectId: id}})
}
```

---

## 总结

Nakama 的运行时系统提供了强大而灵活的扩展机制：

1. **多语言支持**: Go、Lua、JavaScript 满足不同团队需求
2. **钩子系统**: 100+ 种钩子实现零侵入式扩展
3. **权威匹配**: 完全自定义游戏逻辑
4. **丰富 API**: 覆盖所有 Nakama 功能
5. **高性能**: Go 运行时适合生产环境

通过运行时系统，开发者可以在不修改 Nakama 核心代码的情况下，实现复杂的游戏后端逻辑。
