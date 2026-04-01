# Nakama 排行榜功能设计

> 本文档深入分析 Heroic Labs 开源游戏服务器 Nakama 的排行榜（Leaderboard）和锦标赛（Tournament）系统设计。

---

## 一、架构概览

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client SDK                                │
│                    (Unity/Godot/UE/C++)                         │
└─────────────────────────┬───────────────────────────────────────┘
                          │ HTTP/gRPC
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Nakama Server                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   REST API   │  │   gRPC      │  │   Leaderboard Service   │  │
│  │   Handler   │  │   Handler   │  │                         │  │
│  └─────────────┘  └─────────────┘  │  ┌─────────────────────┐ │  │
│                                    │  │  RankCache (SkipList)│ │  │
│                                    │  │    ┌───────────┐   │ │  │
│                                    │  │    │ 内存排名   │   │ │  │
│                                    │  │    └───────────┘   │ │  │
│                                    │  └─────────────────────┘ │  │
│                                    │                         │  │
│                                    │  ┌─────────────────────┐ │  │
│                                    │  │  Scheduler (定时器)  │ │  │
│                                    │  │  重置/过期触发      │ │  │
│                                    │  └─────────────────────┘ │  │
│                                    └─────────────────────────────┘  │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   PostgreSQL / CockroachDB                       │
│  ┌──────────────────────┐  ┌────────────────────────────────┐  │
│  │   leaderboard 表       │  │   leaderboard_record 表         │  │
│  │   (元数据/配置)        │  │   (分数记录)                    │  │
│  └──────────────────────┘  └────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 二、数据模型

### 2.1 Leaderboard 表（元数据）

```sql
CREATE TABLE leaderboard (
    id                   VARCHAR(128) PRIMARY KEY,
    sort_order           SMALLINT NOT NULL DEFAULT 1,   -- 0=升序, 1=降序
    operator             SMALLINT NOT NULL DEFAULT 0,   -- 0=BEST, 1=SET, 2=INCREMENT, 3=DECREMENT
    reset_schedule       VARCHAR(64),                   -- Cron 表达式，如 "0 0 * * 1"
    duration             BIGINT NOT NULL DEFAULT 0,      -- 关键字段！0=普通排行榜, >0=锦标赛

    -- Tournament 专用字段
    category             SMALLINT,
    start_time           BIGINT,
    end_time             BIGINT,
    max_size             INTEGER,
    max_num_score        INTEGER,
    join_required        BOOLEAN DEFAULT FALSE,

    -- 2024年新增：排名缓存控制
    enable_ranks         BOOLEAN DEFAULT TRUE,

    -- 审计字段
    create_time          BIGINT NOT NULL,
    description          TEXT
);
```

**关键字段解释**：

| 字段 | 说明 |
|------|------|
| `duration = 0` | 普通排行榜（永久有效） |
| `duration > 0` | 锦标赛（按周期重置，单位：毫秒） |
| `sort_order` | 升序：分数低排名高（如赛车耗时）；降序：分数高排名高（如游戏得分） |
| `operator` | 分数如何处理：保留最优分 / 直接覆盖 / 累加 / 递减 |

### 2.2 Leaderboard_Record 表（分数记录）

```sql
CREATE TABLE leaderboard_record (
    leaderboard_id       VARCHAR(128) NOT NULL,
    expiry_time          BIGINT NOT NULL,               -- 过期时间（毫秒时间戳）
    score                BIGINT NOT NULL,
    subscore             BIGINT NOT NULL DEFAULT 0,
    owner_id             UUID NOT NULL,
    username             VARCHAR(128),
    num_score            INTEGER NOT NULL DEFAULT 1,
    max_num_score        INTEGER,
    create_time          BIGINT NOT NULL,
    update_time          BIGINT NOT NULL,

    PRIMARY KEY (leaderboard_id, expiry_time, score, subscore, owner_id)
);
```

**主键设计精髓**：

```
(leaderboard_id, expiry_time, score DESC, subscore DESC, owner_id ASC)
```

这个复合主键本身就是排序结果！查询 Top N 只需要：
```sql
SELECT * FROM leaderboard_record
WHERE leaderboard_id = ? AND expiry_time = ?
ORDER BY score DESC, subscore DESC, owner_id ASC
LIMIT N OFFSET 0;
```

### 2.3 分类：普通排行榜 vs 锦标赛

```go
func (l *Leaderboard) IsTournament() bool {
    return l.Duration != 0
}
```

| 特性 | 普通 Leaderboard | Tournament |
|------|-----------------|------------|
| Duration | `= 0` | `> 0`（如 604800000 = 7天） |
| 生命周期 | 永久 | 有开始/结束时间窗口 |
| 参与方式 | 任意提交 | 需要先 Join |
| 参与限制 | 无 | `max_size`、`join_required` |
| 分类 | 无 | `category` (0~127) |
| 提交次数 | `max_num_score` | 可动态增加 |

---

## 三、核心算法

### 3.1 跳表内存排名（Skip List）

#### 为什么用跳表？

传统 SQL 查排名的噩梦：
```sql
-- 每次查排名都要执行全表 COUNT
SELECT COUNT(*) + 1 FROM leaderboard_record 
WHERE leaderboard_id = ? AND score > ?;
```

跳表的优势：
- 插入/查找：O(log n)
- 天然有序
- 内存操作，无磁盘 I/O

#### 跳表结构

```go
// 单个排行榜的排名缓存
type RankCache struct {
    mu     sync.RWMutex
    cache  *skiplist.SkipList    // 有序集合
    owners map[uuid.UUID]cachedRecord  // owner_id → 节点映射
}

// 跳表节点
type Node struct {
    Key     LeaderboardScore  // 排序键
    Value   uuid.UUID         // owner_id
    Forward []*Node           // 每层的前向指针
    Level   int               // 当前层数
}

// 排序键：分数越高排名越靠前
type LeaderboardScore struct {
    Score    int64
    Subscore int64
    OwnerId  uuid.UUID
}
```

#### 层数生成（概率均衡）

```go
func randomLevel(maxLevel int) int {
    level := 1
    for rand.Float32() < 0.5 && level < maxLevel {
        level++
    }
    return level
}
```

**概率分布**：
- 50% 节点只有 1 层
- 25% 节点有 2 层
- 12.5% 节点有 3 层
- ...

第 k 层期望节点数 = n / 2^k，查找时每层平均遍历 ~1 个节点 → **O(log n)**

### 3.2 分数写入（UPSERT）

```go
func (lc *LocalLeaderboardCache) UpsertRecord(...) error {
    // 1. 根据 Operator 计算新分数
    newScore := calculateScore(oldScore, newInput, operator)
    
    // 2. 数据库 UPSERT
    INSERT INTO leaderboard_record (leaderboard_id, expiry_time, score, ...)
    VALUES (?, ?, ?, ...)
    ON CONFLICT (...) DO UPDATE SET
        score = GREATEST(old.score, new.score),  -- BEST 模式
        num_score = num_score + 1;
    
    // 3. 更新内存跳表
    rankCache.Upsert(ownerId, newScore, subscore)
}
```

**Operator 逻辑**：

| Operator | SQL 逻辑 | 适用场景 |
|----------|----------|----------|
| BEST | `GREATEST(old, new)` | 保留最高分 |
| SET | `new_value` | 直接覆盖 |
| INCREMENT | `old + new` | 累加得分 |
| DECREMENT | `GREATEST(old - new, 0)` | 扣分（不能为负） |

### 3.3 排名查询算法

#### 分页查询（Cursor-based）

```go
type LeaderboardRecordList {
    Records   []*LeaderboardRecord
    NextCursor string  // 下一頁的起點
    PrevCursor string  // 上一頁的起點
}

// 查询时带上 cursor
GET /v2/leaderboard/{id}?limit=10&cursor={nextCursor}
```

#### Haystack 算法（围绕某玩家）

获取某玩家"周围的排行榜"（如查询第 50 名附近的玩家）：

```go
func (rc *RankCache) GetAroundOwner(ownerId uuid.UUID, count int64) []*LeaderboardRecord {
    // 1. 获取该玩家的排名
    ownerRank := rc.cache.GetRank(ownerNode)
    
    // 2. 计算前后范围
    startRank := max(0, ownerRank - count/2)
    
    // 3. 批量获取
    return rc.cache.GetRange(startRank, startRank + count)
}
```

---

## 四、重置机制

### 4.1 调度器架构

```
┌─────────────────────────────────────────────────────┐
│            LocalLeaderboardScheduler                 │
├─────────────────────────────────────────────────────┤
│  endActiveTimer  → 锦标赛"活动期结束"触发           │
│  expiryTimer     → 排行榜/锦标赛"重置"触发         │
│  queue           → 回调队列（缓冲）                 │
│  workers         → Goroutine 池消费队列             │
└─────────────────────────────────────────────────────┘
```

### 4.2 expiry_time 机制

**核心思想**：不删除旧记录，而是用 `expiry_time` 隔离周期。

```go
// 调度器触发重置时
func (s *Scheduler) onExpiry(leaderboardId string) {
    // 1. 计算下一个周期的时间
    nextExpiry := calculateNextExpiry(leaderboard, now)
    
    // 2. 创建新的缓存实例
    newCache := NewRankCache()
    s.rankCache.cache[LeaderboardWithExpiry{leaderboardId, nextExpiry}] = newCache
    
    // 3. 旧缓存保留在内存和数据库，供历史查询
    // 4. 触发用户回调（如果有）
    s.triggerResetCallback(leaderboardId)
}
```

**优势**：
- 历史记录永久保留
- 支持查询任意周期的排行榜
- 无需 DELETE 操作，避免锁竞争

### 4.3 Cron 表达式

```sql
-- 每周一凌晨重置
ALTER TABLE leaderboard SET reset_schedule = '0 0 * * 1';

-- 每月1日凌晨重置
ALTER TABLE leaderboard SET reset_schedule = '0 0 1 * *';

-- 每天凌晨重置
ALTER TABLE leaderboard SET reset_schedule = '0 0 * * *';
```

---

## 五、高可用设计

### 5.1 多节点一致性

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Nakama-1   │     │  Nakama-2   │     │  Nakama-3   │
│  ┌─────────┐│     │  ┌─────────┐│     │  ┌─────────┐│
│  │RankCache││     │  │RankCache││     │  │RankCache││
│  └─────────┘│     │  └─────────┘│     │  └─────────┘│
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┴───────────────────┘
                           │
                    PostgreSQL (Source of Truth)
```

**注意**：内存排名是**最终一致性**的。写入时先落库，内存缓存异步更新。读取时可选择：
- **从内存读**（低延迟，可能短暂不一致）
- **从数据库读**（高延迟，绝对一致）

### 5.2 黑名单机制

```go
// 禁用排名缓存的排行榜
type BlacklistRankCache struct {
    blacklist map[string]bool  // leaderboard_id → true
}

func (bc *BlacklistRankCache) IsEnabled(leaderboardId string) bool {
    return !bc.blacklist[leaderboardId]
}
```

---

## 六、性能优化

### 6.1 批量操作

```go
// 写入时批量处理，减少数据库往返
func (lc *LocalLeaderboardCache) FlushBuffer() {
    for batch := range lc.writeBuffer {
        lc.db.BatchInsert(batch)  // 批量 UPSERT
    }
}
```

### 6.2 惰性初始化

```go
func (lc *LocalLeaderboardCache) GetOrCreateRankCache(leaderboardId, expiryTime string) *RankCache {
    key := LeaderboardWithExpiry{leaderboardId, expiryTime}
    
    lc.mu.RLock()
    cache, ok := lc.cache[key]
    lc.mu.RUnlock()
    
    if ok {
        return cache
    }
    
    // 首次访问时初始化
    lc.mu.Lock()
    defer lc.mu.Unlock()
    
    if cache, ok := lc.cache[key]; ok {
        return cache
    }
    
    cache = NewRankCache()
    lc.cache[key] = cache
    return cache
}
```

### 6.3 内存控制

```go
const (
    MAX_RANKCACHE_SIZE    = 10000   // 单个排行榜最大玩家数
    MAX_CACHE_MEMORY_MB    = 512     // 总内存限制
)

// LRU 淘汰过期缓存
func (lc *LocalLeaderboardRankCache) evictOldest() {
    // 移除最少使用的缓存
}
```

---

## 七、设计亮点总结

| 设计 | 优势 |
|------|------|
| **统一存储** | Leaderboard 和 Tournament 共用同一张表，字段区分类型 |
| **expiry_time 分区** | 无需删除旧记录，天然支持历史查询 |
| **跳表内存排名** | O(log n) 排名计算，零 COUNT(*) 查询 |
| **主键即排序** | (leaderboard_id, expiry_time, score, subscore, owner_id) 本身就是排序结果 |
| **UPSERT 无锁竞争** | 数据库层面原子处理分数比较 |
| **Cursor 分页** | 支持双向翻页，避免 OFFSET 性能问题 |
| **Haystack 查询** | O(log n) 获取某玩家周围的排行榜 |

---

## 八、扩展阅读

- [Skip List 原始论文](https://www.epaper.com/downloads/pdflink/112420_Skiplistsare.pdf)
- [Nakama 官方文档](https://heroiclabs.com/docs/storage-collections/)
- [CockroachDB 分布式 SQL](https://www.cockroachlabs.com/)

---

*文档版本：2026-04-01*
