# AWS GameLift 集成指南（第1部分）：概述与核心概念

> 本文档基于 Nakama v3.37.0 + AWS GameLift Servers 编写  
> 适用项目路径：`C:\Project\nakama\nakama`
> liuliwei:文档结论,如果不需要多人游戏gamelife的客户端sdk都不用接，可以接数据库存储服务

---

## 目录

- [AWS GameLift 集成指南（第1部分）：概述与核心概念](#aws-gamelift-集成指南第1部分概述与核心概念)
  - [目录](#目录)
  - [1. 什么是 AWS GameLift](#1-什么是-aws-gamelift)
    - [为什么需要它？](#为什么需要它)
  - [2. GameLift 的三大服务](#2-gamelift-的三大服务)
  - [3. 核心概念详解](#3-核心概念详解)
    - [3.1 Build（构建）](#31-build构建)
    - [3.2 Fleet（舰队）](#32-fleet舰队)
    - [3.3 Alias（别名）](#33-alias别名)
    - [3.4 Queue / Placement Queue（放置队列）](#34-queue--placement-queue放置队列)
    - [3.5 Game Session（游戏会话）](#35-game-session游戏会话)
    - [3.6 Player Session（玩家会话）](#36-player-session玩家会话)
  - [4. Headless Server 是什么](#4-headless-server-是什么)
    - [普通游戏 vs Headless Server](#普通游戏-vs-headless-server)
    - [如何制作 Headless Server](#如何制作-headless-server)
  - [5. 你的游戏需要 Headless Server 吗](#5-你的游戏需要-headless-server-吗)
  - [6. 整体架构：Nakama + GameLift 如何协作](#6-整体架构nakama--gamelift-如何协作)
  - [7. 一局游戏的完整生命周期](#7-一局游戏的完整生命周期)
  - [8. 参考资源](#8-参考资源)

---

## 1. 什么是 AWS GameLift

**Amazon GameLift** 是 AWS 提供的**全托管游戏服务器托管服务**，专为基于会话的多人在线游戏（session-based multiplayer games）设计。

它解决的核心问题是：**如何高效地创建、管理和销毁大量的游戏服务器进程。**

### 为什么需要它？

传统方式是自己买服务器、装系统、部署游戏服务器、手动扩缩容。这种方式的问题：

| 问题 | 说明 |
|------|------|
| 玩家数量波动大 | 白天 100 人，晚上 10000 人，固定服务器要么不够要么浪费 |
| 服务器生命周期管理复杂 | 每局游戏需要临时开一个服务器进程，打完要销毁 |
| 全球部署困难 | 玩家分布在全球各地，需要就近部署降低延迟 |
| 运维成本高 | 需要专人维护服务器、监控、故障恢复 |

GameLift 把这一切自动化了。

---

## 2. GameLift 的三大服务

| 服务 | 功能 |
|------|------|
| **GameLift Servers** | 托管专用游戏服务器（Headless Server），自动扩缩容 |
| **GameLift Streams** | 云游戏串流，将游戏画面以 1080p/60fps 串流到浏览器 |
| **GameLift FleetIQ** | 混合托管方案，同时管理自有服务器和云服务器 |

> 本文档主要关注 **GameLift Servers**，即游戏服务器托管方案。

---

## 3. 核心概念详解

### 3.1 Build（构建）

Build 是你的游戏服务器可执行文件**打包后的压缩包**（ZIP）。

- 包含你的 Headless Server 可执行文件 + 依赖文件
- 上传到 Amazon S3，GameLift 从 S3 下载并部署
- 每次更新游戏服务器代码，需要创建新的 Build

### 3.2 Fleet（舰队）

Fleet 是一组运行相同 Build 的 EC2 实例集合。

- 一个 Fleet 可以包含多台 EC2 实例
- 每台实例上可以运行**多个**游戏服务器进程
- GameLift 自动管理 Fleet 的扩缩容

```
Fleet "game-fleet-1"
├── EC2 实例 1（c4.large）
│   ├── 游戏服务器进程 1（端口 7000）← 对局 A 正在进行
│   ├── 游戏服务器进程 2（端口 7001）← 对局 B 正在进行
│   └── 游戏服务器进程 3（端口 7002）← 空闲，等待对局 C
│
├── EC2 实例 2（c4.large）
│   ├── 游戏服务器进程 4（端口 7000）← 对局 D 正在进行
│   └── 游戏服务器进程 5（端口 7001）← 空闲，等待对局 E
│
└── EC2 实例 3（c4.large）  ← GameLift 根据负载自动增减
    └── ...
```

### 3.3 Alias（别名）

Alias 是指向 Fleet 的一个"指针"，提供间接引用。

- 为什么需要 Alias？因为你可能会创建新版本的 Fleet，需要无缝切换
- 客户端和 Nakama 只引用 Alias ID，不直接引用 Fleet ID

```
Alias "alias-abc123"
  ├── 当前指向: Fleet "fleet-v2"（新版本）
  └── 之前指向: Fleet "fleet-v1"（旧版本，已退役）
```

### 3.4 Queue / Placement Queue（放置队列）

Queue 是 GameLift 的**游戏会话分配入口**。

- Nakama 不直接创建游戏会话，而是向 Placement Queue 提交"放置请求"
- GameLift 根据 Queue 的规则（延迟、区域、可用资源）自动选择最优的 Fleet/实例
- Queue 的事件（创建成功/失败/超时）通过 SNS → SQS 推送给 Nakama

```
Nakama 发送请求 → Placement Queue → GameLift 选择最优实例 → 启动游戏服务器进程
                                                    ↓
                                              SNS 通知事件
                                                    ↓
                                              SQS 队列暂存
                                                    ↓
                                              Nakama 轮询读取
```

### 3.5 Game Session（游戏会话）

一次对局就是一个 Game Session。

- 包含：会话 ID、所在实例 IP/端口、当前玩家数、最大玩家数、自定义属性
- Nakama 通过 GameLift API 管理这些会话

### 3.6 Player Session（玩家会话）

一个玩家加入一个 Game Session 的凭证。

- 每个玩家会获得一个唯一的 Player Session ID
- 客户端用这个 ID 连接 Headless Server，服务器验证合法性

---

## 4. Headless Server 是什么

"Headless" 字面意思是"没有头"——**没有画面、没有声音、没有 UI**。

### 普通游戏 vs Headless Server

```
普通游戏（你本地玩的）          Headless Server（跑在云上）
┌─────────────────────┐         ┌─────────────────────┐
│  渲染画面            │         │  ✗ 不渲染画面        │
│  播放音效            │   VS    │  ✗ 不播放音效        │
│  响应键盘/鼠标       │         │  ✗ 不接受输入        │
│  运行游戏逻辑        │         │  ✅ 只运行游戏逻辑    │
│  处理物理碰撞        │         │  ✅ 处理物理碰撞     │
│  同步玩家状态        │         │  ✅ 同步玩家状态     │
└─────────────────────┘         └─────────────────────┘
```

本质上是把游戏程序以"纯服务端逻辑"的方式运行，专门负责权威逻辑（碰撞、同步、判定）。

### 如何制作 Headless Server

以 Unity 为例：
1. 安装 GameLift Server SDK
2. 编写服务器初始化代码（处理生命周期事件）
3. 使用 Unity 的 "Dedicated Server Build Target" 导出
4. 将构建输出压缩为 ZIP 上传到 S3

---

## 5. 你的游戏需要 Headless Server 吗

**取决于游戏类型：**

| 游戏类型 | 需要 Headless Server | 说明 |
|---------|---------------------|------|
| 回合制 RPG、卡牌 | ❌ 不需要 | Nakama 的 Match Handler 就够了 |
| 棋牌、文字冒险 | ❌ 不需要 | 逻辑简单，Nakama 自身能处理 |
| 休闲消除、三消 | ❌ 不需要 | 单机或异步对战的逻辑 |
| MOBA、FPS、格斗 | ✅ 需要 | 高频率的帧同步/状态同步 |
| 开放世界 MMO | ✅ 需要 | 大量物理/碰撞/视野计算 |
| 赛车、体育游戏 | ✅ 需要 | 物理引擎必须跑服务端 |
| 大逃杀（吃鸡） | ✅ 需要 | 大量玩家实时同步 |

---

## 6. 整体架构：Nakama + GameLift 如何协作

```
                        【你的多人游戏后端】
                              │
            ┌─────────────────┴──────────────────┐
            ▼                                    ▼
      Nakama 服务器                        Headless Server
    （独立部署，长期运行）               （按对局临时创建，打完即销）
            │                                    │
    负责"元游戏"层面：                   负责"游戏内"层面：
    • 账户注册/登录                       • 角色位置同步
    • 好友/群组系统                       • 子弹碰撞判定
    • 背包/道具持久化                     • 游戏胜负判定
    • 排行榜                             • 物理引擎计算
    • 匹配系统（撮合玩家）                • 帧同步/状态同步
    • 充值/IAP                           • 玩家进出管理
    • 数据存档                           • 向 Nakama 回报状态
```

**关键点：Nakama 不跑在 GameLift 上，它是独立部署的后端服务。**

> 打个比方：**Nakama 是游戏大厅 + 后台系统，Headless Server 是临时开的一个对局房间**。大厅一直开着，房间用完就关掉。

---

## 7. 一局游戏的完整生命周期

```
① 玩家打开游戏
        │
        ▼
② 连接 Nakama，登录账号
        │
        ▼
③ 玩家点击"开始匹配"
   Nakama 匹配系统工作（找到段位相近、延迟合适的玩家）
        │
        ▼
④ Nakama 插件向 GameLift Placement Queue 提交放置请求
   "我需要一个新的游戏房间，最多 10 个玩家"
        │
        ▼
⑤ GameLift 在最优的 Fleet 实例上启动一个 Headless Server 进程
        │
        ▼
⑥ GameLift 通过 SNS → SQS 通知 Nakama：会话创建成功
   Nakama 收到通知，更新本地数据库
        │
        ▼
⑦ Nakama 调用 GameLift API 为每个匹配的玩家创建 Player Session
   将连接信息（IP、端口、Player Session ID）通知给客户端
        │
        ▼
⑧ 玩家绕过 Nakama，直接连接 Headless Server 开始游戏
   （Nakama 不参与游戏内的帧同步）
        │
        ▼
⑨ 游戏过程中，Headless Server 通过 RPC 向 Nakama 报告状态变化
   （玩家加入/离开、当前人数等）
        │
        ▼
⑩ 游戏结束，Headless Server 将结算数据发送给 Nakama
   Nakama 更新排行榜、发放奖励、更新存档
        │
        ▼
⑪ GameLift 销毁这个 Headless Server 进程，释放资源
   Nakama 清理对应的会话记录
```

---

## 8. 参考资源

| 资源 | 地址 |
|------|------|
| AWS GameLift 官方文档（全球版） | https://docs.aws.amazon.com/zh_cn/gamelift/ |
| AWS GameLift Servers 文档 | https://docs.aws.amazon.com/gameliftservers/ |
| GameLift 容器部署文档 | https://docs.aws.amazon.com/gameliftservers/latest/developerguide/containers-howitworks.html |
| GameLift 开发者指南 | https://docs.aws.amazon.com/gamelift/latest/developerguide/ |
| Nakama GameLift 集成官方文档 | https://heroiclabs.com/docs/nakama/guides/concepts/gamelift-integration/ |
| Nakama GameLift 插件 GitHub | https://github.com/heroiclabs/nakama-gamelift |
| Nakama GameLift 博客文章 | https://heroiclabs.com/blog/nakama-gamelift/ |
| AWS 中国区 GameLift 文档 | https://docs.amazonaws.cn/aws/latest/userguide/gamelift.html |
| AWS 中国区 GameLift 概览 | https://www.amazonaws.cn/documentation-overview/gamelift/ |

---

> 下一篇：[第2部分 - Nakama + GameLift 集成方案](./02-Nakama-GameLift集成方案.md)
