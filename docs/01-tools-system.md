# 工具系统 (Tools System) 深度解析

> 版本: 2026-04-01 | 文件: `src/Tool.ts`, `src/tools.ts`

## 📋 目录

- [概述](#概述)
- [核心架构](#核心架构)
- [工具接口设计](#工具接口设计)
- [权限系统](#权限系统)
- [工具上下文](#工具上下文)
- [内置工具清单](#内置工具清单)
- [实现细节](#实现细节)

---

## 概述

Claude Code 的工具系统是整个应用的核心能力层,实现了 AI 与系统的交互桥梁。系统包含 **43+ 内置工具**,支持文件操作、代码搜索、命令执行、Web 抓取等功能。

### 核心特性

- ✅ **统一接口** - 所有工具实现同一接口规范
- ✅ **类型安全** - 基于 Zod 的输入/输出模式验证
- ✅ **权限控制** - 细粒度的工具级权限管理
- ✅ **进度追踪** - 实时工具执行进度反馈
- ✅ **异步支持** - 支持后台运行和长时间任务
- ✅ **可扩展性** - 支持 MCP 协议动态加载工具

---

## 核心架构

### 架构图

```
┌─────────────────────────────────────────────────────────┐
│                    Tool Interface                        │
│  (src/Tool.ts:15-21 - ToolInputJSONSchema)              │
└───────────────┬─────────────────────────────────────────┘
                │
        ┌───────┴───────┐
        │               │
┌───────▼──────┐  ┌────▼─────────┐
│ Built-in     │  │ MCP Tools    │
│ Tools (43+)  │  │ (Dynamic)    │
└───────┬──────┘  └────┬─────────┘
        │               │
        └───────┬───────┘
                │
        ┌───────▼───────────────────────┐
        │   Tool Execution Context      │
        │   (ToolUseContext)            │
        │   - Permissions               │
        │   - Progress Tracking         │
        │   - State Management          │
        └───────────────────────────────┘
```

### 数据流

```
用户输入 → AI 模型 → 工具调用请求
                         ↓
                  权限验证 (Permissions)
                         ↓
                  工具执行 (Tool.call)
                         ↓
             进度更新 (Progress Events)
                         ↓
                  结果返回 → AI 模型
```

---

## 工具接口设计

### 1. 核心接口定义

所有工具必须实现统一的接口规范:

```typescript
// src/Tool.ts:15-21
export type ToolInputJSONSchema = {
  [x: string]: unknown
  type: 'object'
  properties?: {
    [x: string]: unknown
  }
}
```

### 2. 工具定义结构

每个工具包含以下核心要素:

| 属性 | 类型 | 描述 |
|------|------|------|
| **name** | `string` | 工具唯一标识符 |
| **description** | `string` | 工具功能描述(AI 可见) |
| **input_schema** | `ToolInputJSONSchema` | 输入参数模式(Zod) |
| **output_schema** | `z.ZodSchema` | 输出结果模式 |
| **call** | `Function` | 工具执行逻辑 |
| **prompt** | `Function` | 动态生成工具描述 |

### 3. 输入输出模式

**输入模式** (基于 Zod 验证):
```typescript
// 示例: FileReadTool 输入模式
z.object({
  file_path: z.string().describe('文件路径(绝对或相对)'),
  offset: z.number().optional().describe('起始行号'),
  limit: z.number().optional().describe('读取行数')
})
```

**输出模式**:
```typescript
// 结构化输出 - 包含成功/失败状态
type ToolResult = 
  | { success: true; data: T }
  | { success: false; error: string }
```

---

## 权限系统

### 1. 权限模式

系统支持多种权限模式:

| 模式 | 描述 | 使用场景 |
|------|------|----------|
| **default** | 默认模式,每次询问 | 交互式会话 |
| **acceptEdits** | 自动接受编辑操作 | 信任代码修改 |
| **bypassPermissions** | 跳过所有权限检查 | 自动化脚本 |
| **plan** | 计划模式,先审核后执行 | 复杂任务 |

### 2. 权限上下文

```typescript
// src/Tool.ts:123-138
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode                    // 当前权限模式
  additionalWorkingDirectories: Map<...>  // 额外工作目录
  alwaysAllowRules: ToolPermissionRules   // 始终允许规则
  alwaysDenyRules: ToolPermissionRules    // 始终拒绝规则
  alwaysAskRules: ToolPermissionRules     // 始终询问规则
  isBypassPermissionsModeAvailable: bool  // 是否可绕过权限
  shouldAvoidPermissionPrompts?: bool     // 避免弹窗(后台 Agent)
}>
```

### 3. 权限验证流程

```
工具调用
   ↓
检查 alwaysDenyRules
   ↓ (未拒绝)
检查 alwaysAllowRules
   ↓ (未自动允许)
检查 alwaysAskRules
   ↓
显示权限对话框
   ↓
用户决策 (允许/拒绝/始终允许)
   ↓
执行工具或取消
```

### 4. 危险操作检测

系统内置危险模式检测器:

- **Bash 命令分类器** - 检测危险的 shell 命令
- **文件路径验证** - 防止访问系统敏感目录
- **PowerShell 检测** - 识别危险 Cmdlet

---

## 工具上下文

### 1. ToolUseContext 结构

```typescript
// src/Tool.ts:158-300
export type ToolUseContext = {
  // 配置选项
  options: {
    commands: Command[]
    debug: boolean
    mainLoopModel: string
    tools: Tools
    mcpClients: MCPServerConnection[]
    agentDefinitions: AgentDefinitionsResult
  }
  
  // 状态管理
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  
  // 消息管理
  messages: Message[]
  appendSystemMessage?: (msg: SystemMessage) => void
  
  // 进度追踪
  setInProgressToolUseIDs: Function
  setResponseLength: Function
  
  // 权限控制
  toolDecisions?: Map<string, PermissionResult>
  requestPrompt?: Function
  
  // Agent 上下文
  agentId?: AgentId
  agentType?: string
}
```

### 2. 核心功能

| 功能 | 方法 | 描述 |
|------|------|------|
| **状态读取** | `getAppState()` | 获取应用全局状态 |
| **状态更新** | `setAppState()` | 更新应用状态 |
| **消息追加** | `appendSystemMessage()` | 添加系统消息 |
| **进度更新** | `setInProgressToolUseIDs()` | 标记执行中的工具 |
| **权限请求** | `requestPrompt()` | 请求用户权限 |

---

## 内置工具清单

### 1. 文件操作工具 (6个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **FileReadTool** | 读取文件内容 | `src/tools/FileReadTool/` |
| **FileWriteTool** | 写入文件 | `src/tools/FileWriteTool/` |
| **FileEditTool** | 编辑文件(字符串替换) | `src/tools/FileEditTool/` |
| **MultiEditTool** | 批量编辑 | `src/tools/MultiEditTool/` |
| **NotebookEditTool** | Jupyter Notebook 编辑 | `src/tools/NotebookEditTool/` |
| **GlobTool** | 文件模式匹配 | `src/tools/GlobTool/` |

### 2. 代码搜索工具 (1个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **GrepTool** | 内容搜索(ripgrep) | `src/tools/GrepTool/` |

### 3. 执行工具 (4个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **BashTool** | 执行 Bash/PowerShell 命令 | `src/tools/BashTool/` |
| **AgentTool** | 创建子 Agent | `src/tools/AgentTool/` |
| **TaskOutputTool** | 读取任务输出 | `src/tools/TaskOutputTool/` |
| **TaskStopTool** | 停止后台任务 | `src/tools/TaskStopTool/` |

### 4. Web 工具 (2个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **WebFetchTool** | 抓取网页内容 | `src/tools/WebFetchTool/` |
| **WebSearchTool** | Web 搜索 | `src/tools/WebSearchTool/` |

### 5. 开发工具 (2个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **LSPTool** | 语言服务器协议 | `src/tools/LSPTool/` |
| **ToolSearchTool** | 搜索可用工具 | `src/tools/ToolSearchTool/` |

### 6. MCP 工具 (2个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **ListMcpResourcesTool** | 列出 MCP 资源 | `src/tools/ListMcpResourcesTool/` |
| **ReadMcpResourceTool** | 读取 MCP 资源 | `src/tools/ReadMcpResourceTool/` |

### 7. 协作工具 (3个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **TeamCreateTool** | 创建团队 | `src/tools/TeamCreateTool/` |
| **TeamDeleteTool** | 删除团队 | `src/tools/TeamDeleteTool/` |
| **SendMessageTool** | 发送消息 | `src/tools/SendMessageTool/` |

### 8. 交互工具 (5个)

| 工具名 | 功能 | 文件位置 |
|--------|------|----------|
| **AskUserQuestionTool** | 询问用户 | `src/tools/AskUserQuestionTool/` |
| **EnterPlanModeTool** | 进入计划模式 | `src/tools/EnterPlanModeTool/` |
| **ExitPlanModeTool** | 退出计划模式 | `src/tools/ExitPlanModeTool/` |
| **EnterWorktreeTool** | 进入 Worktree | `src/tools/EnterWorktreeTool/` |
| **ExitWorktreeTool** | 退出 Worktree | `src/tools/ExitWorktreeTool/` |

### 9. 其他工具 (18+个)

包括技能系统、配置管理、调试工具等。

---

## 实现细节

### 1. 工具注册机制

**工具池构建** (src/tools.ts:1-81):
```typescript
export function getTools(): Tools {
  const tools = [
    AgentTool,
    BashTool,
    FileReadTool,
    FileWriteTool,
    FileEditTool,
    GlobTool,
    GrepTool,
    // ... 更多工具
  ].filter(Boolean) // 移除条件编译为 null 的工具
  
  return new Map(tools.map(tool => [tool.name, tool]))
}
```

### 2. 条件编译

使用 Bun 特性开关实现条件编译:

```typescript
import { feature } from 'bun:bundle';

// 仅在 KAIROS 特性启用时包含
const SleepTool = feature('KAIROS')
  ? require('./tools/SleepTool/SleepTool.js').SleepTool
  : null;
```

### 3. 进度追踪

**进度事件类型** (src/types/tools.ts):
```typescript
export type ToolProgressData = 
  | BashProgress          // Shell 执行进度
  | AgentToolProgress     // Agent 执行进度
  | MCPProgress           // MCP 工具进度
  | WebSearchProgress     // Web 搜索进度
  | REPLToolProgress      // REPL 进度
```

**进度更新流程**:
```typescript
// 工具执行中发送进度事件
yield {
  type: 'progress',
  data: {
    status: 'running',
    message: '正在执行命令...'
  }
}
```

### 4. 错误处理

**统一错误格式**:
```typescript
type ToolError = {
  error: string
  code?: number
  details?: unknown
}

// 示例
throw new ToolError({
  error: '文件不存在',
  code: 404,
  details: { path: '/path/to/file' }
})
```

### 5. 工具校验

**输入验证** (基于 Zod):
```typescript
const input = inputSchema.parse(rawInput)
// 如果验证失败,自动抛出 ZodError
```

**输出验证**:
```typescript
const result = outputSchema.parse(rawOutput)
// 确保工具返回符合预期格式
```

---

## 工具开发指南

### 1. 创建新工具

```typescript
import { buildTool } from 'src/Tool.js'
import { z } from 'zod/v4'

export const MyCustomTool = buildTool({
  // 工具名称(唯一标识符)
  name: 'my_custom_tool',
  
  // 工具描述(AI 可见)
  description: '工具功能描述',
  
  // 输入模式
  inputSchema: z.object({
    param1: z.string().describe('参数说明'),
    param2: z.number().optional()
  }),
  
  // 输出模式
  outputSchema: z.object({
    result: z.string()
  }),
  
  // 执行逻辑
  async call(input, context) {
    // 实现工具逻辑
    const result = await doSomething(input.param1)
    
    return { result }
  }
})
```

### 2. 添加权限检查

```typescript
async call(input, context) {
  // 检查权限
  const hasPermission = await checkPermission(
    context.toolPermissionContext
  )
  
  if (!hasPermission) {
    throw new Error('权限不足')
  }
  
  // 继续执行...
}
```

### 3. 发送进度更新

```typescript
async *call(input, context) {
  yield { type: 'progress', message: '开始处理...' }
  
  const result = await longRunningTask()
  
  yield { type: 'progress', message: '处理完成' }
  
  return { result }
}
```

---

## 性能优化

### 1. 工具缓存

- 工具定义在模块加载时初始化
- 工具池使用 Map 结构(O(1) 查找)
- Lazy Schema 延迟加载(仅在使用时构建)

### 2. 并行执行

- 支持多个工具并行调用
- 使用 AbortController 实现取消机制
- 后台任务不阻塞主线程

### 3. 内存管理

- 文件状态使用 LRU 缓存
- 工具结果支持流式输出
- 大文件自动分块读取

---

## 最佳实践

### 1. 工具命名

- ✅ 使用描述性名称: `FileReadTool` 而非 `ReadTool`
- ✅ 保持一致性: 动词+名词格式
- ❌ 避免缩写: `FRT` → `FileReadTool`

### 2. 错误消息

- ✅ 提供清晰的错误原因
- ✅ 包含上下文信息(文件路径、行号等)
- ✅ 建议解决方案

### 3. 进度反馈

- ✅ 长时间操作提供进度更新
- ✅ 关键步骤发送里程碑事件
- ✅ 支持取消操作

---

## 安全考虑

### 1. 输入验证

- ✅ 所有输入必须通过 Zod 验证
- ✅ 文件路径进行规范化和安全检查
- ✅ 命令参数过滤危险字符

### 2. 权限控制

- ✅ 默认最小权限原则
- ✅ 敏感操作必须明确授权
- ✅ 支持权限审计日志

### 3. 资源限制

- ✅ 文件大小限制
- ✅ 命令执行超时
- ✅ 并发工具数量限制

---

## 相关文档

- [Agent 系统实现](./02-agent-system.md)
- [权限系统详解](./05-permission-system.md)
- [MCP 协议集成](./04-mcp-protocol.md)

---

**最后更新**: 2026-04-02
**维护者**: Claude Code Team
