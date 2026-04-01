# Nakama 排行榜使用指南

> 本文档介绍如何在 Nakama 中创建、配置和管理排行榜功能。

---

## 一、快速开始

### 1.1 通过控制台创建

在 Nakama Console (默认 `http://localhost:7351`) 中：

1. 进入 **Leaderboards** 页面
2. 点击 **Create Leaderboard**
3. 填写配置并保存

### 1.2 通过代码创建

```go
client, _ := nakama.NewClient(nakama.NewDummyLogger(), "http://localhost:7350", "defaultkey")

// 普通排行榜（永久）
leaderboard, err := client.CreateLeaderboard(context.Background(), &api.CreateLeaderboardRequest{
    Id:          "weekly_scores",
    SortOrder:   api.SortOrder_SORT_ORDER_DESC,
    Operator:    api.Operator_OPERATOR_BEST,
    ResetSchedule: "0 0 * * 1",  // 每周一重置
    Description: "每周得分排行榜",
})

// 锦标赛（有周期）
tournament, err := client.CreateTournament(context.Background(), &api.CreateTournamentRequest{
    Id:          "world_cup_2026",
    SortOrder:   api.SortOrder_SORT_ORDER_DESC,
    Operator:    api.Operator_OPERATOR_BEST,
    Duration:    604800000,  // 7天（毫秒）
    StartTime:   1746057600,  // 2026-05-01 00:00:00 UTC
    EndTime:     1746662400,  // 2026-05-08 00:00:00 UTC
    MaxSize:     1000,
    MaxNumScore: 100,
    Category:    1,
})
```

---

## 二、API 参考

### 2.1 提交分数

**REST**: `POST /v2/leaderboard/{id}`

```go
// Go SDK
res, err := client.WriteLeaderboardRecord(context.Background(), &api.WriteLeaderboardRecordRequest{
    LeaderboardId: "weekly_scores",
    Record: &api.LeaderboardRecordWrite{
        Score:    1000,
        Subscore: 50,  // 可选：用于平局时排序
    },
})
```

**请求体**：
```json
{
    "score": 1000,
    "subscore": 50,
    "metadata": {"wave": 5}
}
```

**响应**：
```json
{
    "leaderboard_record": {
        "leaderboard_id": "weekly_scores",
        "owner_id": "uuid-xxxx",
        "username": "player_123",
        "score": 1000,
        "subscore": 50,
        "num_score": 1,
        "rank": 42,
        "create_time": "2026-04-01T10:00:00Z",
        "update_time": "2026-04-01T10:00:00Z"
    }
}
```

### 2.2 查询排行榜

#### 分页查询 Top N

**REST**: `GET /v2/leaderboard/{id}`

```go
res, err := client.ListLeaderboardRecords(context.Background(), &api.ListLeaderboardRecordsRequest{
    LeaderboardId: "weekly_scores",
    Limit:         proto.Int32(10),
    Cursor:        "",  // 第一页
})
```

**响应**：
```json
{
    "records": [
        {"rank": 1, "owner_id": "xxx", "score": 10000, "username": "champion"},
        {"rank": 2, "owner_id": "yyy", "score": 9500, "username": "runner_up"},
        ...
    ],
    "owner_records": [],
    "next_cursor": "eyJsb...>",
    "prev_cursor": ""
}
```

#### 获取自己附近的玩家（Haystack）

**REST**: `GET /v2/leaderboard/{id}/owner/{owner_id}`

```go
res, err := client.ListLeaderboardRecordsAroundOwner(context.Background(), &api.ListLeaderboardRecordsAroundOwnerRequest{
    LeaderboardId: "weekly_scores",
    OwnerId:       playerId,
    Limit:         proto.Int32(5),  // 返回 5 个在你附近的玩家
    Cursor:        "",
})
```

**使用场景**：
- 显示"你在第 42 名，前三名是：..."
- 比赛匹配：找到与自己分数相近的对手

### 2.3 查询玩家记录

```go
// 获取自己在这个排行榜的记录
res, err := client.ListLeaderboardRecords(context.Background(), &api.ListLeaderboardRecordsRequest{
    LeaderboardId: "weekly_scores",
    OwnerIds:      []string{playerId},
})
```

### 2.4 删除记录

```go
// 删除自己的分数
err := client.DeleteLeaderboardRecord(context.Background(), &api.DeleteLeaderboardRecordRequest{
    LeaderboardId: "weekly_scores",
})
```

---

## 三、配置详解

### 3.1 Sort Order（排序方式）

| 值 | 说明 | 适用场景 |
|------|------|----------|
| `DESC` (1) | 分数越高排名越高 | 游戏得分、击杀数 |
| `ASC` (0) | 分数越低排名越高 | 竞速耗时、高尔夫杆数 |

```go
SortOrder: api.SortOrder_SORT_ORDER_DESC  // 降序
```

### 3.2 Operator（分数计算）

| 值 | 说明 | SQL 逻辑 |
|------|------|----------|
| `BEST` (0) | 保留最优分 | `GREATEST(old, new)` |
| `SET` (1) | 直接覆盖 | `new_value` |
| `INCREMENT` (2) | 累加分数 | `old + new` |
| `DECREMENT` (3) | 递减分数 | `GREATEST(old - new, 0)` |

**示例**：
```go
// 保留最高分（典型 RPG 战斗分）
Operator: api.Operator_OPERATOR_BEST

// 累加分数（答题游戏）
Operator: api.Operator_OPERATOR_INCREMENT
```

### 3.3 Reset Schedule（Cron 表达式）

```
┌───────────── 分钟 (0-59)
│ ┌───────────── 小时 (0-23)
│ │ ┌───────────── 日 (1-31)
│ │ │ ┌───────────── 月 (1-12)
│ │ │ │ ┌───────────── 星期 (0-6, 0=周日)
│ │ │ │ │
* * * * *
```

**常用示例**：

| Cron | 含义 |
|------|------|
| `0 0 * * *` | 每天凌晨 |
| `0 0 * * 1` | 每周一凌晨 |
| `0 0 1 * *` | 每月1日凌晨 |
| `0 0 * * 0,6` | 每周六、周日凌晨 |
| `0 */4 * * *` | 每4小时 |

### 3.4 Duration（持续时间）

| 值 | 含义 |
|------|------|
| `0` | 普通排行榜（永久，需手动重置） |
| `86400000` | 1天锦标赛 |
| `604800000` | 7天锦标赛 |
| `2592000000` | 30天锦标赛 |

---

## 四、Tournament（锦标赛）专用

### 4.1 加入锦标赛

```go
err := client.JoinTournament(context.Background(), &api.JoinTournamentRequest{
    TournamentId: "world_cup_2026",
})
```

### 4.2 提交锦标赛分数

```go
res, err := client.WriteTournamentRecord(context.Background(), &api.WriteTournamentRecordRequest{
    TournamentId: "world_cup_2026",
    Record: &api.LeaderboardRecordWrite{
        Score:    100,
        Subscore: 5,
    },
})
```

### 4.3 查询锦标赛

```go
res, err := client.ListTournaments(context.Background(), &api.ListTournamentsRequest{
    CategoryStart: 1,
    CategoryEnd:    1,
    Limit:         10,
})
```

---

## 五、最佳实践

### 5.1 排行榜设计建议

**✅ 推荐做法**：
```go
// 1. 合理的分数粒度
// 避免浮点数，用整数（分）存储
Score: int64(分数 * 100)  // 12.34分 → 1234

// 2. 使用 subscore 处理平局
Score:    1000      // 主分：击杀数
Subscore: 5000      // 副分：存活时间（越短越好）
// 如果是 ASC 排序，subscore 应该越大越好

// 3. 设置提交次数限制
MaxNumScore: 100  // 最多提交100次，防止刷分
```

**❌ 避免做法**：
```go
// 1. 避免浮点数
Score: 12.34  // ❌ 精度问题

// 2. 避免无限制提交
MaxNumScore: 0  // ❌ 允许无限刷分

// 3. 避免用排行榜存储业务数据
// 只存排名相关数据，不要存 JSON metadata 过大
```

### 5.2 查询优化

```go
// ✅ 好的做法：使用 cursor 分页
cursor := ""
for {
    res, _ := client.ListLeaderboardRecords(ctx, &api.ListLeaderboardRecordsRequest{
        LeaderboardId: "weekly_scores",
        Limit:         100,
        Cursor:        cursor,
    })
    // 处理 records...
    if res.NextCursor == "" {
        break
    }
    cursor = res.NextCursor
}

// ❌ 避免的做法：使用大 OFFSET
res, _ := client.ListLeaderboardRecords(ctx, &api.ListLeaderboardRecordsRequest{
    LeaderboardId: "weekly_scores",
    Limit:         10,
    Offset:       10000,  // ❌ OFFSET 越大越慢
})
```

### 5.3 性能考虑

```go
// 1. 批量提交（如果有多个排行榜）
records := []*api.LeaderboardRecordWrite{
    {Score: 100},  // 排行榜1
    {Score: 200},  // 排行榜2
}
res, _ := client.WriteLeaderboardRecordMulti(ctx, &api.WriteLeaderboardRecordMultiRequest{
    Records: records,
})

// 2. 排行榜数量控制
// 单个 Nakama 实例建议：
// - 活跃排行榜: < 1000
// - 每个排行榜平均玩家: < 10万
```

### 5.4 安全建议

```go
// 1. 服务端提交模式（权威排行榜）
leaderboard, _ := client.CreateLeaderboard(ctx, &api.CreateLeaderboardRequest{
    Id:            "server_ruled_leaderboard",
    Authoritative: true,  // 只有服务端能提交
})

// 2. 客户端提交需要验证
// 在 Nakama Runtime 中验证分数合法性
func verifyScore(score int64) bool {
    // 实现防作弊逻辑
    return true
}
```

---

## 六、客户端集成

### 6.1 Unity

```csharp
// 提交分数
var record = await NAKAM.Find("weekly_scores").WriteRecord(new NLeaderboardRecordWrite
{
    Score = 1000,
    Subscore = 50
});
Debug.Log($"排名: {record.Rank}");

// 查询 Top 10
var list = await NAKAM.Find("weekly_scores").ListRecords(new NListLeaderboardRecordsRequest
{
    Limit = 10
});

// 获取自己附近的玩家
var around = await NAKAM.Find("weekly_scores").ListRecordsAroundOwner(userId, new NListLeaderboardRecordsAroundOwnerRequest
{
    Limit = 5
});
```

### 6.2 Godot

```gdscript
# 提交分数
var record = await NAKAM.leaderboards.write_record("weekly_scores", {
    "score": 1000,
    "subscore": 50
})
print("排名: ", record.rank)

# 查询排行榜
var list = await NAKAM.leaderboards.list_records("weekly_scores", {
    "limit": 10
})
```

### 6.3 HTTP API

```bash
# 提交分数
curl -X POST "http://localhost:7350/v2/leaderboard/weekly_scores" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"score": 1000}'

# 查询排行榜
curl "http://localhost:7350/v2/leaderboard/weekly_scores?limit=10" \
  -H "Authorization: Bearer $TOKEN"
```

---

## 七、监控与调试

### 7.1 查看排行榜状态

```bash
# 查看所有排行榜
curl "http://localhost:7350/v2/leaderboard" \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 查看特定排行榜记录数
curl "http://localhost:7350/v2/leaderboard/weekly_scores" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

### 7.2 常见问题排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 提交分数失败 | 排行榜不存在 | 先创建排行榜 |
| 排名不更新 | 分数计算模式是 BEST，且新分数更低 | 确认分数是否真的更高 |
| 查询超时 | 排行榜数据量过大 | 考虑分区或优化 |
| 重置不生效 | Cron 表达式错误 | 检查 `reset_schedule` 格式 |

### 7.3 日志分析

```yaml
# nakama.yaml
logging:
  level: info
  # 开启排行榜调试日志
  logger:
    name: "nakama.modules.leaderboard"
    level: debug
```

---

## 八、迁移指南

### 8.1 从其他排行榜迁移

```go
// 批量导入历史数据
func migrateLeaderboard(ctx context.Context, leaderboardId string, records []LegacyRecord) {
    for _, r := range records {
        client.WriteLeaderboardRecord(ctx, &api.WriteLeaderboardRecordRequest{
            LeaderboardId: leaderboardId,
            Record: &api.LeaderboardRecordWrite{
                Score:    r.Score,
                Subscore: r.Subscore,
            },
        }, nakama.WithUserId(r.OwnerId))  // 指定 owner
    }
}
```

### 8.2 数据库直接操作

```sql
-- 直接创建排行榜（不推荐，仅用于迁移）
INSERT INTO leaderboard (id, sort_order, operator, duration, create_time)
VALUES ('legacy_leaderboard', 1, 0, 0, EXTRACT(EPOCH FROM NOW()) * 1000);

-- 批量导入记录
INSERT INTO leaderboard_record (leaderboard_id, expiry_time, score, subscore, owner_id, num_score, create_time, update_time)
SELECT 'legacy_leaderboard', 0, score, subscore, owner_id, 1, create_time, update_time
FROM legacy_table;
```

---

## 九、相关资源

- [官方文档](https://heroiclabs.com/docs/leaderboards/)
- [API 文档](https://heroiclabs.com/docs/apibyname/leaderboards/)
- [Go SDK](https://github.com/heroiclabs/nakama-common)
- [Unity SDK](https://github.com/heroiclabs/nakama-unity)
- [Godot SDK](https://github.com/heroiclabs/nakama-godot)

---

*文档版本：2026-04-01*
