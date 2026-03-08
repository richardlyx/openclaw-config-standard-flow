---
name: 配置修改标准流程
slug: config-standard-flow
version: 1.0.0
description: OpenClaw 配置修改的标准操作流程 - 备份、修改、验证、问题处理四步法
author: richardlyx
homepage: https://github.com/richardlyx/openclaw-config-standard-flow
metadata: {"clawdbot":{"emoji":"🔧","requires":{"bins":[],"env":[],"config":[]},"os":["linux","darwin","win32"]}}
---

## 📜 配置修改标准流程

这是 OpenClaw 配置修改的**标准操作流程**，确保每次配置修改都安全、可追溯、可回滚。

---

## 🔥 核心原则

> **一备二改三验证，出了问题四步走**

| 步骤 | 口诀 | 动作 |
|------|------|------|
| 1 | 先备份 | 创建时间戳备份 |
| 2 | 再修改 | 按规范更新配置 |
| 3 | 后验证 | 语法 + 服务 + 功能 |
| 4 | 有问题 | 分析 + 方案 + 回滚 |

---

## ⚠️ 三条禁令

- ❌ **不备份就修改** → 禁止！
- ❌ **修改后不验证** → 禁止！
- ❌ **验证失败不汇报** → 禁止！

**这个流程必须严格执行，没有任何例外！**
