# AWS GameLift 集成指南（第4部分）：AWS 资源配置清单与 IAM 权限

> 列出了 Nakama + GameLift 集成所需的全部 AWS 资源，按创建顺序排列。

---

## 1. 资源创建顺序

```
步骤  1 │ Aurora PostgreSQL 数据库          ← 持久化存储
步骤  2 │ SNS FIFO 主题                    ← GameLift 事件发布
步骤  3 │ SQS FIFO 队列                    ← Nakama 事件消费
步骤  4 │ S3 存储桶                         ← 游戏构建包存储
步骤  5 │ IAM 角色（GameLift 读 S3）       ← GameLift 下载构建
步骤  6 │ IAM 用户（Nakama 调 API）        ← Nakama 访问 GameLift
步骤  7 │ GameLift Build                   ← 游戏构建版本
步骤  8 │ GameLift Fleet                   ← 服务器实例池
步骤  9 │ GameLift Alias                   ← 舰队别名
步骤 10 │ GameLift Placement Queue         ← 会话放置入口
步骤 11 │ 部署 Nakama 服务器               ← 配置环境变量启动
```

---

## 2. 资源依赖关系

```
S3 存储桶 ──► GameLift Build ──► GameLift Fleet ──► GameLift Alias
                                    │                    │
IAM 角色(读S3) ────────────────────┘                    │
                                                         ▼
                                                    Placement Queue
                                                         │
SNS 主题 ──► SQS 队列                                  │
               │                                        │
Nakama ◄───────┴──────── IAM 用户(调API) ◄─────────────┘
   │
   ▼
Aurora PostgreSQL
```

---

## 3. 步骤 1：Aurora PostgreSQL

> 详见 [第3部分 - 数据库持久化方案](./03-数据库持久化方案.md)

| 配置项 | 值 |
|--------|------|
| 引擎 | Aurora PostgreSQL 16.x |
| 集群标识符 | `nakama-db` |
| 用户名 / 数据库 | `nakama` |
| 测试实例 | `db.t4g.medium` |
| 生产实例 | `db.r7g.large` |
| VPC | 与其他资源同一 VPC |
| 安全组 | 允许 Nakama 访问 5432 |

**记录：** `集群端点地址`

---

## 4. 步骤 2：SNS FIFO 主题

**路径：** AWS 控制台 → SNS → 创建主题

| 配置项 | 值 |
|--------|------|
| 类型 | **FIFO** |
| 名称 | `fleet-game-session-placement.fifo` |

**必须配置访问策略**（允许 GameLift 发布消息）：

```json
{
  "Version": "2008-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "gamelift.amazonaws.com" },
    "Action": "SNS:Publish",
    "Resource": "arn:aws:sns:us-east-1:YOUR_ACCOUNT:fleet-game-session-placement.fifo"
  }]
}
```

**记录：** `SNS 主题 ARN`

---

## 5. 步骤 3：SQS FIFO 队列

**路径：** AWS 控制台 → SQS → 创建队列

| 配置项 | 值 |
|--------|------|
| 类型 | **FIFO** |
| 名称 | `fleet-placement-events.fifo` |
| 可见性超时 | 30 秒 |

**必须配置访问策略**（允许 SNS 发送消息）：

```json
{
  "Version": "2008-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "sns.amazonaws.com" },
    "Action": "SQS:SendMessage",
    "Resource": "arn:aws:sqs:us-east-1:YOUR_ACCOUNT:fleet-placement-events.fifo",
    "Condition": {
      "ArnEquals": { "aws:SourceArn": "arn:aws:sns:us-east-1:YOUR_ACCOUNT:fleet-game-session-placement.fifo" }
    }
  }]
}
```

**必须订阅 SNS 主题：**

```
SNS 控制台 → 选择主题 → 创建订阅
  ├── 协议: SQS
  └── 终端节点: 你的 SQS 队列 ARN
```

**记录：** `SQS 队列 URL`

---

## 6. 步骤 4：S3 存储桶

| 配置项 | 值 |
|--------|------|
| 名称 | `my-game-server-builds`（全局唯一） |
| 区域 | 与 GameLift **同一区域** |
| 阻止公共访问 | 全部启用 |

上传你的 Headless Server ZIP 构建包到此存储桶。

---

## 7. 步骤 5：IAM 角色（GameLift 读 S3）

让 GameLift 从 S3 下载构建包。

**信任策略：**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "gamelift.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

**权限策略：**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::my-game-server-builds",
      "arn:aws:s3:::my-game-server-builds/*"
    ]
  }]
}
```

**记录：** `角色 ARN`

---

## 8. 步骤 6：IAM 用户（Nakama 调用 GameLift API + SQS）

让 Nakama 插件能调用 GameLift API 和读取 SQS 队列。

**创建用户** `NakamaGameLiftUser`，勾选"编程访问"（Access Key）。

**权限策略（最小权限）：**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GameLiftAPI",
      "Effect": "Allow",
      "Action": [
        "gamelift:StartGameSessionPlacement",
        "gamelift:DescribeGameSessionPlacement",
        "gamelift:StopGameSessionPlacement",
        "gamelift:SearchGameSessions",
        "gamelift:DescribeGameSessions",
        "gamelift:DescribeGameSessionDetails",
        "gamelift:CreatePlayerSession",
        "gamelift:DescribePlayerSessions",
        "gamelift:TerminateGameSession"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SQSRead",
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:us-east-1:YOUR_ACCOUNT:fleet-placement-events.fifo"
    }
  ]
}
```

> ⚠️ **Secret Access Key 只显示一次，务必保存！**

**记录：** `Access Key ID` + `Secret Access Key`

---

## 9. 步骤 7：GameLift Build

| 配置项 | 值 |
|--------|------|
| 名称 | `game-server-build-v1` |
| 操作系统 | Amazon Linux 2 |
| Server SDK | 5.0.0 |
| S3 位置 | 你的 ZIP 构建包 |
| IAM 角色 | 步骤 5 创建的角色 |

---

## 10. 步骤 8：GameLift Fleet

| 配置项 | 值 |
|--------|------|
| 名称 | `game-server-fleet` |
| 构建 | 步骤 7 创建的 Build |
| 实例类型 | `c4.large`（测试）/ `c5.large`（生产） |
| 启动路径 | ZIP 中的可执行文件，如 `server.x86_64` |
| 启动参数 | `-batchmode -nographics -logFile /local/game/logs/server.log` |
| 实例数 | 最小 0，最大 10 |
| 端口 | TCP/UDP `7000-8000`，IP `0.0.0.0/0` |

---

## 11. 步骤 9：GameLift Alias

| 配置项 | 值 |
|--------|------|
| 名称 | `game-server-alias` |
| 路由类型 | 终端节点（SIMPLE） |
| 目标 | 步骤 8 创建的 Fleet |

> Alias 的好处：未来更新 Fleet 后只改 Alias 指向，Nakama 和客户端代码无需修改。

**记录：** `Alias ID`（格式如 `alias-xxxxxxxxxx`）

---

## 12. 步骤 10：GameLift Placement Queue

| 配置项 | 值 |
|--------|------|
| 名称 | `game-session-placement` |
| 超时 | 30 秒 |
| 目的地 | 步骤 9 的 Alias |
| 事件通知 | 步骤 2 的 SNS 主题 |

> Placement Queue 是 Nakama 请求创建游戏会话的入口。

---

## 13. 步骤 11：部署 Nakama 服务器

将以上所有资源信息配置为 Nakama 的环境变量：

```bash
# 数据库连接
--database.address nakama:密码@aurora-cluster-endpoint:5432/nakama

# GameLift 集成（通过 runtime.env 传递）
--runtime.env GL_AWS_ACCESS_KEY=AKIAxxxxxxxxxxxxx
--runtime.env GL_AWS_SECRET_ACCESS_KEY=你的SecretKey
--runtime.env GL_AWS_REGION=us-east-1
--runtime.env GL_AWS_ALIAS_ID=alias-xxxxxxxxxx
--runtime.env GL_PLACEMENT_QUEUE_NAME=game-session-placement
--runtime.env GL_PLACEMENT_EVENTS_SQS_URL=https://sqs.us-east-1.amazonaws.com/YOUR_ACCOUNT/fleet-placement-events.fifo
```

**Docker Compose 完整配置示例：**

```yaml
services:
  nakama:
    image: registry.heroiclabs.com/heroiclabs/nakama:3.37.0
    entrypoint:
      - "/bin/sh"
      - "-ecx"
      - >
          /nakama/nakama migrate up --database.address nakama:密码@aurora-endpoint:5432/nakama &&
          exec /nakama/nakama
            --name nakama1
            --database.address nakama:密码@aurora-endpoint:5432/nakama
            --logger.level INFO
            --runtime.env GL_AWS_ACCESS_KEY=AKIAxxx
            --runtime.env GL_AWS_SECRET_ACCESS_KEY=xxx
            --runtime.env GL_AWS_REGION=us-east-1
            --runtime.env GL_AWS_ALIAS_ID=alias-xxx
            --runtime.env GL_PLACEMENT_QUEUE_NAME=game-session-placement
            --runtime.env GL_PLACEMENT_EVENTS_SQS_URL=https://sqs.us-east-1.amazonaws.com/ACCT/fleet-placement-events.fifo
    volumes:
      - ./:/nakama/data
    ports:
      - "7349:7349"
      - "7350:7350"
      - "7351:7351"
```

---

## 14. 创建完成后的检查清单

```
□ Aurora 集群状态: Available
□ SNS 主题存在，访问策略已配置
□ SQS 队列存在，已订阅 SNS 主题
□ S3 存储桶存在，构建包已上传
□ IAM 角色存在，信任策略和权限正确
□ IAM 用户存在，Access Key 已保存
□ GameLift Build 状态: Ready
□ GameLift Fleet 状态: Active
□ GameLift Alias 指向正确的 Fleet
□ GameLift Placement Queue 配置了 SNS 通知
□ Nakama 服务器能启动并连接 Aurora
□ Nakama 日志中出现 "GameLift Fleet Manager 注册成功"
```

---

## 15. 常见配置错误

| 问题 | 原因 | 解决 |
|------|------|------|
| Nakama 无法连接 Aurora | 安全组未开放 5432 或不在同一 VPC | 检查安全组入站规则 |
| SQS 收不到事件 | 未订阅 SNS 主题 | 重新创建订阅 |
| GameLift Build 创建失败 | IAM 角色无权读 S3 | 检查角色权限策略 |
| Fleet 无法变为 Active | 安全组端口未开放 | 开放 TCP/UDP 7000-8000 |
| Placement 超时 | Fleet 最小实例数为 0 且无空闲进程 | 增大最小实例数或等待冷启动 |
| Fleet Manager 注册失败 | 环境变量缺失或 Access Key 错误 | 检查所有 GL_ 开头的环境变量 |

---

> 上一篇：[第3部分 - 数据库持久化方案](./03-数据库持久化方案.md)  
> 下一篇：[第5部分 - Nakama 插件开发与部署](./05-Nakama插件开发与部署.md)
