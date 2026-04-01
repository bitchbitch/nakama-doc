# Cocos Creator 接入 nakama-js API 参考

> 本文档是 [Cocos Creator 接入 nakama-js 完整指南](./Cocos-Creator-接入nakama-js完整指南.md) 的续篇，提供完整的 API 使用示例代码。

---

## 目录

1. [实时 Socket 连接](#1-实时-socket-连接)
2. [聊天功能](#2-聊天功能)
3. [对战匹配](#3-对战匹配)
4. [排行榜](#4-排行榜)
5. [云存档（存储）](#5-云存档存储)
6. [群组与好友](#6-群组与好友)
7. [通知系统](#7-通知系统)
8. [完整示例](#8-完整示例)

---

## 1. 实时 Socket 连接

### 1.1 创建 Socket 连接

```typescript
import { Client, Session, Socket } from "@heroiclabs/nakama-js";

export class NakamaManager {
    public socket: Socket | null = null;
    
    /**
     * 创建并连接 Socket
     */
    public async connectSocket(): Promise<void> {
        const client = this.client;
        const session = this.session;
        
        if (!session) {
            throw new Error("需要先完成认证");
        }
        
        // 创建 Socket（不使用 SSL）
        this.socket = client.createSocket(false, false);
        
        // 设置是否显示在线状态
        const appearOnline = true;
        
        return new Promise((resolve, reject) => {
            this.socket!.connect(session, appearOnline)
                .then(() => {
                    cc.log("Socket 连接成功");
                    this.setupSocketListeners();
                    resolve();
                })
                .catch((error) => {
                    cc.error("Socket 连接失败:", error);
                    reject(error);
                });
        });
    }
    
    /**
     * 设置 Socket 事件监听
     */
    private setupSocketListeners(): void {
        if (!this.socket) return;
        
        // 连接断开
        this.socket.ondisconnect = (event: any) => {
            cc.warn("与服务器断开连接:", event);
            this.handleDisconnect();
        };
        
        // 连接错误
        this.socket.onerror = (error: any) => {
            cc.error("Socket 错误:", error);
        };
        
        // 收到通知
        this.socket.onnotification = (notification: any) => {
            cc.log("收到通知:", notification);
            this.handleNotification(notification);
        };
        
        // 收到聊天消息
        this.socket.onchannelmessage = (message: any) => {
            cc.log("收到聊天消息:", message);
            this.handleChatMessage(message);
        };
    }
    
    /**
     * 断开 Socket 连接
     */
    public disconnectSocket(): void {
        if (this.socket) {
            this.socket.disconnect();
            this.socket = null;
            cc.log("Socket 已断开");
        }
    }
    
    /**
     * 处理断开连接
     */
    private handleDisconnect(): void {
        // 尝试自动重连
        setTimeout(() => {
            this.connectSocket().catch(() => {
                cc.warn("重连失败，将在 5 秒后重试...");
                setTimeout(() => this.handleDisconnect(), 5000);
            });
        }, 1000);
    }
}
```

### 1.2 Socket 事件类型一览

| 事件名称 | 触发时机 | 数据类型 |
|---------|---------|---------|
| `ondisconnect` | 连接断开 | `Event` |
| `onerror` | 连接错误 | `Error` |
| `onnotification` | 收到通知 | `Notification` |
| `onchannelmessage` | 收到聊天消息 | `ChannelMessage` |
| `onchannelpresence` | 频道用户变化 | `ChannelPresenceEvent` |
| `onmatchdata` | 收到对战数据 | `MatchData` |
| `onmatchpresence` | 对战玩家变化 | `MatchPresenceEvent` |
| `onmatchmakermatched` | 匹配成功 | `MatchmakerMatched` |
| `onstatuspresence` | 状态变化 | `StatusPresenceEvent` |

---

## 2. 聊天功能

### 2.1 加入聊天频道

```typescript
export class ChatManager {
    private channel: any = null;
    
    /**
     * 加入公开聊天室
     */
    public async joinRoom(roomName: string): Promise<void> {
        const socket = NakamaManager.getInstance().socket;
        if (!socket) throw new Error("Socket 未连接");
        
        // 频道类型：1 = 公开房间，2 = 私聊，3 = 群组聊天
        const channelType = 1;
        const persistence = false;  // 消息不持久化
        const hidden = false;       // 不隐藏自己
        
        return new Promise((resolve, reject) => {
            socket.joinChat(roomName, channelType, persistence, hidden)
                .then((response: any) => {
                    this.channel = response;
                    cc.log("加入房间成功，频道ID:", response.id);
                    
                    // 设置消息监听
                    socket.onchannelmessage = (message: any) => {
                        this.onMessageReceived(message);
                    };
                    
                    resolve();
                })
                .catch(reject);
        });
    }
    
    /**
     * 发送聊天消息
     */
    public sendMessage(text: string): void {
        const socket = NakamaManager.getInstance().socket;
        if (!socket || !this.channel) {
            cc.warn("未连接到频道");
            return;
        }
        
        socket.writeChatMessage(this.channel.id, JSON.stringify({ text }))
            .then((ack: any) => {
                cc.log("消息发送成功:", ack.message_id);
            })
            .catch((err: any) => {
                cc.error("发送消息失败:", err);
            });
    }
    
    /**
     * 处理收到的消息
     */
    private onMessageReceived(message: any): void {
        const content = JSON.parse(message.content);
        cc.log(`[${message.sender_id}] ${content.text}`);
        
        // 触发 UI 更新
        this.updateChatUI(message.sender_id, content.text);
    }
    
    /**
     * 更新聊天 UI
     */
    private updateChatUI(senderId: string, text: string): void {
        // 根据实际情况更新 UI
    }
}
```

### 2.2 私聊

```typescript
/**
 * 发送私聊消息
 */
public async sendDirectMessage(targetUserId: string, text: string): Promise<void> {
    const socket = NakamaManager.getInstance().socket;
    if (!socket) throw new Error("Socket 未连接");
    
    // 频道类型 2 = 私聊
    const channel = await socket.joinChat(targetUserId, 2, true, false);
    
    await socket.writeChatMessage(channel.id, JSON.stringify({ text }));
}

/**
 * 列出消息历史
 */
public async getMessageHistory(channelId: string, limit: number = 20): Promise<void> {
    const nakama = NakamaManager.getInstance();
    const session = nakama.session!;
    
    const messages = await nakama.client.listChannelMessages(session, channelId, limit, true);
    
    messages.messages.forEach((msg: any) => {
        const content = JSON.parse(msg.content);
        cc.log(`[历史] ${msg.sender_id}: ${content.text}`);
    });
}
```

### 2.3 离开频道

```typescript
/**
 * 离开当前频道
 */
public leaveChannel(): void {
    const socket = NakamaManager.getInstance().socket;
    if (!socket || !this.channel) return;
    
    socket.leaveChat(this.channel.id)
        .then(() => {
            cc.log("已离开频道");
            this.channel = null;
        })
        .catch((err) => cc.error("离开频道失败:", err));
}
```

---

## 3. 对战匹配

### 3.1 创建对战房间

```typescript
export class MatchManager {
    private match: any = null;
    
    /**
     * 创建对战房间
     */
    public async createMatch(): Promise<string> {
        const socket = NakamaManager.getInstance().socket;
        if (!socket) throw new Error("Socket 未连接");
        
        return new Promise((resolve, reject) => {
            socket.createMatch()
                .then((match: any) => {
                    this.match = match;
                    cc.log("创建对战房间成功，房间ID:", match.id);
                    resolve(match.id);
                })
                .catch(reject);
        });
    }
    
    /**
     * 加入对战房间
     */
    public async joinMatch(matchId: string): Promise<void> {
        const socket = NakamaManager.getInstance().socket;
        if (!socket) throw new Error("Socket 未连接");
        
        return new Promise((resolve, reject) => {
            socket.joinMatch(matchId)
                .then((match: any) => {
                    this.match = match;
                    cc.log("加入对战房间成功，当前玩家数:", match.presences.length);
                    
                    // 设置对战事件监听
                    socket.onmatchdata = (data: any) => this.onMatchData(data);
                    socket.onmatchpresence = (event: any) => this.onMatchPresence(event);
                    
                    resolve();
                })
                .catch(reject);
        });
    }
    
    /**
     * 离开对战房间
     */
    public leaveMatch(): void {
        const socket = NakamaManager.getInstance().socket;
        if (!socket || !this.match) return;
        
        socket.leaveMatch(this.match.id)
            .then(() => {
                cc.log("已离开对战房间");
                this.match = null;
            })
            .catch((err) => cc.error("离开对战房间失败:", err));
    }
}
```

### 3.2 发送对战数据

```typescript
// 操作码定义
const OpCodes = {
    MOVE: 1,           // 移动
    ATTACK: 2,         // 攻击
    USE_SKILL: 3,      // 使用技能
    SYNC_STATE: 4,     // 状态同步
    GAME_OVER: 5       // 游戏结束
};

/**
 * 发送移动数据
 */
public sendMove(x: number, y: number): void {
    const socket = NakamaManager.getInstance().socket;
    if (!socket || !this.match) return;
    
    const data = { x, y, timestamp: Date.now() };
    
    socket.sendMatchState(this.match.id, OpCodes.MOVE, JSON.stringify(data))
        .catch((err) => cc.error("发送移动数据失败:", err));
}

/**
 * 发送攻击数据
 */
public sendAttack(targetId: string, damage: number): void {
    const socket = NakamaManager.getInstance().socket;
    if (!socket || !this.match) return;
    
    const data = { attackerId: "self", targetId, damage, timestamp: Date.now() };
    
    socket.sendMatchState(this.match.id, OpCodes.ATTACK, JSON.stringify(data))
        .catch((err) => cc.error("发送攻击数据失败:", err));
}

/**
 * 处理收到的对战数据
 */
private onMatchData(data: any): void {
    const state = JSON.parse(data.state);
    
    switch (data.op_code) {
        case OpCodes.MOVE:
            this.handleMove(data.presence, state);
            break;
        case OpCodes.ATTACK:
            this.handleAttack(data.presence, state);
            break;
        case OpCodes.SYNC_STATE:
            this.handleSyncState(state);
            break;
    }
}

/**
 * 处理玩家加入/离开
 */
private onMatchPresence(event: any): void {
    // 新加入的玩家
    event.joins.forEach((presence: any) => {
        cc.log("玩家加入:", presence.user_id);
        this.spawnPlayer(presence.user_id);
    });
    
    // 离开的玩家
    event.leaves.forEach((presence: any) => {
        cc.log("玩家离开:", presence.user_id);
        this.removePlayer(presence.user_id);
    });
}
```

### 3.3 自动匹配玩家（Matchmaker）

```typescript
export class MatchmakerManager {
    private ticket: any = null;
    
    /**
     * 加入匹配队列
     */
    public async joinMatchmaker(
        minPlayers: number = 2,
        maxPlayers: number = 4,
        query: string = ""
    ): Promise<void> {
        const socket = NakamaManager.getInstance().socket;
        if (!socket) throw new Error("Socket 未连接");
        
        const stringProperties = {
            gameMode: "deathmatch"
        };
        const numericProperties = {
            rating: 1000,
            level: 5
        };
        
        return new Promise((resolve, reject) => {
            socket.addMatchmaker(query, minPlayers, maxPlayers, stringProperties, numericProperties)
                .then((ticket: any) => {
                    this.ticket = ticket;
                    cc.log("已加入匹配队列，票据ID:", ticket.id);
                    
                    socket.onmatchmakermatched = (matched: any) => {
                        this.onMatchFound(matched);
                    };
                    
                    resolve();
                })
                .catch(reject);
        });
    }
    
    /**
     * 匹配成功回调
     */
    private onMatchFound(matched: any): void {
        cc.log("匹配成功！即将进入游戏...");
        
        const socket = NakamaManager.getInstance().socket;
        const matchId = matched.match_id;
        
        socket.joinMatch(matchId)
            .then((match: any) => {
                cc.log("已进入游戏房间");
                this.startGame(match);
            })
            .catch((err) => cc.error("加入匹配房间失败:", err));
    }
    
    /**
     * 离开匹配队列
     */
    public leaveMatchmaker(): void {
        const socket = NakamaManager.getInstance().socket;
        if (!socket || !this.ticket) return;
        
        socket.removeMatchmaker(this.ticket.id)
            .then(() => {
                cc.log("已离开匹配队列");
                this.ticket = null;
            })
            .catch((err) => cc.error("离开匹配队列失败:", err));
    }
}
```

---

## 4. 排行榜

### 4.1 提交分数

```typescript
export class LeaderboardManager {
    
    /**
     * 提交分数
     */
    public async submitScore(
        leaderboardId: string,
        score: number,
        subscore?: number,
        metadata?: object
    ): Promise<void> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        await nakama.client.writeLeaderboardRecord(
            session,
            leaderboardId,
            score,
            subscore,
            metadata ? JSON.stringify(metadata) : undefined
        );
        
        cc.log("分数提交成功:", score);
    }
    
    /**
     * 获取排行榜
     */
    public async getLeaderboard(
        leaderboardId: string,
        limit: number = 20
    ): Promise<any[]> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        const records = await nakama.client.listLeaderboardRecords(
            session,
            leaderboardId,
            null, null, limit
        );
        
        return records.records;
    }
    
    /**
     * 获取当前用户周围的排名
     */
    public async getLeaderboardAroundMe(
        leaderboardId: string,
        rangeSize: number = 5
    ): Promise<any> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        return await nakama.client.listLeaderboardRecordsAroundOwner(
            session,
            leaderboardId,
            session.user_id,
            null,
            rangeSize
        );
    }
}
```

### 4.2 显示排行榜 UI

```typescript
@ccclass("LeaderboardUI")
export class LeaderboardUI extends cc.Component {
    
    @property(cc.Label)
    private rankLabels: cc.Label[] = [];
    
    @property(cc.Label)
    private nameLabels: cc.Label[] = [];
    
    @property(cc.Label)
    private scoreLabels: cc.Label[] = [];
    
    private leaderboardManager: LeaderboardManager = null!;
    
    start() {
        this.leaderboardManager = new LeaderboardManager();
        this.refreshLeaderboard();
    }
    
    async refreshLeaderboard() {
        try {
            const records = await this.leaderboardManager.getLeaderboard("global_ranking", 10);
            
            records.forEach((record, index) => {
                if (index < this.rankLabels.length) {
                    this.rankLabels[index].string = `#${index + 1}`;
                    this.nameLabels[index].string = record.username || "Unknown";
                    this.scoreLabels[index].string = record.score.toString();
                }
            });
        } catch (error) {
            cc.error("获取排行榜失败:", error);
        }
    }
}
```

---

## 5. 云存档（存储）

### 5.1 写入存储对象

```typescript
export class StorageManager {
    
    /**
     * 保存游戏进度
     */
    public async saveGameProgress(data: {
        level: number;
        coins: number;
        inventory: string[];
        settings: object;
    }): Promise<void> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        const writeObjects = [{
            collection: "game_save",
            key: "progress",
            value: JSON.stringify(data),
            permissionRead: 1,
            permissionWrite: 1
        }];
        
        await nakama.client.writeStorageObjects(session, writeObjects);
        cc.log("游戏进度已保存");
    }
    
    /**
     * 加载游戏进度
     */
    public async loadGameProgress(): Promise<any | null> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        const objectIds = [{
            collection: "game_save",
            key: "progress",
            userId: session.user_id
        }];
        
        const results = await nakama.client.readStorageObjects(session, objectIds);
        
        if (results.objects.length > 0 && results.objects[0].value) {
            return JSON.parse(results.objects[0].value);
        }
        
        return null;
    }
}
```

### 5.2 存储权限说明

| 值 | 权限级别 | 说明 |
|---|---------|------|
| 0 | 私有读/写 | 仅存储者本人可读写 |
| 1 | 公开写 | 仅本人可写，所有者可读 |
| 2 | 公开读/写 | 所有者和服务器可读写 |

---

## 6. 群组与好友

### 6.1 群组管理

```typescript
export class GroupManager {
    
    /**
     * 创建群组
     */
    public async createGroup(
        name: string,
        description: string = "",
        open: boolean = true,
        maxSize: number = 50
    ): Promise<string> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        const group = await nakama.client.createGroup(session, {
            name: name,
            description: description,
            open: open,
            maxSize: maxSize
        });
        
        cc.log("群组创建成功，ID:", group.id);
        return group.id;
    }
    
    /**
     * 加入群组
     */
    public async joinGroup(groupId: string): Promise<void> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        await nakama.client.joinGroup(session, groupId);
        cc.log("已加入群组");
    }
    
    /**
     * 离开群组
     */
    public async leaveGroup(groupId: string): Promise<void> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        await nakama.client.leaveGroup(session, groupId);
        cc.log("已离开群组");
    }
    
    /**
     * 获取群组成员列表
     */
    public async getGroupMembers(groupId: string): Promise<any[]> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        const members = await nakama.client.listGroupUsers(session, groupId);
        return members.users;
    }
}
```

### 6.2 好友管理

```typescript
export class FriendManager {
    
    /**
     * 添加好友（通过用户名）
     */
    public async addFriendsUsernames(usernames: string[]): Promise<void> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        await nakama.client.addFriends(session, usernames, null);
        cc.log("好友请求已发送");
    }
    
    /**
     * 获取好友列表
     * @param state 0=好友, 1=发出的请求, 2=收到的请求
     */
    public async getFriends(state: number = 0): Promise<any[]> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        const friends = await nakama.client.listFriends(session, state);
        return friends.friends;
    }
    
    /**
     * 删除好友
     */
    public async removeFriends(userIds: string[]): Promise<void> {
        const nakama = NakamaManager.getInstance();
        const session = nakama.session!;
        
        await nakama.client.deleteFriends(session, userIds);
        cc.log("已删除好友");
    }
}
```

---

## 7. 通知系统

### 7.1 接收通知

```typescript
export class NotificationManager {
    
    /**
     * 设置通知监听
     */
    public setupNotificationListener(): void {
        const socket = NakamaManager.getInstance().socket;
        if (!socket) return;
        
        socket.onnotification = (notification: any) => {
            this.handleNotification(notification);
        };
    }
    
    /**
     * 处理收到的通知
     */
    private handleNotification(notification: any): void {
        cc.log("收到通知:", notification);
        
        const subject = notification.subject;
        const content = notification.content ? JSON.parse(notification.content) : {};
        const code = notification.code;
        
        switch (code) {
            case 1:
                this.showFriendRequestNotification(content);
                break;
            case 2:
                this.showGroupInviteNotification(content);
                break;
            default:
                this.showGenericNotification(subject, content);
        }
    }
    
    private showFriendRequestNotification(content: any): void {
        cc.dialog.confirm(
            `${content.username} 请求添加你为好友`,
            () => new FriendManager().addFriendsByIds([content.userId]),
            () => new FriendManager().blockUser(content.userId)
        );
    }
    
    private showGenericNotification(subject: string, content: any): void {
        cc.log("系统通知:", subject);
    }
}
```

### 7.2 获取通知历史

```typescript
/**
 * 获取通知列表
 */
public async getNotifications(limit: number = 100): Promise<any[]> {
    const nakama = NakamaManager.getInstance();
    const session = nakama.session!;
    
    const result = await nakama.client.listNotifications(session, limit);
    return result.notifications;
}
```

---

## 8. 完整示例

### 8.1 完整的游戏管理器

```typescript
// scripts/GameManager.ts

import { Client, Session, Socket } from "@heroiclabs/nakama-js";

const { ccclass, property } = cc;

@ccclass("GameManager")
export class GameManager extends cc.Component {
    
    private static _instance: GameManager = null!;
    public static get instance(): GameManager { return this._instance; }
    
    @property
    private serverKey: string = "defaultkey";
    
    @property
    private serverHost: string = "127.0.0.1";
    
    @property
    private serverPort: number = 7350;
    
    public client!: Client;
    public session: Session | null = null;
    public socket: Socket | null = null;
    
    public chatManager!: ChatManager;
    public matchManager!: MatchManager;
    public leaderboardManager!: LeaderboardManager;
    public storageManager!: StorageManager;
    public groupManager!: GroupManager;
    public friendManager!: FriendManager;
    
    onLoad() {
        if (GameManager._instance) {
            this.destroy();
            return;
        }
        GameManager._instance = this;
        
        this.client = new Client(this.serverKey, this.serverHost, this.serverPort);
        this.client.timeout = 7000;
        
        this.chatManager = new ChatManager();
        this.matchManager = new MatchManager();
        this.leaderboardManager = new LeaderboardManager();
        this.storageManager = new StorageManager();
        this.groupManager = new GroupManager();
        this.friendManager = new FriendManager();
        
        cc.game.addPersistRootNode(this.node);
    }
    
    onDestroy() {
        this.disconnect();
        GameManager._instance = null;
    }
    
    public async login(): Promise<Session> {
        const deviceId = this.getDeviceId();
        
        return new Promise((resolve, reject) => {
            this.client.authenticateDevice(deviceId, true, "Player")
                .then((session) => {
                    this.session = session;
                    this.saveSession(session);
                    resolve(session);
                })
                .catch(reject);
        });
    }
    
    public tryRestoreSession(): Session | null {
        const token = cc.sys.localStorage.getItem("nakama_token");
        if (!token) return null;
        
        const session = this.client.restoreSession(token);
        const now = Date.now() / 1000;
        
        if (!session.isexpired(now)) {
            this.session = session;
            return session;
        }
        
        return null;
    }
    
    public async connectSocket(): Promise<void> {
        if (!this.session) {
            throw new Error("需要先登录");
        }
        
        this.socket = this.client.createSocket();
        this.socket.ondisconnect = () => this.onDisconnect();
        this.socket.onnotification = (n) => this.onNotification(n);
        
        await this.socket.connect(this.session, true);
    }
    
    public disconnect(): void {
        if (this.socket) {
            this.socket.disconnect();
            this.socket = null;
        }
    }
    
    private onDisconnect(): void {
        cc.warn("连接断开");
    }
    
    private onNotification(n: any): void {
        cc.log("通知:", n);
    }
    
    private getDeviceId(): string {
        let id = cc.sys.localStorage.getItem("device_id");
        if (!id) {
            id = "device_" + Date.now() + "_" + Math.random().toString(36).substr(2);
            cc.sys.localStorage.setItem("device_id", id);
        }
        return id;
    }
    
    private saveSession(session: Session): void {
        cc.sys.localStorage.setItem("nakama_token", session.token);
    }
    
    public logout(): void {
        cc.sys.localStorage.removeItem("nakama_token");
        this.session = null;
        this.disconnect();
        cc.director.loadScene("Login");
    }
}
```

---

## 附录：API 速查表

### 客户端方法

| 方法 | 说明 |
|-----|------|
| `authenticateDevice(id, create?, username?)` | 设备认证 |
| `authenticateEmail(email, pass, create?, username?)` | 邮箱认证 |
| `authenticateFacebook(token, create?, username?, import?)` | Facebook 认证 |
| `createGroup(session, options)` | 创建群组 |
| `joinGroup(session, groupId)` | 加入群组 |
| `addFriends(session, usernames?, ids?)` | 添加好友 |
| `writeStorageObjects(session, objects)` | 写入存储 |
| `readStorageObjects(session, ids)` | 读取存储 |
| `writeLeaderboardRecord(session, id, score, subscore?, metadata?)` | 提交分数 |
| `listLeaderboardRecords(session, id, ...)` | 获取排行榜 |

### Socket 方法

| 方法 | 说明 |
|-----|------|
| `connect(session, online?)` | 连接 Socket |
| `disconnect()` | 断开连接 |
| `createMatch()` | 创建对战 |
| `joinMatch(id)` | 加入对战 |
| `leaveMatch(id)` | 离开对战 |
| `sendMatchState(id, opCode, data)` | 发送对战数据 |
| `addMatchmaker(query, min, max, strProps?, numProps?)` | 加入匹配 |
| `removeMatchmaker(ticketId)` | 离开匹配 |
| `joinChat(target, type, persist?, hidden?)` | 加入聊天 |
| `writeChatMessage(channelId, content)` | 发送消息 |

---

## 参考资料

- [Heroic Labs 官方 JavaScript 客户端文档](https://heroiclabs.com/docs/nakama/client-libraries/javascript/)
- [Cocos2d-x JavaScript 客户端指南](https://heroiclabs.com/docs/nakama/client-libraries/cocos2d-js/)
- [nakama-js GitHub](https://github.com/heroiclabs/nakama-js)
