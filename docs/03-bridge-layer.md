# Bridge 层会话管理深度解析

> 版本: 2026-04-01 | 文件: `src/bridge/bridgeMain.ts`, `src/bridge/replBridge.ts`

## 📋 目录

- [概述](#概述)
- [核心架构](#核心架构)
- [会话类型](#会话类型)
- [消息路由](#消息路由)
- [状态管理](#状态管理)
- [实现细节](#实现细节)

---

## 概述

Bridge 层是 Claude Code 的通信枢纽,实现了本地 REPL 与远程会话的统一抽象。该层负责会话生命周期管理、消息路由、状态同步等核心功能。

### 核心特性

- 🔄 **统一接口** - 本地和远程会话相同的 API
- 📡 **消息路由** - 智能消息分发和处理
- 🔐 **安全通信** - JWT 认证和加密传输
- 📊 **状态同步** - 实时状态同步机制
- ⚡ **性能优化** - 连接池和消息批处理
- 🛡️ **容错恢复** - 自动重连和错误恢复

---

## 核心架构

### 1. 架构层次

```
┌─────────────────────────────────────────────────────┐
│              应用层 (REPL/CLI)                       │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│             Bridge API 层                            │
│  (bridgeApi.ts - 统一的会话接口)                     │
└──────────────────┬──────────────────────────────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
┌───────▼────────┐    ┌──────▼──────────┐
│  REPL Bridge   │    │  Remote Bridge  │
│  (本地会话)     │    │  (远程会话)      │
└───────┬────────┘    └──────┬──────────┘
        │                     │
┌───────▼────────┐    ┌──────▼──────────┐
│  Query Engine  │    │  HTTP/WebSocket │
│  (本地执行)     │    │  (远程通信)      │
└────────────────┘    └─────────────────┘
```

### 2. 核心组件

| 组件 | 文件 | 功能 |
|------|------|------|
| **Bridge Main** | `bridgeMain.ts` (115KB) | 主桥接逻辑 |
| **REPL Bridge** | `replBridge.ts` (100KB) | 本地会话实现 |
| **Remote Bridge** | `remoteBridgeCore.ts` | 远程会话核心 |
| **Bridge API** | `bridgeApi.ts` | 统一 API 接口 |
| **Session Runner** | `sessionRunner.ts` | 会话执行器 |
| **Bridge Transport** | `replBridgeTransport.ts` | 传输层抽象 |

---

## 会话类型

### 1. REPL 会话 (本地)

**特点**:
- 在本地进程执行
- 直接访问文件系统
- 低延迟响应
- 完整工具访问

**实现** (src/bridge/replBridge.ts):
```typescript
export async function createReplBridge(
  options: ReplBridgeOptions
): Promise<ReplBridge> {
  const queryEngine = createQueryEngine(options)
  
  return {
    type: 'repl',
    
    // 发送消息
    async sendMessage(message) {
      return await queryEngine.query(message)
    },
    
    // 获取状态
    getState() {
      return queryEngine.state
    },
    
    // 关闭会话
    async close() {
      await queryEngine.cleanup()
    }
  }
}
```

**使用场景**:
- 交互式开发
- 本地调试
- 快速迭代

### 2. 远程会话 (Remote)

**特点**:
- 在远程服务器执行
- 通过 HTTP/WebSocket 通信
- 适合长时间任务
- 资源隔离

**实现** (src/bridge/remoteBridgeCore.ts):
```typescript
export async function createRemoteBridge(
  sessionUrl: string,
  token: string
): Promise<RemoteBridge> {
  const transport = createHttpTransport(sessionUrl, token)
  
  return {
    type: 'remote',
    
    // 发送消息
    async sendMessage(message) {
      return await transport.post('/messages', message)
    },
    
    // 轮询状态
    async pollState() {
      return await transport.get('/state')
    },
    
    // 关闭会话
    async close() {
      await transport.delete('/session')
    }
  }
}
```

**使用场景**:
- CCR 环境执行
- 资源密集型任务
- 多用户协作

### 3. Teleport 会话 (远程传送)

**特点**:
- 本地启动,远程执行
- 自动环境迁移
- Git 仓库同步
- 无缝切换

**流程**:
```
1. 检测资源需求
   ↓
2. 打包本地环境
   ↓
3. 上传到远程
   ↓
4. 启动远程会话
   ↓
5. 切换到远程 Bridge
   ↓
6. 执行任务
   ↓
7. 下载结果
```

**实现** (src/utils/teleport.tsx):
```typescript
export async function teleportToRemote(
  options: TeleportOptions
): Promise<RemoteBridge> {
  // 1. 打包 Git 仓库
  const bundle = await createGitBundle()
  
  // 2. 上传到远程
  const uploadUrl = await uploadBundle(bundle)
  
  // 3. 创建远程会话
  const session = await createRemoteSession({
    bundleUrl: uploadUrl,
    ...options
  })
  
  // 4. 返回远程 Bridge
  return createRemoteBridge(session.url, session.token)
}
```

---

## 消息路由

### 1. 消息类型

```typescript
// src/types/message.ts
type Message = 
  | UserMessage           // 用户输入
  | AssistantMessage      // AI 响应
  | SystemMessage         // 系统消息
  | ToolUseMessage        // 工具调用
  | ToolResultMessage     // 工具结果
  | ProgressMessage       // 进度更新
```

### 2. 消息流

**本地会话消息流**:
```
用户输入
   ↓
REPL Bridge
   ↓
Query Engine
   ↓
工具执行
   ↓
AI 模型
   ↓
响应返回
   ↓
UI 渲染
```

**远程会话消息流**:
```
用户输入
   ↓
Remote Bridge
   ↓
HTTP/WebSocket
   ↓
远程服务器
   ↓
工具执行
   ↓
AI 模型
   ↓
HTTP/WebSocket
   ↓
Remote Bridge
   ↓
UI 渲染
```

### 3. 消息批处理

**批处理优化**:
```typescript
class MessageBatcher {
  private queue: Message[] = []
  private timer: NodeJS.Timeout | null = null
  
  enqueue(message: Message) {
    this.queue.push(message)
    
    if (!this.timer) {
      this.timer = setTimeout(() => {
        this.flush()
      }, 100) // 100ms 批处理窗口
    }
  }
  
  flush() {
    const batch = this.queue.splice(0)
    this.timer = null
    
    if (batch.length > 0) {
      this.sendBatch(batch)
    }
  }
}
```

---

## 状态管理

### 1. 会话状态

```typescript
// Bridge 状态接口
interface BridgeState {
  // 会话信息
  sessionId: string
  sessionType: 'repl' | 'remote'
  
  // 连接状态
  connectionStatus: 'connected' | 'disconnected' | 'reconnecting'
  
  // 消息历史
  messages: Message[]
  
  // 工具状态
  inProgressToolUseIDs: Set<string>
  
  // Token 使用
  tokensUsed: number
  
  // 错误状态
  lastError?: Error
}
```

### 2. 状态同步

**实时同步机制**:
```typescript
// 本地状态更新
function updateLocalState(updater: (prev: State) => State) {
  const newState = updater(currentState)
  currentState = newState
  
  // 通知订阅者
  notifyStateChange(newState)
}

// 远程状态轮询
async function pollRemoteState() {
  while (connected) {
    const remoteState = await bridge.pollState()
    
    // 合并远程状态
    updateLocalState(prev => ({
      ...prev,
      ...remoteState
    }))
    
    await sleep(1000) // 1秒轮询间隔
  }
}
```

### 3. 状态持久化

**会话存储** (src/utils/sessionStorage.ts):
```typescript
export function saveSessionState(
  sessionId: string,
  state: BridgeState
) {
  const statePath = getSessionStatePath(sessionId)
  writeFileSync(statePath, JSON.stringify(state, null, 2))
}

export function loadSessionState(
  sessionId: string
): BridgeState | null {
  const statePath = getSessionStatePath(sessionId)
  
  if (!existsSync(statePath)) {
    return null
  }
  
  const json = readFileSync(statePath, 'utf-8')
  return JSON.parse(json)
}
```

---

## 实现细节

### 1. Bridge 初始化

**REPL Bridge 初始化** (src/bridge/initReplBridge.ts):
```typescript
export async function initReplBridge(
  options: InitOptions
): Promise<ReplBridge> {
  // 1. 加载配置
  const config = await loadBridgeConfig()
  
  // 2. 初始化工具池
  const tools = await assembleToolPool(options)
  
  // 3. 创建 Query Engine
  const queryEngine = createQueryEngine({
    tools,
    config,
    ...options
  })
  
  // 4. 设置消息处理器
  setupMessageHandlers(queryEngine)
  
  // 5. 初始化状态
  const initialState = await loadSessionState(options.sessionId)
  
  // 6. 创建 Bridge 实例
  return {
    type: 'repl',
    queryEngine,
    state: initialState || getDefaultState(),
    sendMessage: (msg) => queryEngine.query(msg),
    close: () => queryEngine.cleanup()
  }
}
```

### 2. 消息处理

**入站消息处理** (src/bridge/inboundMessages.ts):
```typescript
export async function handleInboundMessage(
  message: Message,
  context: BridgeContext
): Promise<void> {
  // 1. 验证消息格式
  validateMessage(message)
  
  // 2. 消息路由
  switch (message.type) {
    case 'user':
      await handleUserMessage(message, context)
      break
    
    case 'tool_use':
      await handleToolUse(message, context)
      break
    
    case 'system':
      await handleSystemMessage(message, context)
      break
    
    default:
      logWarning(`未知消息类型: ${message.type}`)
  }
  
  // 3. 更新状态
  updateBridgeState(context, message)
}
```

### 3. 附件处理

**附件上传和下载** (src/bridge/inboundAttachments.ts):
```typescript
export async function handleAttachment(
  attachment: Attachment,
  context: BridgeContext
): Promise<ProcessedAttachment> {
  if (attachment.type === 'image') {
    // 1. 读取图片
    const buffer = readFileSync(attachment.path)
    
    // 2. 压缩和降采样
    const processed = await maybeResizeImage(buffer)
    
    // 3. 转换为 base64
    const base64 = processed.toString('base64')
    
    return {
      type: 'image',
      source: {
        type: 'base64',
        media_type: attachment.mimeType,
        data: base64
      }
    }
  }
  
  // 处理其他附件类型...
}
```

### 4. 连接管理

**自动重连机制**:
```typescript
class BridgeConnectionManager {
  private reconnectAttempts = 0
  private maxReconnectAttempts = 5
  
  async connect() {
    try {
      await this.bridge.connect()
      this.reconnectAttempts = 0
    } catch (error) {
      await this.handleConnectionError(error)
    }
  }
  
  private async handleConnectionError(error: Error) {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++
      
      // 指数退避
      const delay = Math.pow(2, this.reconnectAttempts) * 1000
      await sleep(delay)
      
      logInfo(`重连尝试 ${this.reconnectAttempts}/${this.maxReconnectAttempts}`)
      await this.connect()
    } else {
      logError('达到最大重连次数,放弃连接')
      throw error
    }
  }
}
```

### 5. 性能监控

**Bridge 性能指标**:
```typescript
interface BridgeMetrics {
  // 延迟统计
  averageLatency: number        // 平均延迟(ms)
  p95Latency: number            // P95 延迟
  p99Latency: number            // P99 延迟
  
  // 吞吐量
  messagesPerSecond: number     // 消息/秒
  bytesPerSecond: number        // 字节/秒
  
  // 错误率
  errorRate: number             // 错误率 (%)
  timeoutRate: number           // 超时率 (%)
  
  // 连接统计
  connectionUptime: number      // 连接正常时间(ms)
  reconnectCount: number        // 重连次数
}

// 收集指标
function collectMetrics(bridge: Bridge): BridgeMetrics {
  return {
    averageLatency: bridge.getAverageLatency(),
    p95Latency: bridge.getPercentileLatency(0.95),
    p99Latency: bridge.getPercentileLatency(0.99),
    messagesPerSecond: bridge.getMessageRate(),
    bytesPerSecond: bridge.getByteRate(),
    errorRate: bridge.getErrorRate(),
    timeoutRate: bridge.getTimeoutRate(),
    connectionUptime: bridge.getUptime(),
    reconnectCount: bridge.getReconnectCount()
  }
}
```

---

## 安全机制

### 1. JWT 认证

**Token 生成** (src/bridge/jwtUtils.ts):
```typescript
export function generateSessionToken(
  sessionId: string,
  userId: string
): string {
  const payload = {
    sessionId,
    userId,
    iat: Date.now(),
    exp: Date.now() + 24 * 60 * 60 * 1000 // 24小时有效期
  }
  
  return jwt.sign(payload, SECRET_KEY)
}

export function verifySessionToken(
  token: string
): TokenPayload {
  try {
    return jwt.verify(token, SECRET_KEY)
  } catch (error) {
    throw new UnauthorizedError('无效的会话 Token')
  }
}
```

### 2. 可信设备

**设备验证** (src/bridge/trustedDevice.ts):
```typescript
export async function verifyTrustedDevice(
  deviceId: string
): Promise<boolean> {
  // 1. 检查设备是否已注册
  const device = await loadDeviceInfo(deviceId)
  if (!device) {
    return false
  }
  
  // 2. 验证设备签名
  const isValid = await verifyDeviceSignature(device)
  if (!isValid) {
    return false
  }
  
  // 3. 检查设备是否过期
  if (device.expiresAt < Date.now()) {
    return false
  }
  
  return true
}
```

### 3. 加密通信

**HTTPS 和 WebSocket TLS**:
```typescript
const tlsOptions = {
  ca: readFileSync('/path/to/ca.crt'),
  cert: readFileSync('/path/to/client.crt'),
  key: readFileSync('/path/to/client.key')
}

const transport = new WebSocketTransport(url, {
  tls: tlsOptions,
  headers: {
    'Authorization': `Bearer ${token}`
  }
})
```

---

## 调试和故障排除

### 1. 调试模式

**启用调试**:
```bash
# 详细日志
codebuddy --debug

# Bridge 特定日志
DEBUG=bridge:* codebuddy
```

**调试输出** (src/bridge/bridgeDebug.ts):
```typescript
export function logBridgeEvent(
  event: string,
  data: any
) {
  if (process.env.DEBUG?.includes('bridge')) {
    console.log(`[Bridge] ${event}:`, JSON.stringify(data, null, 2))
  }
}
```

### 2. 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 连接超时 | 网络问题 | 检查网络连接,增加超时时间 |
| Token 无效 | Token 过期 | 重新认证获取新 Token |
| 消息丢失 | 批处理问题 | 手动刷新消息队列 |
| 状态不同步 | 轮询失败 | 重启会话或手动同步 |

### 3. 性能分析

**Bridge 性能分析器**:
```typescript
class BridgeProfiler {
  private events: ProfileEvent[] = []
  
  startEvent(name: string) {
    this.events.push({
      name,
      startTime: performance.now(),
      endTime: null
    })
  }
  
  endEvent(name: string) {
    const event = this.events.find(e => 
      e.name === name && e.endTime === null
    )
    
    if (event) {
      event.endTime = performance.now()
    }
  }
  
  report() {
    return this.events
      .filter(e => e.endTime !== null)
      .map(e => ({
        name: e.name,
        duration: e.endTime! - e.startTime
      }))
      .sort((a, b) => b.duration - a.duration)
  }
}
```

---

## 最佳实践

### 1. 会话管理

- ✅ 及时关闭不用的会话
- ✅ 使用会话恢复功能
- ✅ 定期清理会话文件
- ❌ 避免长时间空闲会话

### 2. 消息处理

- ✅ 使用批处理提高效率
- ✅ 处理大消息时分块传输
- ✅ 实现消息去重
- ❌ 避免阻塞主线程

### 3. 错误恢复

- ✅ 实现重试机制
- ✅ 优雅降级策略
- ✅ 记录详细错误日志
- ❌ 避免无限重连

---

## 相关文档

- [工具系统实现](./01-tools-system.md)
- [Agent 系统实现](./02-agent-system.md)
- [MCP 协议集成](./04-mcp-protocol.md)

---

**最后更新**: 2026-04-02
**维护者**: Claude Code Team
