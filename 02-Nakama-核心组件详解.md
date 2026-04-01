# Nakama 核心组件详解

本文档深入介绍 Nakama 的核心组件，包括会话管理、状态追踪、匹配系统、消息管道等。

---

## 1. SessionRegistry - 会话管理

### 职责
管理所有活跃的客户端会话，提供会话的增删改查功能。

### 接口定义

```go
type SessionRegistry interface {
    Stop()
    Count() int
    Get(sessionID uuid.UUID) Session
    Add(session Session)
    Remove(sessionID uuid.UUID)
    Disconnect(ctx context.Context, sessionID uuid.UUID, ban bool, reason ...runtime.PresenceReason) error
    SingleSession(ctx context.Context, tracker Tracker, userID, sessionID uuid.UUID)
    Range(fn func(session Session) bool)
}
```

### LocalSessionRegistry 实现

```go
type LocalSessionRegistry struct {
    sync.RWMutex
    sessions map[uuid.UUID]Session
    metrics  Metrics
}
```

**核心方法说明：**

| 方法 | 功能 |
|------|------|
| `Add(session)` | 添加新会话，使用写锁保证线程安全 |
| `Remove(sessionID)` | 移除指定会话 |
| `Get(sessionID)` | 获取指定会话，使用读锁 |
| `Count()` | 获取当前活跃会话数 |
| `Disconnect()` | 断开指定会话连接，可设置封禁标志 |
| `SingleSession()` | 确保同一用户只有一个会话（踢掉旧会话） |
| `Range(fn)` | 遍历所有会话，支持提前终止 |

### 设计要点

1. **线程安全**: 使用 `sync.RWMutex` 保护会话映射表
2. **快速查找**: 使用 `map[uuid.UUID]Session` 实现 O(1) 查找
3. **批量操作**: `Range` 方法支持遍历所有会话

---

## 2. Tracker - 在线状态追踪

### 职责
追踪用户的在线状态（Presence）和订阅的流（Stream），是 Nakama 实时功能的核心。

### 核心数据结构

#### PresenceStream
```go
type PresenceStream struct {
    Mode       uint8     // 流模式（8种类型）
    Subject    uuid.UUID // 主体 ID
    Subcontext uuid.UUID // 子上下文
    Label      string    // 标签
}
```

#### PresenceMeta
```go
type PresenceMeta struct {
    Format   uint8     // 序列化格式
    Username string    // 用户名
    Status   string    // 状态信息（JSON）
    Hidden   bool      // 是否隐藏
}
```

#### PresenceID
```go
type PresenceID struct {
    Node      string    // 节点标识
    SessionID uuid.UUID // 会话 ID
}
```

### 双索引结构

Tracker 使用两个映射表实现高效查询：

```go
type LocalTracker struct {
    presencesByStream map[PresenceStream]map[PresenceID]*TrackerPresence
    presencesBySession map[uuid.UUID]map[PresenceStream]struct{}
    // ... 其他字段
}
```

**索引说明：**

| 索引 | 键 | 值 | 用途 |
|------|-----|-----|------|
| `presencesByStream` | `PresenceStream` | `map[PresenceID]*TrackerPresence` | 查找某流中的所有用户 |
| `presencesBySession` | `SessionID` | `map[PresenceStream]struct{}` | 查找某用户的所有流 |

### 核心方法

```go
// 追踪相关
Track(sessionID uuid.UUID, stream PresenceStream, userID uuid.UUID, meta PresenceMeta) bool
Untrack(sessionID uuid.UUID, stream PresenceStream, userID uuid.UUID) bool
UntrackAll(sessionID uuid.UUID)

// 查询相关
ListByStream(stream PresenceStream) []*Presence
ListBySessionID(sessionID uuid.UUID) []*Presence

// 计数相关
CountByStream(stream PresenceStream) int
CountBySessionID(sessionID uuid.UUID) int

// 批量操作
UpdateStream(stream PresenceStream, meta PresenceMeta) bool
```

### Stream 模式详解

```go
const (
    StreamModeNotifications         uint8 = 0  // 通知流
    StreamModeStatus               uint8 = 1  // 状态流
    StreamModeChannel              uint8 = 2  // 频道聊天流
    StreamModeGroup                uint8 = 3  // 群组聊天流
    StreamModeDM                   uint8 = 4  // 私聊流
    StreamModeMatchRelayed         uint8 = 5  // 中继匹配流
    StreamModeMatchAuthoritative   uint8 = 6  // 权威匹配流
    StreamModeParty                uint8 = 7  // 队伍流
)
```

**使用场景：**

| 模式 | 用途 | Subject | Subcontext | Label |
|------|------|---------|------------|-------|
| Notifications | 系统通知 | 用户 ID | - | - |
| Status | 好友在线状态 | 用户 ID | - | - |
| Channel | 频道聊天 | 频道 ID | - | 房间名称 |
| Group | 群组聊天 | 群组 ID | - | - |
| DM | 私聊 | 用户 ID | 目标用户 ID | - |
| MatchRelayed | 中继匹配 | 匹配 ID | - | - |
| MatchAuthoritative | 权威匹配 | 匹配 ID | - | - |
| Party | 队伍 | 队伍 ID | - | - |

---

## 3. MatchRegistry - 匹配注册表

### 职责
管理权威匹配（Authoritative Match），包括匹配的创建、加入、离开和查询。

### 核心数据结构

#### MatchHandler
```go
type MatchHandler struct {
    ID          uuid.UUID
    Stream      PresenceStream
    Core        MatchCore  // 匹配核心逻辑
    tickRate    int64
    createdAt   time.Time
    // ... 其他字段
}
```

#### MatchCore 接口
```go
type MatchCore interface {
    MatchInit(ctx context.Context, state interface{}) (interface{}, int, string)
    MatchJoinAttempt(ctx context.Context, state interface{}, userID uuid.UUID, sessionID uuid.UUID, username string, vars map[string]string, clientIP string, clientPort string, matchData map[string]interface{}) (interface{}, bool, string)
    MatchJoin(ctx context.Context, state interface{}, joins []*MatchJoin) interface{}
    MatchLeave(ctx context.Context, state interface{}, leaves []*MatchLeave) interface{}
    MatchLoop(ctx context.Context, state interface{}, messages []*MatchDataMessage) interface{}
    MatchTerminate(ctx context.Context, state interface{}, graceSeconds int) interface{}
    MatchSignal(ctx context.Context, state interface{}, data string) (interface{}, string)
}
```

### 匹配生命周期

```
┌─────────┐    ┌─────────────┐    ┌──────────┐    ┌──────────┐    ┌─────────┐
│  Create │───▶│ MatchInit   │───▶│  Join    │───▶│   Loop   │───▶│ Terminate│
└─────────┘    └─────────────┘    └──────────┘    └──────────┘    └─────────┘
                      │                  ▲              │
                      ▼                  │              ▼
               ┌─────────────┐           │        ┌──────────┐
               │ MatchJoinAttempt        │        │  Leave   │
               └─────────────┘           │        └──────────┘
                                          │
                                    ┌──────────┐
                                    │  Signal  │
                                    └──────────┘
```

### 核心方法

```go
// 创建匹配
CreateMatch(ctx context.Context, module string, params map[string]interface{}) (uuid.UUID, error)

// 加入匹配
Join(ctx context.Context, id uuid.UUID, presences []*Presence, username string, vars map[string]string, clientIP string, clientPort string, matchData map[string]interface{}) error

// 离开匹配
Leave(ctx context.Context, id uuid.UUID, presences []*Presence) error

// 发送消息
SendData(ctx context.Context, id uuid.UUID, presence *Presence, opCode int64, data []byte, reliable bool, receiveTime int64) error

// 信号调用
Signal(ctx context.Context, id uuid.UUID, data string) (string, error)
```

### 匹配索引

使用 Bluge 全文搜索引擎索引匹配标签：

```go
type MatchIndexEntry struct {
    ID         string
    Ticket     string
    Properties map[string]interface{}
}
```

支持通过标签查询匹配：
- 标签过滤
- 属性范围查询
- 全文搜索

---

## 4. Matchmaker - 匹配器

### 职责
实现玩家配对系统，支持基于属性的复杂查询匹配。

### 核心数据结构

#### MatchmakerIndex
```go
type MatchmakerIndex struct {
    Ticket     string
    Properties map[string]interface{}
    MinCount   int
    MaxCount   int
    PartyId    string
    CreatedAt  int64
    StringProperties map[string]string
    NumericProperties map[string]float64
}
```

#### MatchmakerEntry
```go
type MatchmakerEntry struct {
    Ticket     string
    Presence   *Presence
    SessionID  uuid.UUID
    PartyId    string
    MinCount   int
    MaxCount   int
    Query      string
    Properties map[string]interface{}
    CreatedAt  int64
}
```

### 匹配流程

```
1. 玩家提交匹配请求
   ├─ 属性要求（Properties）
   ├─ 人数范围（MinCount/MaxCount）
   └─ 查询条件（Query）

2. Matchmaker 创建索引
   └─ 使用 Bluge 索引玩家属性

3. 定期执行匹配算法
   ├─ 遍历待匹配玩家
   ├─ 执行查询过滤
   ├─ 检查人数约束
   └─ 形成匹配组

4. 通知匹配成功
   ├─ 创建匹配或加入现有匹配
   └─ 通知所有匹配玩家
```

### 查询语法

支持类似 SQL 的查询语法：

```sql
-- 属性相等
properties.level = 10

-- 范围查询
properties.score >= 1000 AND properties.score <= 2000

-- 字符串匹配
properties.region = "asia"

-- 复杂条件
(properties.level >= 10 AND properties.level <= 20) OR properties.vip = true
```

---

## 5. PartyRegistry - 队伍注册表

### 职责
管理组队系统，支持开放/隐藏队伍、申请加入、邀请机制。

### 核心数据结构

#### Party
```go
type Party struct {
    ID          uuid.UUID
    Leader      *Presence
    Members     []*Presence
    Metadata    string
    Open        bool  // 是否开放加入
    MaxSize     int
    CreatedAt   time.Time
}
```

### 队伍状态

```go
type PartyState int

const (
    PartyStateOpen    PartyState = iota  // 开放，可直接加入
    PartyStateClosed                      // 关闭，需要邀请
    PartyStateJoinRequest                 // 有待处理的加入申请
)
```

### 核心方法

```go
// 创建队伍
Create(ctx context.Context, open bool, maxSize int, metadata string) (*Party, error)

// 加入队伍
Join(ctx context.Context, partyID uuid.UUID, presence *Presence) error

// 申请加入
JoinRequest(ctx context.Context, partyID uuid.UUID, presence *Presence) error

// 接受申请
JoinApprove(ctx context.Context, partyID uuid.UUID, presence *Presence, username string) error

// 拒绝申请
JoinReject(ctx context.Context, partyID uuid.UUID, presence *Presence, username string) error

// 离开队伍
Leave(ctx context.Context, partyID uuid.UUID, presence *Presence) error

// 提升为队长
Promote(ctx context.Context, partyID uuid.UUID, presence *Presence, username string) error

// 踢出成员
Remove(ctx context.Context, partyID uuid.UUID, presence *Presence, username string) error

// 关闭队伍
Close(ctx context.Context, partyID uuid.UUID, presence *Presence) error

// 开放队伍
Open(ctx context.Context, partyID uuid.UUID, presence *Presence) error

// 更新元数据
Update(ctx context.Context, partyID uuid.UUID, presence *Presence, metadata string) error

// 发送消息
SendData(ctx context.Context, partyID uuid.UUID, presence *Presence, opCode int64, data []byte) error

// 接受匹配
AcceptMatch(ctx context.Context, partyID uuid.UUID, presence *Presence, ticket string) error
```

### 队伍匹配流程

```
1. 队长创建队伍
   └─ 设置开放/关闭状态

2. 邀请/申请加入
   ├─ 开放队伍：直接加入
   └─ 关闭队伍：申请 → 队长审批

3. 队伍匹配
   ├─ 队长发起匹配
   ├─ 所有成员确认
   └─ 系统执行匹配

4. 匹配成功
   └─ 所有成员加入同一匹配
```

---

## 6. Pipeline - 消息处理管道

### 职责
协调所有实时消息的处理，是 Nakama 消息处理的核心枢纽。

### 处理流程

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Receive   │───▶│   Parse     │───▶│   Route     │───▶│   Process   │
│   接收消息   │    │   解析消息   │    │   路由分发   │    │   处理执行   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                               │
                    ┌──────────────────────────────────────────┘
                    ▼
            ┌─────────────┐    ┌─────────────┐
            │   Response  │───▶│    Send     │
            │   构造响应   │    │   发送响应   │
            └─────────────┘    └─────────────┘
```

### 支持的消息类型

Pipeline 处理 30+ 种实时消息类型：

| 类别 | 消息类型 |
|------|----------|
| **频道** | ChannelJoin, ChannelLeave, ChannelMessageSend, ChannelMessageUpdate, ChannelMessageRemove, ChannelMessagesList |
| **状态** | StatusUpdate, StatusFollow, StatusUnfollow, StatusList |
| **好友** | FriendAdd, FriendRemove, FriendList, FriendBlockList |
| **组** | GroupJoin, GroupLeave, GroupUserList, GroupCreate, GroupUpdate, GroupDelete |
| **存储** | StorageWrite, StorageRead, StorageDelete, StorageList |
| **匹配** | MatchCreate, MatchJoin, MatchLeave, MatchDataSend, MatchPresenceEvent |
| **匹配器** | MatchmakerAdd, MatchmakerRemove, MatchmakerMatched |
| **队伍** | PartyCreate, PartyJoin, PartyLeave, PartyDataSend, PartyPresenceEvent |
| **RPC** | RpcCall |

### 核心方法

```go
// 处理请求
ProcessRequest(logger *zap.Logger, session Session, envelope *rtapi.Envelope) bool

// 频道相关
channelJoin(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
channelLeave(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
channelMessageSend(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
// ... 其他方法

// 匹配相关
matchCreate(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
matchJoin(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
matchLeave(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
matchDataSend(logger *zap.Logger, session Session, envelope *rtapi.Envelope)

// 匹配器相关
matchmakerAdd(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
matchmakerRemove(logger *zap.Logger, session Session, envelope *rtapi.Envelope)

// 队伍相关
partyCreate(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
partyJoin(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
partyLeave(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
partyDataSend(logger *zap.Logger, session Session, envelope *rtapi.Envelope)
```

### 钩子调用

Pipeline 在处理消息时会调用运行时钩子：

```go
// Before 钩子 - 可在执行前修改或拒绝请求
if fn := p.runtime.BeforeChannelMessageSend(); fn != nil {
    result, err := fn(ctx, logger, userID, username, vars, expiry, clientIP, clientPort, channelMessageSend)
    if err != nil {
        // 拒绝请求
        session.Send(errorResponse, true)
        return false
    }
    // 使用修改后的数据
    channelMessageSend = result
}

// 执行业务逻辑
// ...

// After 钩子 - 执行后触发
if fn := p.runtime.AfterChannelMessageSend(); fn != nil {
    fn(ctx, logger, userID, username, vars, expiry, clientIP, clientPort, channelMessageSend, ack)
}
```

---

## 7. MessageRouter - 消息路由

### 职责
负责将消息路由到目标用户，支持多种路由策略。

### 接口定义

```go
type MessageRouter interface {
    SendToPresenceIDs(logger *zap.Logger, presences []*PresenceID, envelope *rtapi.Envelope, reliable bool)
    SendToStream(logger *zap.Logger, stream PresenceStream, envelope *rtapi.Envelope, reliable bool, filter ...*PresenceID)
    SendDeferred(logger *zap.Logger, deferred []*DeferredMessage)
    SendToAll(logger *zap.Logger, envelope *rtapi.Envelope, reliable bool)
}
```

### 核心方法

| 方法 | 功能 |
|------|------|
| `SendToPresenceIDs` | 发送给指定的 Presence 列表 |
| `SendToStream` | 发送给订阅某流的所有用户 |
| `SendDeferred` | 延迟发送（用于批量处理） |
| `SendToAll` | 广播给所有在线用户 |

### 延迟序列化优化

MessageRouter 采用延迟序列化策略：

```go
// 1. 构建消息信封
envelope := &rtapi.Envelope{
    Message: &rtapi.Envelope_MatchData{
        MatchData: matchData,
    },
}

// 2. 延迟序列化 - 只在需要时才序列化
// 同一消息发送给多个用户时，只序列化一次

// 3. 批量发送
router.SendToStream(logger, stream, envelope, true)
```

**优化效果：**
- 减少内存分配
- 降低 GC 压力
- 提高吞吐量

---

## 8. LeaderboardCache - 排行榜缓存

### 职责
管理排行榜配置和实时排名计算，支持动态排行榜和赛季锦标赛。

### 核心数据结构

#### Leaderboard
```go
type Leaderboard struct {
    Id          string
    SortOrder   string    // asc / desc
    Operator    string    // best / set / inc
    ResetSchedule string  // CRON 表达式
    Metadata    string
    CreateTime  int64
    Duration    int64     // 赛季持续时间
    EndTime     int64     // 当前赛季结束时间
    MaxSize     int       // 最大记录数
    MaxNumScore int       // 每个用户最大提交次数
}
```

### 排序方式

```go
const (
    LeaderboardSortOrderAscending  = "asc"   // 升序（分数越低越好）
    LeaderboardSortOrderDescending = "desc"  // 降序（分数越高越好）
)
```

### 计分方式

```go
const (
    LeaderboardOperatorBest = "best"  // 取最佳成绩
    LeaderboardOperatorSet  = "set"   // 覆盖成绩
    LeaderboardOperatorInc  = "inc"   // 累加成绩
)
```

### 核心方法

```go
// 创建排行榜
Create(ctx context.Context, id string, sortOrder, operator string, 
       resetSchedule string, metadata string, duration int64, 
       maxSize int, maxNumScore int) (*Leaderboard, error)

// 删除排行榜
Delete(ctx context.Context, id string) error

// 提交分数
RecordSubmit(ctx context.Context, leaderboard *Leaderboard, 
             ownerID uuid.UUID, username string, score, subscore int64, 
             metadata string, overrideOperator string) (*api.LeaderboardRecord, error)

// 查询排名
RecordsList(ctx context.Context, leaderboard *Leaderboard, 
            ownerIDs []uuid.UUID, cursor string, limit int, 
            overrideExpiry int64) (*api.LeaderboardRecordList, error)

// 查询周围排名
RecordsListAroundOwner(ctx context.Context, leaderboard *Leaderboard, 
                       ownerID uuid.UUID, limit int, 
                       overrideExpiry int64) (*api.LeaderboardRecordList, error)
```

### 赛季管理

```
赛季周期：
├─ CreateTime: 排行榜创建时间
├─ Duration: 每个赛季的持续时间
├─ EndTime: 当前赛季结束时间
└─ ResetSchedule: CRON 表达式，定义重置规则

赛季切换：
1. 到达 EndTime 时自动重置
2. 所有分数清零
3. 开始新赛季
4. 通知所有订阅者
```

---

## 总结

Nakama 的核心组件设计体现了以下特点：

1. **职责清晰**: 每个组件专注于单一职责
2. **接口抽象**: 便于测试和扩展
3. **性能优化**: 双索引、延迟序列化、批量处理
4. **线程安全**: 大量使用读写锁保护共享状态
5. **事件驱动**: 异步处理避免阻塞

这些组件协同工作，构成了 Nakama 强大的实时游戏后端能力。
