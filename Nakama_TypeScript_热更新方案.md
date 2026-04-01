# Nakama TypeScript 热更新方案

> 基于 Nakama v3 源码分析，探讨 JS 运行时热更新策略
> liuliwei: 文档结论,得依赖k8s的滚动更新，热更不可能像lua,python那样舒服了。所以数据修改api最好是都做成无状态服务，这部分需要实际验证

---

## 一、现状分析

### 1.1 原生热更新不支持

根据 `runtime_javascript.go` 源码分析，Nakama 的 JS 运行时**不支持热更新**：

```
启动流程：
1. 服务器启动 → 读取 index.js 文件
2. 编译 JS 代码到 Goja VM
3. 执行 InitModule 注册所有回调
4. 将回调函数引用存储到 callbacks map
5. 对象池预热（JsMinCount = 16 个 VM 实例）

运行时：
- 请求从池中获取 VM → 执行回调 → 归还池
- 回调引用一旦建立，不会重新加载
```

### 1.2 根本原因

1. **代码编译后缓存**：Goja VM 编译后的字节码缓存在内存
2. **对象池复用**：VM 实例被复用，不重新创建
3. **回调引用绑定**：函数名到 VM 对象的映射在启动时固定

---

## 二、方案一：快速重启（开发环境推荐）

### 2.1 方案概述

修改代码后，自动重新部署并重启 Nakama 容器。

### 2.2 实现脚本

```bash
# deploy.sh - 一键部署脚本
#!/bin/bash

set -e

echo "Building TypeScript..."
npm run build

echo "Copying to modules..."
cp build/index.js ../nakama/data/modules/index.js

echo "Restarting Nakama..."
docker-compose restart nakama

echo "Waiting for Nakama to be ready..."
sleep 5

echo "Done! Checking logs..."
docker-compose logs nakama --tail=20
```

### 2.3 watch 模式

```javascript
// build.mjs - 带 watch 的构建脚本
import * as esbuild from 'esbuild';
import { execSync } from 'child_process';

let shouldBuild = true;

const ctx = await esbuild.context({
    entryPoints: ['src/index.ts'],
    bundle: true,
    platform: 'browser',
    target: 'es5',
    outfile: 'build/index.js',
    sourcemap: true,
});

await ctx.watch();

console.log('Watching for changes... Press Ctrl+C to stop.');

// 监听文件变化
const watcher = setInterval(() => {
    if (shouldBuild) {
        shouldBuild = false;
        console.log('File changed, rebuilding...');
        execSync('cp build/index.js ../nakama/data/modules/index.js');
        execSync('docker-compose restart nakama');
        console.log('Nakama restarted!');
        setTimeout(() => { shouldBuild = true; }, 10000);
    }
}, 1000);

process.on('SIGINT', () => {
    clearInterval(watcher);
    process.exit();
});
```

---

## 三、方案二：蓝绿部署（生产环境推荐）

### 3.1 方案概述

维护两个 `index.js` 文件，通过配置切换实现热更新。

### 3.2 目录结构

```
data/modules/
├── index_v1.js      # 生产版本
├── index_v2.js      # 预发布版本
└── current_link -> index_v1.js  # 符号链接
```

### 3.3 切换脚本

```bash
#!/bin/bash
# switch_version.sh

VERSION=$1
if [ -z "$VERSION" ]; then
    echo "Usage: ./switch_version.sh <version>"
    echo "Example: ./switch_version.sh v2"
    exit 1
fi

TARGET="index_${VERSION}.js"
if [ ! -f "$TARGET" ]; then
    echo "Error: $TARGET not found"
    exit 1
fi

# 创建临时链接
rm -f current_link
ln -s "$TARGET" current_link

# 使用 atomic rename（原子操作）
mv -T current_link index.js

echo "Switched to $VERSION"
```

### 3.4 工作流程

```
1. 部署新版本 index_v2.js
2. 验证无误后运行切换脚本
3. 新请求自动加载新版本
4. 旧版本可保留或删除
```

---

## 四、方案三：软切换模式（推荐用于频繁更新）

### 4.1 方案概述

通过 RPC 控制切换逻辑，先验证再全面切换。

### 4.1 实现代码

```typescript
// src/rpc/admin.ts

// 管理员密钥（生产环境应从环境变量读取）
const ADMIN_KEY = 'your-admin-secret-key';

// 版本信息存储
interface VersionInfo {
    currentVersion: string;
    targetVersion: string;
    switchTime: number | null;
}

let versionInfo: VersionInfo = {
    currentVersion: '1.0.0',
    targetVersion: null,
    switchTime: null,
};

// 获取当前版本
export const getVersionRpc: nkruntime.RpcFunction = function(ctx, logger, nk, payload) {
    return JSON.stringify({
        version: versionInfo.currentVersion,
        target: versionInfo.targetVersion,
    });
};

// 安排版本切换
export const scheduleVersionSwitchRpc: nkruntime.RpcFunction = function(ctx, logger, nk, payload) {
    const input = JSON.parse(payload);

    // 验证管理员权限
    if (input.adminKey !== ADMIN_KEY) {
        throw { message: 'Unauthorized', code: nkruntime.Codes.PERMISSION_DENIED };
    }

    const newVersion = input.version;
    const switchTime = input.switchTime || Date.now();

    versionInfo.targetVersion = newVersion;
    versionInfo.switchTime = switchTime;

    logger.info('Version switch scheduled: %s -> %s at %d',
        versionInfo.currentVersion, newVersion, switchTime);

    return JSON.stringify({
        success: true,
        message: `Version ${newVersion} scheduled for ${new Date(switchTime).toISOString()}`
    });
};

// 执行版本切换（可由定时任务触发）
export const executeVersionSwitchRpc: nkruntime.RpcFunction = function(ctx, logger, nk, payload) {
    if (!versionInfo.targetVersion || !versionInfo.switchTime) {
        throw { message: 'No version switch scheduled', code: nkruntime.Codes.FAILED_PRECONDITION };
    }

    if (Date.now() < versionInfo.switchTime) {
        throw { message: 'Switch time not reached yet', code: nkruntime.Codes.FAILED_PRECONDITION };
    }

    // 注意：这只更新元数据，实际 JS 代码切换需要重启
    versionInfo.currentVersion = versionInfo.targetVersion;
    versionInfo.targetVersion = null;
    versionInfo.switchTime = null;

    logger.info('Version switched to: %s', versionInfo.currentVersion);

    return JSON.stringify({
        success: true,
        message: `Switched to version ${versionInfo.currentVersion}`,
        note: 'Restart Nakama to load new code'
    });
};

// 在 InitModule 中注册
const InitModule: nkruntime.InitModule = function(ctx, logger, nk, initializer) {
    initializer.registerRpc('get_version', getVersionRpc);
    initializer.registerRpc('schedule_version_switch', scheduleVersionSwitchRpc);
    initializer.registerRpc('execute_version_switch', executeVersionSwitchRpc);
};
```

### 4.2 管理脚本

```python
# deploy_version.py
#!/usr/bin/env python3
import requests
import time
import sys

NAKAMA_URL = 'http://localhost:7350'
ADMIN_KEY = 'your-admin-secret-key'

def call_rpc(rpc_name, payload):
    response = requests.post(
        f'{NAKAMA_URL}/v2/rpc/{rpc_name}',
        json={'payload': payload},
        headers={'Authorization': f'Bearer {ADMIN_KEY}'}
    )
    return response.json()

def deploy_version(version, new_js_content):
    # 1. 写入新版本文件（假设有文件挂载）
    with open(f'/nakama/data/modules/index_{version}.js', 'w') as f:
        f.write(new_js_content)

    # 2. 安排版本切换
    result = call_rpc('schedule_version_switch', {
        'adminKey': ADMIN_KEY,
        'version': version,
        'switchTime': time.time() * 1000  # 立即切换
    })
    print(f'Scheduled: {result}')

    # 3. 重启 Nakama
    import subprocess
    subprocess.run(['docker-compose', 'restart', 'nakama'])

    # 4. 确认切换
    time.sleep(5)
    result = call_rpc('execute_version_switch', {})
    print(f'Executed: {result}')

if __name__ == '__main__':
    version = sys.argv[1] if len(sys.argv) > 1 else '1.0.0'
    deploy_version(version, open('build/index.js').read())
```

---

## 五、方案四：数据与逻辑分离（最佳实践）

### 5.1 方案概述

将业务数据配置化，逻辑热加载到数据库，减少代码变更频率。

### 5.2 配置中心实现

```typescript
// src/config/loader.ts

interface GameConfig {
    version: string;
    items: Record<string, ItemConfig>;
    quests: Record<string, QuestConfig>;
    rewards: Record<string, RewardConfig>;
}

let cachedConfig: GameConfig | null = null;
let lastLoadTime = 0;
const CONFIG_TTL = 60000; // 1分钟缓存

export function getConfig(nk: nkruntime.Nakama): GameConfig {
    const now = Date.now();

    // 缓存未过期，直接返回
    if (cachedConfig && (now - lastLoadTime) < CONFIG_TTL) {
        return cachedConfig;
    }

    // 从存储加载最新配置
    const configs = nk.storageRead([{
        collection: 'system',
        key: 'game_config',
        userId: 'server',  // 系统用户
    }]);

    if (configs.length === 0) {
        throw new Error('Game config not found');
    }

    cachedConfig = configs[0].value as GameConfig;
    lastLoadTime = now;

    return cachedConfig;
}

// 使用配置示例
export function getQuestReward(nk: nkruntime.Nakama, questId: string): object {
    const config = getConfig(nk);
    const quest = config.quests[questId];

    if (!quest) {
        throw new Error(`Quest ${questId} not found`);
    }

    return quest.rewards;
}
```

### 5.3 配置更新（无需重启）

```typescript
// 通过管理后台或脚本更新配置
nk.storageWrite([{
    collection: 'system',
    key: 'game_config',
    userId: 'server',
    value: {
        version: '1.1.0',  // 修改版本号
        items: { /* 新配置 */ },
        quests: { /* 新配置 */ },
    },
    permissionRead: 2,  // 公开读
    permissionWrite: 0, // 仅所有者可写
}]);
```

---

## 六、方案对比

| 方案 | 停机时间 | 复杂度 | 适用场景 |
|------|----------|--------|----------|
| 快速重启 | 5-10秒 | 低 | 开发/测试环境 |
| 蓝绿部署 | < 1秒 | 中 | 生产环境常规发布 |
| 软切换 | < 1秒 | 中 | 频繁更新/灰度发布 |
| 配置分离 | 0秒 | 高 | 数据驱动的业务 |

---

## 七、生产环境建议

### 7.1 推荐架构

```
┌─────────────────────────────────────────────────────────┐
│                    CI/CD Pipeline                       │
├─────────────────────────────────────────────────────────┤
│  1. 提交代码 → 2. 自动构建 → 3. 单元测试                   │
│  4. 构建镜像 → 5. 部署到 staging → 6. 集成测试            │
│  7. 批准发布 → 8. 蓝绿切换 → 9. 监控验证                  │
└─────────────────────────────────────────────────────────┘
```

### 7.2 切换检查清单

- [ ] 新版本 `index.js` 已构建并验证
- [ ] 数据库迁移已完成（如有）
- [ ] 回滚方案已准备
- [ ] 监控告警已就绪
- [ ] 通知相关人员

### 7.3 回滚方案

```bash
#!/bin/bash
# rollback.sh

# 快速回滚到上一版本
if [ -f index_backup.js ]; then
    mv index.js index_failed.js
    mv index_backup.js index.js
    docker-compose restart nakama
    echo "Rolled back to previous version"
else
    echo "No backup found, cannot rollback"
    exit 1
fi
```

---

## 八、总结

虽然 Nakama 原生不支持 JS 热更新，但通过以下方式可以有效降低停机影响：

1. **开发环境**：使用 watch + 自动重启脚本
2. **生产环境**：采用蓝绿部署或软切换模式
3. **最佳实践**：将频繁变更的业务数据配置化

结合 CI/CD 流程，可以实现接近热更新的部署体验。
