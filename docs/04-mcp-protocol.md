# MCP 协议集成深度解析

> 版本: 2026-04-01 | 文件: `src/services/mcp/client.ts`

## 概述

Model Context Protocol (MCP) 是 Claude Code 的核心扩展机制,允许通过标准协议集成外部工具和资源。

## 核心特性

- 🔌 **标准协议** - 基于 JSON-RPC 2.0
- 🛠️ **动态工具** - 运行时加载外部工具
- 📚 **资源管理** - 统一的资源访问接口
- 🔐 **OAuth 支持** - 安全的第三方认证
- 📡 **多传输方式** - stdio, HTTP, WebSocket

## MCP 服务器类型

### 1. Stdio 服务器
```typescript
const transport = new StdioClientTransport({
  command: 'node',
  args: ['server.js']
})
```

### 2. HTTP/SSE 服务器
```typescript
const transport = new SSEClientTransport({
  url: 'https://mcp-server.com/sse',
  headers: {
    'Authorization': `Bearer ${token}`
  }
})
```

### 3. WebSocket 服务器
```typescript
const transport = new WebSocketTransport({
  url: 'wss://mcp-server.com/ws'
})
```

## 工具集成

### ListMcpResourcesTool
列出 MCP 服务器提供的资源:
```typescript
ListMcpResources({
  server: 'my-mcp-server'
})
// 返回: [{ uri: 'file://...', name: '...' }]
```

### ReadMcpResourceTool
读取 MCP 资源内容:
```typescript
ReadMcpResource({
  uri: 'mcp://server/resource'
})
// 返回资源内容
```

### MCPTool (动态工具)
执行 MCP 服务器提供的工具:
```typescript
// MCP 工具自动注册为 mcp__server__toolName
mcp__github__create_issue({
  title: 'Bug report',
  body: '...'
})
```

## 配置示例

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "url": "https://mcp.example.com/postgres",
      "oauth": {
        "clientId": "...",
        "authUrl": "..."
      }
    }
  }
}
```

## OAuth 认证流程

```
1. 用户触发 OAuth 流程
   ↓
2. 打开浏览器授权页面
   ↓
3. 用户授权
   ↓
4. 回调获取 Token
   ↓
5. 保存 Token 到 Keychain
   ↓
6. 使用 Token 连接 MCP 服务器
```

## 相关文档
- [工具系统实现](./01-tools-system.md)
- [Bridge 层会话管理](./03-bridge-layer.md)

---
**最后更新**: 2026-04-02
