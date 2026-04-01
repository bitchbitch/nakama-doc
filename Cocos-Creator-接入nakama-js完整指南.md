# Cocos Creator 接入 nakama-js 完整指南

> 本文档详细介绍如何在 Cocos Creator（2.x / 3.x）项目中集成 Heroic Labs 的 nakama-js SDK，实现游戏后端服务接入。

---

## 目录

1. [概述](#1-概述)
2. [准备工作](#2-准备工作)
3. [安装配置](#3-安装配置)
4. [快速入门](#4-快速入门)
5. [认证系统](#5-认证系统)
6. [Session 管理](#6-session-管理)
7. [常见问题](#7-常见问题)

---

## 1. 概述

### 1.1 什么是 nakama-js

**nakama-js** 是 [Heroic Labs](https://heroiclabs.com) 官方出品的 **Nakama 游戏服务器 JavaScript/TypeScript 客户端 SDK**。

### 1.2 Nakama 能做什么

| 功能类别 | 具体功能 |
|---------|---------|
| **账户系统** | 邮箱/密码、设备ID、第三方登录（Google/Facebook/Apple/Steam） |
| **社交系统** | 好友、群组、在线状态 |
| **游戏核心** | 排行榜、云存档、RPC远程调用、内购验证 |
| **实时通信** | 聊天频道、实时对战、自动匹配玩家、通知推送 |

### 1.3 Cocos Creator 版本兼容性

| Cocos Creator 版本 | 推荐集成方式 |
|-------------------|-------------|
| **3.x** | npm 安装 / 手动导入 UMD |
| **2.4.x** | 手动导入 + 插件脚本配置 |

> ⚠️ **重要提醒**：Cocos Creator 原生**不支持 `async/await` 和 Promise**，需要使用 polyfill 或回调函数方式处理异步操作。

---

## 2. 准备工作

### 2.1 环境要求

- **Nakama 服务器**：需要提前部署并运行 Nakama 服务
- **Cocos Creator**：建议使用 3.3 及以上版本
- **Node.js**：用于 npm 安装（可选）

### 2.2 获取 nakama-js SDK

**方式一：npm 安装（推荐）**

```bash
npm install @heroiclabs/nakama-js
```

**方式二：从 GitHub 下载**

1. 访问 [nakama-js GitHub Releases](https://github.com/heroiclabs/nakama-js/releases)
2. 下载最新版本的 `dist` 目录
3. 解压后获取以下文件：
   - `nakama-js.umd.js`（主库文件）
   - `nakama-js.esm.mjs`（ES Module 版本）
   - `nakama-js.cjs.js`（CommonJS 版本）
   - `api.gen.d.ts`（类型声明）

### 2.3 Nakama 服务器连接信息

默认配置（本地开发环境）：

| 配置项 | 默认值 | 说明 |
|-------|-------|------|
| Server Key | `defaultkey` | 服务器密钥 |
| Host | `127.0.0.1` | 服务器地址 |
| Port | `7350` | HTTP 端口 |
| SSL | `false` | 是否启用 SSL |

---

## 3. 安装配置

### 3.1 方式一：npm 安装（适合 Cocos Creator 3.x）

#### 步骤 1：初始化 npm

在项目根目录执行：

```bash
npm init -y
```

#### 步骤 2：安装 nakama-js

```bash
npm install @heroiclabs/nakama-js
```

#### 步骤 3：在 TypeScript/JavaScript 中导入

```typescript
import { Client, Session } from "@heroiclabs/nakama-js";

// 创建客户端
const client = new Client("defaultkey", "127.0.0.1", 7350);
```

#### 步骤 4：配置 tsconfig.json（如使用 TypeScript）

确保 `tsconfig.json` 包含以下配置：

```json
{
  "compilerOptions": {
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true
  }
}
```

---

### 3.2 方式二：手动导入 UMD 文件（适合所有版本）

#### 步骤 1：创建目录结构

在 Cocos Creator 项目的 `assets` 目录下创建：

```
assets/
└── libs/
    └── nakama/
        └── nakama-js.umd.js
```

#### 步骤 2：复制文件

将下载的 `nakama-js.umd.js` 文件复制到 `assets/libs/nakama/` 目录。

#### 步骤 3：配置为插件脚本

1. 在 Cocos Creator 编辑器中，打开 **资源管理器**
2. 选中 `nakama-js.umd.js` 文件
3. 在 **属性检查器** 中勾选 **「作为插件脚本」**

> 💡 不同 Cocos Creator 版本此选项位置可能略有不同，通常在属性面板底部。

#### 步骤 4：重命名文件（可选）

为了方便导入，建议将文件重命名为 `index.js`：

```
assets/libs/nakama/
└── index.js   ← 重命名自 nakama-js.umd.js
```

---

### 3.3 目录结构推荐

```
assets/
├── libs/
│   └── nakama/
│       ├── index.js           # nakama-js 主文件
│       └── api.gen.d.ts       # 类型声明文件
├── scripts/
│   ├── NakamaManager.ts       # Nakama 管理器（单例）
│   ├── NetworkManager.ts      # 网络管理
│   └── LoginScene.ts          # 登录场景
└── scenes/
    └── Login.scene
```

---

## 4. 快速入门

### 4.1 创建 Nakama 管理器

推荐创建一个统一的 Nakama 管理器类，负责所有与服务器的交互：

```typescript
// scripts/NakamaManager.ts

import { Client, Session } from "@heroiclabs/nakama-js";

export class NakamaManager {
    private static _instance: NakamaManager | null = null;
    
    // Nakama 客户端
    public client: Client;
    
    // 当前会话
    public session: Session | null = null;
    
    // 服务器配置
    private readonly serverKey = "defaultkey";
    private readonly host = "127.0.0.1";
    private readonly port = 7350;
    private readonly useSSL = false;
    private readonly timeout = 7000; // 毫秒
    
    private constructor() {
        // 创建 Nakama 客户端
        this.client = new Client(
            this.serverKey,
            this.host,
            this.port,
            this.useSSL,
            this.timeout
        );
    }
    
    public static getInstance(): NakamaManager {
        if (!NakamaManager._instance) {
            NakamaManager._instance = new NakamaManager();
        }
        return NakamaManager._instance;
    }
    
    /**
     * 获取设备ID（用于设备认证）
     */
    public getDeviceId(): string {
        // 使用 Cocos 的设备ID生成方法
        const deviceId = Math.random().toString(36).substring(2) + Date.now().toString(36);
        return deviceId;
    }
}
```

### 4.2 登录场景示例

```typescript
// scripts/LoginScene.ts

import { NakamaManager } from "./NakamaManager";

const { ccclass, property } = cc;

@ccclass("LoginScene")
export class LoginScene extends cc.Component {
    
    private nakama: NakamaManager = null!;
    
    onLoad() {
        this.nakama = NakamaManager.getInstance();
    }
    
    start() {
        // 尝试恢复登录或进行设备认证
        this.tryAutoLogin();
    }
    
    /**
     * 尝试自动登录（基于本地存储的Session）
     */
    private tryAutoLogin(): void {
        const storedToken = cc.sys.localStorage.getItem("nakama_token");
        
        if (storedToken) {
            // 尝试恢复 Session
            const session = this.nakama.client.restoreSession(storedToken);
            const currentTime = Date.now() / 1000;
            
            if (!session.isexpired(currentTime)) {
                // Session 有效，直接进入游戏
                this.nakama.session = session;
                this.onLoginSuccess();
                return;
            }
        }
        
        // Session 无效或不存在，进行设备认证
        this.deviceLogin();
    }
    
    /**
     * 设备认证登录
     */
    private deviceLogin(): void {
        const deviceId = this.nakama.getDeviceId();
        const username = "Player" + Math.floor(Math.random() * 10000);
        
        this.nakama.client.authenticateDevice(
            deviceId,      // 设备ID
            true,          // 自动创建账户
            username       // 用户名
        ).then((session) => {
            cc.log("设备认证成功！用户ID:", session.user_id);
            
            // 保存 Session Token
            cc.sys.localStorage.setItem("nakama_token", session.token);
            
            this.nakama.session = session;
            this.onLoginSuccess();
            
        }).catch((error) => {
            cc.error("认证失败:", JSON.stringify(error));
            this.onLoginFailed(error);
        });
    }
    
    /**
     * 登录成功处理
     */
    private onLoginSuccess(): void {
        cc.log("登录成功，正在加载游戏...");
        cc.director.loadScene("MainScene");
    }
    
    /**
     * 登录失败处理
     */
    private onLoginFailed(error: any): void {
        cc.dialog.alert("登录失败，请检查网络后重试", () => {
            this.deviceLogin();
        });
    }
}
```

### 4.3 运行测试

1. 在 Cocos Creator 编辑器中打开项目
2. 创建登录场景，挂载 `LoginScene` 组件
3. 点击编辑器顶部 **运行** 按钮
4. 观察控制台输出，确认认证是否成功

---

## 5. 认证系统

nakama-js 支持多种认证方式，以下是 Cocos Creator 中的实现示例：

### 5.1 设备认证（推荐移动游戏）

```typescript
/**
 * 设备认证 - 适合移动游戏，无需注册
 */
deviceAuth(): void {
    const deviceId = this.getOrCreateDeviceId();
    
    this.nakama.client.authenticateDevice(deviceId, true, "PlayerName")
        .then((session) => {
            cc.log("设备认证成功");
            this.saveSession(session);
        })
        .catch((err) => cc.error("设备认证失败:", err));
}

/**
 * 获取或创建设备ID
 */
private getOrCreateDeviceId(): string {
    let deviceId = cc.sys.localStorage.getItem("device_id");
    if (!deviceId) {
        deviceId = "device_" + Date.now() + "_" + Math.random().toString(36).substr(2);
        cc.sys.localStorage.setItem("device_id", deviceId);
    }
    return deviceId;
}
```

### 5.2 邮箱认证

```typescript
/**
 * 邮箱认证
 */
emailAuth(email: string, password: string): void {
    const createAccount = true;
    const username = "User" + Math.floor(Math.random() * 10000);
    
    this.nakama.client.authenticateEmail(email, password, createAccount, username)
        .then((session) => {
            cc.log("邮箱认证成功");
            this.saveSession(session);
        })
        .catch((err) => cc.error("邮箱认证失败:", err));
}
```

### 5.3 自定义认证

```typescript
/**
 * 自定义认证 - 需要服务端配合
 */
customAuth(customId: string): void {
    const vars = {
        platform: cc.sys.platform,
        version: "1.0.0"
    };
    
    this.nakama.client.authenticateCustom(customId, true, undefined, vars)
        .then((session) => {
            cc.log("自定义认证成功");
            this.saveSession(session);
        })
        .catch((err) => cc.error("自定义认证失败:", err));
}
```

### 5.4 第三方认证

```typescript
/**
 * Facebook 认证
 */
facebookAuth(oauthToken: string): void {
    const importFriends = true;
    
    this.nakama.client.authenticateFacebook(oauthToken, true, undefined, importFriends)
        .then((session) => {
            cc.log("Facebook认证成功");
            this.saveSession(session);
        })
        .catch((err) => cc.error("Facebook认证失败:", err));
}

/**
 * Google 认证
 */
googleAuth(oauthToken: string): void {
    this.nakama.client.authenticateGoogle(oauthToken, true)
        .then((session) => {
            cc.log("Google认证成功");
            this.saveSession(session);
        })
        .catch((err) => cc.error("Google认证失败:", err));
}

/**
 * Apple 认证
 */
appleAuth(identityToken: string): void {
    this.nakama.client.authenticateApple(identityToken, true)
        .then((session) => {
            cc.log("Apple认证成功");
            this.saveSession(session);
        })
        .catch((err) => cc.error("Apple认证失败:", err));
}
```

---

## 6. Session 管理

### 6.1 保存 Session

```typescript
/**
 * 保存 Session 到本地存储
 */
private saveSession(session: Session): void {
    // 保存认证Token
    cc.sys.localStorage.setItem("nakama_token", session.token);
    
    // 保存刷新Token（用于刷新过期Session）
    if (session.refresh_token) {
        cc.sys.localStorage.setItem("nakama_refresh_token", session.refresh_token);
    }
    
    // 保存用户名（用于显示）
    cc.sys.localStorage.setItem("nakama_username", session.username);
    
    this.nakama.session = session;
}
```

### 6.2 恢复 Session

```typescript
/**
 * 从本地存储恢复 Session
 */
public restoreSession(): Session | null {
    const token = cc.sys.localStorage.getItem("nakama_token");
    if (!token) return null;
    
    const session = this.nakama.client.restoreSession(token);
    const currentTime = Date.now() / 1000;
    
    if (session.isexpired(currentTime)) {
        cc.log("Session 已过期，需要重新登录");
        return null;
    }
    
    return session;
}
```

### 6.3 自动刷新 Session

```typescript
/**
 * 检查并刷新即将过期的 Session
 */
public async ensureValidSession(): Promise<Session> {
    if (!this.nakama.session) {
        throw new Error("No session available");
    }
    
    const currentTime = Date.now() / 1000;
    const expireTime = this.nakama.session.expires_at;
    
    // 如果 Session 在 5 分钟内过期，刷新它
    if (expireTime - currentTime < 5 * 60) {
        try {
            this.nakama.session = await this.nakama.client.sessionRefresh(this.nakama.session);
            this.saveSession(this.nakama.session);
            cc.log("Session 已自动刷新");
        } catch (error) {
            cc.error("Session 刷新失败，需要重新登录:", error);
            this.logout();
        }
    }
    
    return this.nakama.session;
}
```

### 6.4 登出

```typescript
/**
 * 登出 - 清除本地存储并断开连接
 */
public logout(): void {
    // 清除本地存储
    cc.sys.localStorage.removeItem("nakama_token");
    cc.sys.localStorage.removeItem("nakama_refresh_token");
    
    this.nakama.session = null;
    
    // 加载登录场景
    cc.director.loadScene("Login");
}
```

---

## 7. 常见问题

### 7.1 问题：UMD 模块导入报错

**错误信息**：`nakama is not defined`

**原因**：UMD 模块未正确加载到全局作用域

**解决方案**：

1. 确保文件已设置为「插件脚本」
2. 确保插件脚本在游戏脚本之前加载
3. 或者使用适配层脚本：

```typescript
// 创建 adapter.ts 文件

// 加载 UMD 库
import * as nakama from "../libs/nakama/index.js";

export default nakama;
```

### 7.2 问题：Cocos Creator 不支持 async/await

**原因**：Cocos Creator 的 JavaScript 运行时不支持 ES6+ 的 async/await 语法

**解决方案**：使用 Promise 的 `.then()` 和 `.catch()` 链式调用

```typescript
// ❌ 不推荐（可能不工作）
async login() {
    const session = await this.client.authenticateDevice(id);
}

// ✅ 推荐
login() {
    this.client.authenticateDevice(id)
        .then((session) => {
            cc.log("登录成功");
        })
        .catch((error) => {
            cc.error("登录失败");
        });
}
```

### 7.3 问题：打包后无法连接服务器

**检查清单**：

1. **服务器地址**：生产环境需使用真实服务器 IP/域名
2. **CORS 配置**：服务器需正确配置跨域资源共享
3. **SSL 配置**：HTTPS 环境需设置 `useSSL = true`
4. **防火墙**：确保服务器端口已开放

### 7.4 问题：Session Token 存储失败

**原因**：某些平台（如 Webgl）的 localStorage 可能有限制

**解决方案**：

```typescript
// 使用 Cocos 提供的跨平台存储接口
const storage = cc.sys.localStorage;

// 或使用 UserDefault（但注意数据持久性）
const userDefault = cc.sys.getUserData();
```

### 7.5 问题：频繁认证请求

**原因**：未正确实现 Session 恢复和刷新逻辑

**解决方案**：

1. 启动时优先检查本地存储的 Token
2. 仅在 Token 过期时才重新认证
3. 实现自动刷新机制

---

## 附录：下一步

完成基础集成后，你可以继续学习以下内容：

- **[Cocos Creator 接入 nakama-js API 参考](./Cocos-Creator-接入nakama-js-API参考.md)** - 完整的 API 使用示例
  - 实时 Socket 连接
  - 聊天功能
  - 对战匹配
  - 排行榜
  - 云存档
  - 群组与好友

---

## 参考资料

- [Heroic Labs 官方文档](https://heroiclabs.com/docs/)
- [nakama-js GitHub 仓库](https://github.com/heroiclabs/nakama-js)
- [nakama-js npm 页面](https://www.npmjs.com/package/@heroiclabs/nakama-js)
- [Cocos Creator 官方文档](https://docs.cocos.com/creator/)
