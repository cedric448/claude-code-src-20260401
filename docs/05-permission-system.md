# 权限和安全机制深度解析

> 版本: 2026-04-01 | 文件: `src/utils/permissions/`

## 概述

权限系统是 Claude Code 的安全核心,实现了细粒度的操作控制和危险模式检测。

## 权限模式

| 模式 | 描述 | 使用场景 |
|------|------|----------|
| **default** | 每次询问 | 交互式会话 |
| **acceptEdits** | 自动接受编辑 | 信任代码修改 |
| **bypassPermissions** | 跳过所有检查 | 自动化脚本 |
| **plan** | 先审核后执行 | 复杂任务 |

## 危险操作检测

### Bash 命令分类器
```typescript
// src/utils/permissions/bashClassifier.ts
export function classifyBashCommand(cmd: string): Classification {
  // 检测危险命令
  if (cmd.match(/rm\s+-rf\s+\//)) {
    return { dangerous: true, reason: '删除根目录' }
  }
  
  // 检测系统修改
  if (cmd.match(/sudo|su\s/)) {
    return { dangerous: true, reason: '需要 root 权限' }
  }
  
  return { dangerous: false }
}
```

### 文件路径验证
```typescript
// src/utils/permissions/pathValidation.ts
export function validateFilePath(path: string): ValidationResult {
  // 禁止访问系统目录
  const forbiddenPaths = [
    '/etc/passwd',
    '/etc/shadow',
    '~/.ssh/id_rsa'
  ]
  
  for (const forbidden of forbiddenPaths) {
    if (path.includes(forbidden)) {
      return { valid: false, reason: '禁止访问敏感文件' }
    }
  }
  
  return { valid: true }
}
```

## 权限规则

### 规则类型
- **alwaysAllow** - 始终允许
- **alwaysDeny** - 始终拒绝  
- **alwaysAsk** - 始终询问

### 规则配置
```json
{
  "permissions": {
    "alwaysAllow": [
      { "tool": "Read", "pattern": "src/**" }
    ],
    "alwaysDeny": [
      { "tool": "Bash", "pattern": "rm -rf /" }
    ],
    "alwaysAsk": [
      { "tool": "Write", "pattern": "*.config.js" }
    ]
  }
}
```

## 安全最佳实践

1. ✅ 使用最小权限原则
2. ✅ 定期审查权限规则
3. ✅ 启用危险操作检测
4. ✅ 记录所有权限决策
5. ❌ 避免长期使用 bypassPermissions

## 相关文档
- [工具系统实现](./01-tools-system.md)
- [Bridge 层会话管理](./03-bridge-layer.md)

---
**最后更新**: 2026-04-02
