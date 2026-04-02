# Agent 编排系统深度解析

> 版本: 2026-04-01 | 文件: `src/tools/AgentTool/AgentTool.tsx`

## 📋 目录

- [概述](#概述)
- [核心概念](#核心概念)
- [Agent 类型](#agent-类型)
- [Agent 生命周期](#agent-生命周期)
- [多 Agent 协作](#多-agent-协作)
- [实现细节](#实现细节)

---

## 概述

Agent 系统是 Claude Code 的核心编排能力,实现了任务的智能分解和并行执行。系统支持创建专业 Agent、后台执行、团队协作等高级特性。

### 核心特性

- 🤖 **多种 Agent 类型** - 通用、专业、自定义 Agent
- ⚡ **并行执行** - 多个 Agent 同时工作
- 🔄 **状态管理** - 完整的生命周期追踪
- 💬 **消息传递** - Agent 间通信机制
- 🎯 **智能路由** - 自动选择合适的 Agent
- 🏖️ **后台运行** - 长时间任务支持

---

## 核心概念

### 1. Agent 定义

**Agent 是什么?**
- 独立的 AI 工作单元
- 有明确的任务目标和上下文
- 可以调用工具完成工作
- 支持嵌套(Agent 可创建子 Agent)

### 2. Agent 类型体系

```
┌─────────────────────────────────────┐
│         Agent 类型体系               │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Built-in Agents           │   │
│  │  - general-purpose          │   │
│  │  - Explore                  │   │
│  │  - Bash                     │   │
│  │  - Plan                     │   │
│  ├─────────────────────────────┤   │
│  │   Plugin Agents             │   │
│  │  - code-reviewer            │   │
│  │  - tdd-guide                │   │
│  │  - security-reviewer        │   │
│  ├─────────────────────────────┤   │
│  │   Custom Agents             │   │
│  │  - 用户自定义               │   │
│  │  - 项目特定                 │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### 3. Agent 执行模式

| 模式 | 描述 | 使用场景 |
|------|------|----------|
| **同步执行** | 主线程等待完成 | 快速任务 |
| **异步后台** | 后台运行,通知完成 | 长时间任务 |
| **团队模式** | 多个 Agent 协作 | 复杂项目 |
| **Fork 模式** | 隔离环境执行 | 实验性修改 |
| **远程模式** | CCR 环境执行 | 资源密集型 |

---

## Agent 类型

### 1. 内置 Agent

#### general-purpose (通用 Agent)

```typescript
// src/tools/AgentTool/built-in/generalPurposeAgent.js:49
export const GENERAL_PURPOSE_AGENT: AgentDefinition = {
  name: 'general-purpose',
  description: '通用多步骤任务 Agent',
  prompt: '执行复杂的多步骤任务...'
}
```

**特点**:
- 最灵活的 Agent 类型
- 适合各种复杂任务
- 访问所有工具

**使用场景**:
- 代码搜索和分析
- 文件操作和重构
- 多步骤自动化任务

#### Explore Agent

**特点**:
- 快速代码库探索
- 优化的搜索策略
- 支持彻底性级别控制

**使用场景**:
- 代码库结构分析
- 功能实现查找
- 依赖关系梳理

#### Bash Agent

**特点**:
- 专注命令执行
- 最小权限原则
- 快速响应

**使用场景**:
- Git 操作
- 构建工具运行
- 测试执行

### 2. 专业 Agent

#### code-reviewer (代码审查)

**功能**:
- 代码质量检查
- 最佳实践验证
- 安全漏洞扫描

**调用时机**:
- 完成重要代码后
- 提交 PR 前
- 重构完成后

#### tdd-guide (测试驱动开发)

**功能**:
- 强制先写测试
- 测试覆盖率检查
- TDD 流程引导

**调用时机**:
- 新功能实现前
- Bug 修复时
- 重构代码时

#### security-reviewer (安全审查)

**功能**:
- OWASP Top 10 检查
- 密钥泄露检测
- 注入攻击防护

**调用时机**:
- 处理敏感代码
- 提交前审查
- 定期安全扫描

### 3. 自定义 Agent

用户可在 `~/.claude/agents/` 目录创建自定义 Agent:

```markdown
# ~/.claude/agents/my-agent.md

Name: my-custom-agent
Description: 我的自定义 Agent
Model: sonnet

## 系统提示

你是一个专业的...

## 示例

...
```

---

## Agent 生命周期

### 1. 创建阶段

```typescript
// src/tools/AgentTool/AgentTool.tsx:82-101
const baseInputSchema = z.object({
  description: z.string(),     // 简短描述(3-5词)
  prompt: z.string(),          // 任务提示
  subagent_type: z.string(),   // Agent 类型
  model: z.enum(['sonnet', 'opus', 'haiku']), // 模型选择
  run_in_background: z.boolean() // 后台运行
})
```

**创建流程**:
```
1. 验证输入参数
   ↓
2. 选择 Agent 类型
   ↓
3. 检查权限和前置条件
   ↓
4. 初始化 Agent 上下文
   ↓
5. 分配 Agent ID
   ↓
6. 注册到任务管理器
```

### 2. 执行阶段

**同步执行流程**:
```
1. 构建系统提示
   ↓
2. 准备工具池
   ↓
3. 创建消息上下文
   ↓
4. 调用 AI 模型
   ↓
5. 处理工具调用
   ↓
6. 收集结果
   ↓
7. 返回输出
```

**异步执行流程**:
```
1. 创建后台任务
   ↓
2. 返回 Agent ID
   ↓
3. 后台运行 (独立线程)
   ↓
4. 进度更新 (周期性)
   ↓
5. 完成通知
   ↓
6. 结果持久化
```

### 3. 状态追踪

```typescript
// Agent 状态类型
type AgentStatus = 
  | 'pending'      // 等待执行
  | 'running'      // 执行中
  | 'completed'    // 已完成
  | 'failed'       // 失败
  | 'cancelled'    // 已取消
```

**状态转换图**:
```
pending → running → completed
            ↓
          failed
            ↓
        cancelled
```

### 4. 清理阶段

```typescript
// Agent 清理步骤
1. 停止所有子任务
2. 释放资源(文件句柄、网络连接)
3. 保存执行日志
4. 更新任务状态
5. 发送完成通知
6. 清理临时文件
```

---

## 多 Agent 协作

### 1. 团队模式 (Team Mode)

**架构**:
```
┌──────────────────────────────────────┐
│           Leader Agent               │
│      (协调和任务分配)                 │
└──────────┬───────────────────────────┘
           │
    ┌──────┴──────┐
    │             │
┌───▼────┐   ┌───▼────┐   ┌──────────┐
│Worker 1│   │Worker 2│   │Worker 3  │
│(前端)  │   │(后端)  │   │(测试)    │
└────────┘   └────────┘   └──────────┘
```

**创建团队**:
```typescript
// 使用 TeamCreateTool
{
  team_name: "my-team",
  description: "前端开发团队"
}

// 创建团队成员
Task({
  name: "frontend-dev",
  team_name: "my-team",
  subagent_type: "general-purpose",
  prompt: "实现 UI 组件"
})
```

### 2. 消息传递

**SendMessageTool**:
```typescript
SendMessage({
  to: "frontend-dev",    // 目标 Agent
  message: "UI 组件已完成",
  data: { componentPath: "..." }
})
```

**消息队列**:
```
Agent A  ──消息→  [队列]  ──消息→  Agent B
         ←响应──  [队列]  ←响应──
```

### 3. 任务同步

**共享任务列表**:
- 所有团队成员共享同一任务列表
- 使用 TaskList 查看可用任务
- 使用 TaskUpdate 认领任务

**示例流程**:
```typescript
// Agent 1: 创建任务
TaskCreate({
  subject: "实现登录 API",
  description: "..."
})

// Agent 2: 查看任务
TaskList()

// Agent 2: 认领任务
TaskUpdate({
  taskId: "1",
  owner: "agent-2",
  status: "in_progress"
})

// Agent 2: 完成任务
TaskUpdate({
  taskId: "1",
  status: "completed"
})
```

---

## 实现细节

### 1. Agent 工具实现

**核心代码位置**: `src/tools/AgentTool/AgentTool.tsx:196`

```typescript
export const AgentTool = buildTool({
  name: AGENT_TOOL_NAME,
  
  // 动态生成工具描述
  async prompt({ agents, tools, getToolPermissionContext }) {
    const availableAgents = filterAgents(agents)
    return buildPromptDescription(availableAgents)
  },
  
  // 输入/输出模式
  inputSchema,
  outputSchema,
  
  // 执行逻辑
  async *call(input, context) {
    // 验证和路由
    const agentType = selectAgentType(input)
    
    // 创建 Agent 实例
    const agent = await createAgent(agentType, input, context)
    
    // 执行 Agent
    if (input.run_in_background) {
      yield* runAsyncAgent(agent)
    } else {
      yield* runSyncAgent(agent)
    }
  }
})
```

### 2. Agent 上下文

**上下文继承**:
```typescript
function createSubagentContext(parent, agent): AgentContext {
  return {
    // 继承父级配置
    ...parent,
    
    // Agent 特定配置
    agentId: agent.id,
    agentType: agent.type,
    
    // 隔离的状态
    messages: [],
    toolDecisions: new Map(),
    
    // 共享的资源
    tools: parent.tools,
    mcpClients: parent.mcpClients
  }
}
```

### 3. 进度追踪

**进度事件类型** (src/types/tools.ts):
```typescript
export type AgentToolProgress = {
  type: 'agent_progress'
  agentId: string
  status: 'starting' | 'running' | 'completed' | 'failed'
  message?: string
  tokensUsed?: number
  progress?: number  // 0-100
}
```

**进度发送**:
```typescript
async function* runAgent(agent) {
  yield {
    type: 'agent_progress',
    status: 'starting',
    message: `启动 ${agent.type} Agent...`
  }
  
  // ... 执行逻辑
  
  yield {
    type: 'agent_progress',
    status: 'running',
    progress: 50,
    tokensUsed: 1000
  }
  
  yield {
    type: 'agent_progress',
    status: 'completed',
    progress: 100
  }
}
```

### 4. 错误处理

**错误类型**:
```typescript
class AgentError extends Error {
  constructor(
    message: string,
    public agentId: string,
    public agentType: string,
    public cause?: Error
  ) {
    super(message)
  }
}
```

**错误恢复策略**:
1. **重试机制** - 临时失败自动重试
2. **降级处理** - 使用更简单的 Agent
3. **优雅失败** - 返回部分结果
4. **错误上报** - 记录遥测数据

### 5. 资源管理

**Agent 资源限制**:
```typescript
const AGENT_LIMITS = {
  maxDepth: 5,              // 最大嵌套深度
  maxConcurrent: 10,        // 最大并发数
  maxTokens: 100_000,       // Token 限制
  maxDuration: 600_000      // 最大执行时间(ms)
}
```

**资源清理**:
```typescript
async function cleanupAgent(agent: Agent) {
  // 1. 取消所有子任务
  await cancelChildTasks(agent.id)
  
  // 2. 清理文件句柄
  await closeOpenFiles(agent.id)
  
  // 3. 释放网络连接
  await closeMcpConnections(agent.id)
  
  // 4. 清理临时目录
  if (agent.worktree) {
    await removeAgentWorktree(agent.worktree)
  }
  
  // 5. 取消注册
  unregisterAgent(agent.id)
}
```

---

## Fork 模式 (高级特性)

### 1. 概念

Fork 模式创建主会话的完整副本,在隔离环境中执行:

```
主会话 (main)
   │
   ├─ Fork Agent 1 (实验分支A)
   │   └─ 独立的消息历史
   │   └─ 独立的工具决策
   │
   └─ Fork Agent 2 (实验分支B)
       └─ 独立的消息历史
       └─ 独立的工具决策
```

### 2. 使用场景

- **并行探索** - 同时尝试多种方案
- **风险隔离** - 危险操作在 Fork 中执行
- **性能优化** - 并行处理独立子任务

### 3. 实现原理

**消息复制** (src/tools/AgentTool/forkSubagent.ts:51):
```typescript
function buildForkedMessages(parent: Message[]): Message[] {
  return parent.map(msg => ({
    ...msg,
    // 移除工具结果(减小上下文)
    toolUseResult: undefined
  }))
}
```

**缓存共享**:
- Fork Agent 共享父会话的 prompt cache
- 减少 API 调用成本
- 加快启动速度

---

## 性能优化

### 1. 启动优化

- **延迟加载** - 仅加载需要的 Agent 定义
- **缓存工具池** - 工具列表复用
- **并行初始化** - 多个 Agent 并行创建

### 2. 执行优化

- **流式输出** - 实时返回结果
- **增量更新** - 避免重复计算
- **智能缓存** - 文件内容 LRU 缓存

### 3. 资源优化

- **按需加载模型** - 仅加载使用的模型
- **连接池复用** - MCP 连接复用
- **内存限制** - 控制并发 Agent 数量

---

## 最佳实践

### 1. Agent 选择

| 任务类型 | 推荐 Agent | 原因 |
|---------|-----------|------|
| 代码搜索 | Explore | 专门优化搜索 |
| 命令执行 | Bash | 最小权限 |
| 复杂任务 | general-purpose | 功能完整 |
| 代码审查 | code-reviewer | 专业检查 |

### 2. 后台执行

**何时使用后台模式**:
- ✅ 任务耗时 > 2 分钟
- ✅ 不需要立即结果
- ✅ 可独立完成的任务

**何时避免后台模式**:
- ❌ 需要用户交互
- ❌ 依赖主会话状态
- ❌ 快速任务(< 30 秒)

### 3. 团队协作

**团队设计原则**:
- 明确的角色分工
- 清晰的通信协议
- 共享的任务列表
- 避免资源竞争

---

## 调试和监控

### 1. 日志记录

```typescript
// Agent 执行日志
logEvent('agent_started', {
  agentId: agent.id,
  agentType: agent.type,
  prompt: agent.prompt
})

logEvent('agent_completed', {
  agentId: agent.id,
  duration: elapsed,
  tokensUsed: tokens
})
```

### 2. 性能追踪

- **Token 使用统计**
- **执行时间分析**
- **工具调用频率**
- **错误率监控**

### 3. 调试工具

- `--debug` 标志 - 详细日志
- Agent 输出文件 - `getTaskOutputPath()`
- 任务列表检查 - `TaskList`

---

## 相关文档

- [工具系统实现](./01-tools-system.md)
- [Bridge 层会话管理](./03-bridge-layer.md)
- [权限系统详解](./05-permission-system.md)

---

**最后更新**: 2026-04-02
**维护者**: Claude Code Team
