# Nakama TypeScript 开发指南

> 基于 Nakama v3 源码分析，专注于 TypeScript 业务开发

---

## 一、环境概述

### 1.1 Nakama 运行时架构

Nakama 是一个开源的分布式游戏服务端引擎，支持三种服务端脚本运行时：

| 语言 | 文件格式 | 运行时引擎 | 热更新支持 |
|------|----------|------------|------------|
| Lua | `.lua` | GopherLua（内嵌） | ❌ |
| JavaScript / TypeScript | `.js`（需预编译） | Goja（纯 Go 实现的 ES5.1+） | ❌ |
| Go 插件 | `.so`（编译产物） | Go 原生 plugin | ❌ |

### 1.2 JS 运行时特性

- **单一入口**：`index.js`（可通过 `runtime.js_entrypoint` 配置）
- **对象池**：`JsMinCount = 16`，`JsMaxCount = 32`
- **编译**：TypeScript 源码需先编译打包为单一 `index.js`
- **类型定义**：`@heroiclabs/nakama-runtime`

---

## 二、项目初始化

### 2.1 目录结构

```
my-game-server/
├── src/
│   ├── index.ts          # 入口文件
│   ├── rpc/              # RPC 函数
│   │   ├── daily_reward.ts
│   │   └── shop.ts
│   ├── match/             # Match Handler
│   │   └── chess.ts
│   ├── hooks/             # Before/After Hook
│   │   └── auth.ts
│   └── types.ts           # 自定义类型
├── package.json
├── tsconfig.json
└── build.mjs              # esbuild 打包脚本
```

### 2.2 安装依赖

```bash
npm init -y
npm install @heroiclabs/nakama-runtime
npm install -D typescript esbuild
```

### 2.3 配置文件

**package.json**
```json
{
  "scripts": {
    "build": "node build.mjs",
    "dev": "node build.mjs --watch"
  },
  "devDependencies": {
    "@heroiclabs/nakama-runtime": "^3.0.0",
    "esbuild": "^0.20.0",
    "typescript": "^5.0.0"
  }
}
```

**tsconfig.json**
```json
{
  "compilerOptions": {
    "target": "ES5",
    "lib": ["ES6"],
    "strict": true,
    "noImplicitAny": true,
    "esModuleInterop": true,
    "outDir": "./build"
  },
  "include": ["src/**/*"]
}
```

**build.mjs**
```javascript
import * as esbuild from 'esbuild';

const isWatch = process.argv.includes('--watch');

const options = {
  entryPoints: ['src/index.ts'],
  bundle: true,
  platform: 'browser',
  target: 'es5',
  outfile: 'build/index.js',
  sourcemap: true,
  minify: false,
};

if (isWatch) {
  const ctx = await esbuild.context(options);
  await ctx.watch();
  console.log('Watching for changes...');
} else {
  await esbuild.build(options);
  console.log('Build complete!');
}
```

---

## 三、入口与初始化

### 3.1 InitModule 函数

每个模块必须导出一个 `InitModule` 函数，这是 Nakama 调用的唯一入口：

```typescript
import { dailyCheckinRpc } from './rpc/daily_checkin';
import { chessMatch } from './match/chess';
import { beforeAuthEmail } from './hooks/auth';

const InitModule: nkruntime.InitModule = function(
    ctx: nkruntime.Context,
    logger: nkruntime.Logger,
    nk: nkruntime.Nakama,
    initializer: nkruntime.Initializer
) {
    // 注册 RPC
    initializer.registerRpc('daily_checkin', dailyCheckinRpc);

    // 注册 Match Handler
    initializer.registerMatch('chess_match', chessMatch);

    // 注册 Hook
    initializer.registerBeforeAuthenticateEmail(beforeAuthEmail);

    logger.info('Game server module initialized');
};
```

---

## 四、RPC 函数开发

### 4.1 定义 RPC 函数

```typescript
// src/rpc/daily_reward.ts
export const dailyRewardRpc: nkruntime.RpcFunction = function(
    ctx: nkruntime.Context,
    logger: nkruntime.Logger,
    nk: nkruntime.Nakama,
    payload: string
): string {
    // 解析输入
    const input = JSON.parse(payload);

    // 更新钱包
    const changeset = { coins: 100 };
    nk.walletUpdate(ctx.userId, changeset, {}, false);

    // 记录日志
    logger.info('Daily reward granted to %s', ctx.userId);

    // 返回结果
    return JSON.stringify({ success: true, coins: 100 });
};
```

### 4.2 客户端调用示例

```
POST /v2/rpc/daily_reward
Authorization: Bearer <session_token>
Content-Type: application/json

{"payload": "{}"}
```

---

## 五、Match Handler 开发

### 5.1 七个生命周期函数

```typescript
// src/match/chess.ts
export const chessMatch = {
    matchInit: chessMatchInit,
    matchJoinAttempt: chessMatchJoinAttempt,
    matchJoin: chessMatchJoin,
    matchLeave: chessMatchLeave,
    matchLoop: chessMatchLoop,
    matchTerminate: chessMatchTerminate,
    matchSignal: chessMatchSignal,
};

// 初始化
const chessMatchInit: nkruntime.MatchInitFunction = function(ctx, logger, nk, params) {
    return {
        state: {
            board: Array(64).fill(null),
            players: {} as Record<string, PlayerInfo>,
            turn: 'white',
        },
        tickRate: 10,
        label: 'chess',
    };
};

// 玩家加入验证
const chessMatchJoinAttempt: nkruntime.MatchJoinAttemptFunction = function(
    ctx, logger, nk, dispatcher, tick, state, presence, metadata
) {
    const s = state as GameState;
    const accept = Object.keys(s.players).length < 2;
    return { state: s, accept, rejectMessage: accept ? '' : 'Room is full' };
};

// 玩家加入
const chessMatchJoin: nkruntime.MatchJoinFunction = function(
    ctx, logger, nk, dispatcher, tick, state, presences
) {
    const s = state as GameState;
    for (const p of presences) {
        s.players[p.userId] = {
            color: Object.keys(s.players).length === 0 ? 'white' : 'black'
        };
    }
    dispatcher.broadcastMessage(1, JSON.stringify(s), null, null, true);
    return { state: s };
};

// 玩家离开
const chessMatchLeave: nkruntime.MatchLeaveFunction = function(
    ctx, logger, nk, dispatcher, tick, state, presences
) {
    const s = state as GameState;
    for (const p of presences) {
        delete s.players[p.userId];
    }
    return { state: s };
};

// 游戏主循环
const chessMatchLoop: nkruntime.MatchLoopFunction = function(
    ctx, logger, nk, dispatcher, tick, state, messages
) {
    const s = state as GameState;

    for (const msg of messages) {
        const data = JSON.parse(nk.binaryToString(msg.data));
        if (data.op === 'move') {
            applyMove(s, msg.sender.userId, data.from, data.to);
            dispatcher.broadcastMessage(2, JSON.stringify(s), null, null, true);
        }
    }

    if (Object.keys(s.players).length === 0) return null;
    return { state: s };
};

// 终止
const chessMatchTerminate: nkruntime.MatchTerminateFunction = function(
    ctx, logger, nk, dispatcher, tick, state, graceSeconds
) {
    dispatcher.broadcastMessage(99, JSON.stringify({ msg: 'server_shutdown' }));
    return { state };
};

// 信号
const chessMatchSignal: nkruntime.MatchSignalFunction = function(
    ctx, logger, nk, dispatcher, tick, state, data
) {
    return { state, data: 'signal_ack' };
};
```

---

## 六、Hook 开发

### 6.1 Before Hook（拦截请求）

```typescript
// src/hooks/auth.ts
export const beforeAuthEmail: nkruntime.BeforeHookFunction<nkruntime.AuthenticateEmailRequest> =
function(ctx, logger, nk, data) {
    // 拦截：禁止特定域名注册
    if (data.email?.endsWith('@blocked.com')) {
        throw Error('This email domain is not allowed');
    }
    return data;
};
```

### 6.2 After Hook（请求后处理）

```typescript
export const afterAuthEmail: nkruntime.AfterHookFunction<
    nkruntime.Session,
    nkruntime.AuthenticateEmailRequest
> = function(ctx, logger, nk, out, inp) {
    logger.info('User logged in: %s', ctx.userId);
    // 可发送欢迎通知等
    nk.notificationSend(ctx.userId, 'Welcome!', {}, 1, '', true);
};
```

---

## 七、存储与钱包

### 7.1 Storage 读写

```typescript
// 写入
nk.storageWrite([{
    collection: 'player_data',
    key: 'profile',
    userId: ctx.userId,
    value: { level: 10, exp: 500 },
    permissionRead: 1,
    permissionWrite: 0,
}]);

// 读取
const objects = nk.storageRead([{
    collection: 'player_data',
    key: 'profile',
    userId: ctx.userId,
}]);
const profile = objects[0]?.value;
```

### 7.2 钱包操作

```typescript
// 增加货币
nk.walletUpdate(userId, { gold: 100, gems: 5 }, { source: 'quest' }, false);

// 扣除货币
nk.walletUpdate(userId, { gold: -50 }, { source: 'purchase' }, false);

// 查询
const account = nk.accountGetId(userId);
const wallet = JSON.parse(account.wallet);
```

---

## 八、部署

### 8.1 构建并部署

```bash
# 1. 编译 TypeScript
npm run build

# 2. 复制到 Nakama modules 目录
cp build/index.js /nakama/data/modules/index.js

# 3. 重启 Nakama
docker-compose restart nakama
```

### 8.2 Docker 配置

```yaml
# docker-compose.yml
version: '3'
services:
  nakama:
    image: heroiclabs/nakama:3.x.x
    volumes:
      - ./build:/nakama/data/modules
    environment:
      - NAKAMA_RUNTIME_JS_ENTRYPOINT=index.js
    ports:
      - "7349:7349"
      - "7350:7350"
      - "7351:7351"
```

---

## 九、调试建议

### 9.1 日志输出

```typescript
logger.info('User %s performed action', ctx.userId);
logger.warn('Low balance: %d', balance);
logger.error('Database error: %s', err.message);
```

### 9.2 常见错误码

```typescript
throw { message: 'Permission denied', code: nkruntime.Codes.PERMISSION_DENIED };
throw new Error('Internal error');
```

| 错误码 | 说明 |
|--------|------|
| OK | 成功 |
| NOT_FOUND | 未找到 |
| ALREADY_EXISTS | 已存在 |
| PERMISSION_DENIED | 权限不足 |
| UNAUTHENTICATED | 未认证 |
| INVALID_ARGUMENT | 参数无效 |
| INTERNAL | 内部错误 |

---

## 十、下一步

关于热更新方案，请参阅配套文档：**Nakama_TypeScript_热更新方案.md**
