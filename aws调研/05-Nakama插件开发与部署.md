# AWS GameLift 集成指南（第5部分）：Nakama 插件开发与部署

> 本文档讲解如何创建 Nakama Go 插件项目，集成 GameLift Fleet Manager。

---

## 1. 插件项目结构

```
nakama-gamelift-plugin/
├── go.mod                  # Go 模块定义
├── go.sum                  # 依赖锁定
├── main.go                 # 插件入口（InitModule）
├── matchmaker.go           # 匹配成功后的处理逻辑
└── README.md
```

**重要：** 这个项目与你的 Nakama 源码（`C:\Project\nakama\nakama`）是**分开的**。插件编译为 `.so` 文件后放入 Nakama 的 `data/modules/` 目录加载。

---

## 2. 初始化插件项目

```bash
mkdir nakama-gamelift-plugin
cd nakama-gamelift-plugin

# 初始化 Go 模块
go mod init nakama-gamelift-plugin

# 安装依赖
go get github.com/heroiclabs/nakama-common@v1.45.0
go get github.com/heroiclabs/nakama-gamelift/fleetmanager
```

---

## 3. main.go — 插件入口

```go
package main

import (
	"context"
	"database/sql"

	"github.com/heroiclabs/nakama-common/runtime"
	"github.com/heroiclabs/nakama-gamelift/fleetmanager"
)

// InitModule 是 Nakama Go 插件的唯一入口函数（必须有）
func InitModule(
	ctx context.Context,
	logger runtime.Logger,
	db *sql.DB,
	nk runtime.NakamaModule,
	initializer runtime.Initializer,
) error {
	// 从环境变量读取 AWS 配置
	env := ctx.Value(runtime.RUNTIME_CTX_ENV).(map[string]string)

	// 创建 GameLift Fleet Manager 配置
	cfg := fleetmanager.NewGameLiftConfig(
		env["GL_AWS_ACCESS_KEY"],
		env["GL_AWS_SECRET_ACCESS_KEY"],
		env["GL_AWS_REGION"],
		env["GL_AWS_ALIAS_ID"],
		env["GL_PLACEMENT_QUEUE_NAME"],
		env["GL_PLACEMENT_EVENTS_SQS_URL"],
	)

	// 创建 Fleet Manager 实例
	glfm, err := fleetmanager.NewGameLiftFleetManager(ctx, logger, db, initializer, nk, cfg)
	if err != nil {
		logger.Error("GameLift Fleet Manager 初始化失败: %v", err)
		return err
	}

	// 注册 Fleet Manager 到 Nakama
	if err := initializer.RegisterFleetManager(glfm); err != nil {
		logger.Error("注册 Fleet Manager 失败: %v", err)
		return err
	}

	// 注册匹配成功后的钩子
	if err := initializer.RegisterMatchmakerMatched(matchmakerMatchedHandler); err != nil {
		return err
	}

	logger.Info("GameLift Fleet Manager 插件加载成功")
	return nil
}
```

---

## 4. matchmaker.go — 匹配逻辑

```go
package main

import (
	"context"
	"database/sql"

	"github.com/heroiclabs/nakama-common/runtime"
)

// 匹配成功后的处理：查找或创建游戏会话，通知玩家连接
func matchmakerMatchedHandler(
	ctx context.Context,
	logger runtime.Logger,
	db *sql.DB,
	nk runtime.NakamaModule,
	entries []runtime.MatchmakerEntry,
) (string, error) {

	// 获取 Fleet Manager
	fm, err := nk.GetFleetManager()
	if err != nil {
		logger.Error("获取 Fleet Manager 失败: %v", err)
		return "", err
	}

	// 提取匹配到的玩家 ID
	playerIds := make([]string, 0, len(entries))
	for _, entry := range entries {
		playerIds = append(playerIds, entry.GetPresence().GetUserId())
	}

	// 第一步：查找可加入的现有会话
	instances, _, err := fm.List(ctx, "+value.playerCount:<=5", 1, "")
	if err == nil && len(instances) > 0 {
		// 找到可用会话，加入它
		sessionInfos, err := fm.Join(ctx, instances[0].GetId(), playerIds, nil)
		if err != nil {
			logger.Error("加入会话失败: %v", err)
			return "", err
		}
		notifyPlayers(ctx, nk, logger, playerIds, sessionInfos)
		return "", nil
	}

	// 第二步：没有可用会话，创建新的（异步）
	err = fm.Create(ctx, 10, playerIds, nil, nil,
		func(status runtime.FmCreateStatus, instanceInfo *runtime.InstanceInfo,
			sessionInfos []*runtime.SessionInfo, metadata map[string]any, createErr error) {

			switch status {
			case runtime.CreateSuccess:
				logger.Info("游戏会话创建成功: IP=%s Port=%d",
					instanceInfo.GetIpAddress(), instanceInfo.GetPort())
				notifyPlayers(ctx, nk, logger, playerIds, sessionInfos)

			case runtime.CreateTimeout:
				logger.Warn("游戏会话创建超时")
				notifyMatchFailed(ctx, nk, logger, playerIds, "创建超时，请稍后重试")

			case runtime.CreateFailed:
				logger.Error("游戏会话创建失败: %v", createErr)
				notifyMatchFailed(ctx, nk, logger, playerIds, "创建失败")
			}
		})

	return "", err
}

// 通知玩家连接信息
func notifyPlayers(
	ctx context.Context,
	nk runtime.NakamaModule,
	logger runtime.Logger,
	playerIds []string,
	sessionInfos []*runtime.SessionInfo,
) {
	for i, playerId := range playerIds {
		if i >= len(sessionInfos) {
			break
		}
		si := sessionInfos[i]
		content := map[string]interface{}{
			"ip":                si.GetIpAddress(),
			"port":              si.GetPort(),
			"player_session_id": si.GetSessionId(),
		}
		err := nk.NotificationSend(ctx, playerId, "game_server_ready", content, 1, "", true)
		if err != nil {
			logger.Error("通知玩家 %s 失败: %v", playerId, err)
		}
	}
}

// 通知匹配失败
func notifyMatchFailed(
	ctx context.Context,
	nk runtime.NakamaModule,
	logger runtime.Logger,
	playerIds []string,
	reason string,
) {
	for _, playerId := range playerIds {
		content := map[string]interface{}{
			"reason": reason,
		}
		_ = nk.NotificationSend(ctx, playerId, "match_failed", content, 1, "", true)
	}
}
```

---

## 5. 编译插件

### 必须在 Linux 环境编译（或交叉编译）

Nakama 运行在 Linux Docker 容器中，所以 `.so` 文件必须是 Linux 格式。

**方式一：Docker 交叉编译（推荐，在 Windows 上也能用）**

```bash
# 使用 Nakama 官方镜像编译
docker run --rm -v $(pwd):/build -w /build \
  golang:1.22 \
  go build -buildmode=plugin -trimpath -o backend.so .
```

**方式二：在 Linux 机器上直接编译**

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -buildmode=plugin -trimpath -o backend.so .
```

**方式三：使用 Go 1.21+ 的交叉编译**

```bash
set GOOS=linux
set GOARCH=amd64
set CGO_ENABLED=0
go build -buildmode=plugin -trimpath -o backend.so .
```

> 编译完成后会生成 `backend.so` 文件。

---

## 6. 部署插件到 Nakama

### 方式一：放入 data/modules 目录

```bash
# 将 backend.so 复制到 Nakama 的 modules 目录
cp backend.so /path/to/nakama/data/modules/
```

对应你的 `docker-compose.yml` 中已有的挂载：

```yaml
volumes:
  - ./:/nakama/data    # data/modules/ 会自动被 Nakama 扫描加载
```

### 方式二：Docker 构建自定义镜像

```dockerfile
FROM registry.heroiclabs.com/heroiclabs/nakama:3.37.0
COPY backend.so /nakama/data/modules/
```

```bash
docker build -t nakama-with-gamelift:3.37.0 .
```

---

## 7. 验证插件加载

启动 Nakama 后，查看日志中是否有以下内容：

```
INFO   GameLift Fleet Manager 插件加载成功
```

如果出现错误，常见原因：

| 错误 | 原因 | 解决 |
|------|------|------|
| `plugin load failed` | .so 文件不是 Linux 格式 | 在 Linux 环境重新编译 |
| `undefined symbol` | Go 版本不兼容 | 确保 Go 版本与 Nakama 编译版本一致 |
| `missing GL_AWS_*` | 环境变量未配置 | 检查 runtime.env 参数 |
| `invalid access key` | AWS 凭证错误 | 检查 Access Key |

---

## 8. 插件可扩展功能

除了 GameLift 集成，插件还可以添加你的业务逻辑：

### 8.1 自定义 RPC

```go
// 注册自定义 RPC 接口
initializer.RegisterRpc("buy_item", buyItemRpc)

func buyItemRpc(ctx context.Context, logger runtime.Logger,
	db *sql.DB, nk runtime.NakamaModule, payload string) (string, error) {
	// 处理购买道具逻辑
	return `{"success": true}`, nil
}
```

### 8.2 登录钩子

```go
// 玩家注册/登录后自动初始化数据
initializer.RegisterAfterAuthenticateEmail(func(
	ctx context.Context, logger runtime.Logger, db *sql.DB,
	nk runtime.NakamaModule, username, email, password string,
	created bool, account *runtime.Account, expiresAt int64,
) error {
	if created {
		// 新用户，发放新手礼包
		nk.WalletCreditUpdate(ctx, account.GetUser().GetId(),
			map[string]int64{"gold": 1000, "gem": 50}, nil, true)
	}
	return nil
})
```

### 8.3 存储校验

```go
// 防止客户端篡改数据
initializer.RegisterBeforeWriteStorage(func(
	ctx context.Context, logger runtime.Logger, db *sql.DB,
	nk runtime.NakamaModule, write *runtime.StorageWrite,
) (*runtime.StorageWrite, error) {
	// 校验写入数据的合法性
	if write.Collection == "player_wallet" {
		return nil, runtime.NewError("direct wallet write not allowed", 3)
	}
	return write, nil
})
```

---

## 9. Headless Server 端集成要点

Headless Server（Unity/Unreal 项目）需要做以下集成：

### 9.1 安装 GameLift Server SDK

```
Unity: 下载 GameLift Server SDK DLL → Assets/Plugins/
Unreal: 启用 Amazon GameLift 插件
```

### 9.2 处理生命周期事件

```csharp
// Unity C# 示例
void Start() {
    GameLiftServerAPI.InitSdk();
    // 告诉 GameLift 我准备好了
    GameLiftServerAPI.ProcessReady(OnStartGameSession, OnProcessTerminate, OnHealthCheck);
}

void OnStartGameSession(GameSession session) {
    // GameLift 分配了一个游戏会话
    GameLiftServerAPI.ActivateGameSession();
    // 开始你的游戏逻辑...
}

void OnProcessTerminate() {
    // 游戏会话要结束了
    // 1. 通知 Nakama 清理会话记录
    NakamaClient.RpcAsync("delete_instance_info", json);
    // 2. 告诉 GameLift 进程即将终止
    GameLiftServerAPI.ProcessEnding();
}

void OnHealthCheck() {
    return true; // 健康检查
}
```

### 9.3 处理玩家连接

```csharp
// 玩家加入
GameLiftServerAPI.AcceptPlayerSession(playerSessionId);
// 通知 Nakama 更新人数
NakamaClient.RpcAsync("update_instance_info", json);

// 玩家离开
GameLiftServerAPI.RemovePlayerSession(playerSessionId);
// 通知 Nakama 更新人数
NakamaClient.RpcAsync("update_instance_info", json);
```

---

## 10. 插件开发工作流总结

```
1. 创建 Go 插件项目（main.go + matchmaker.go）
2. 本地测试（可选，使用 Nakama 的 check 命令验证语法）
3. Linux 环境编译为 .so 文件
4. 复制 .so 到 Nakama data/modules/ 目录
5. 启动 Nakama，确认日志输出"加载成功"
6. 在 Headless Server 中集成 GameLift Server SDK
7. 端到端测试：客户端匹配 → Nakama 创建会话 → GameLift 启动服务器 → 玩家连接
```

---

> 上一篇：[第4部分 - AWS 资源配置与 IAM 权限](./04-AWS资源配置与IAM权限.md)  
> 下一篇：[第6部分 - 费用估算与常见问题](./06-费用估算与常见问题.md)
