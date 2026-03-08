---
name: 配置修改标准流程
slug: config-standard-flow
version: 1.0.0
description: OpenClaw 配置修改的标准操作流程 - 备份、修改、验证、问题处理四步法
author: richardlyx
homepage: https://github.com/richardlyx/openclaw-skills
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

---

## 📋 标准流程详解

### 第 1 步：备份当前配置 🔒

**目标：** 确保可随时回滚

**操作：**
```bash
# 创建带时间戳的备份
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup.YYYYMMDD_HHMMSS

# 示例
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup.20260308_2003
```

**验证：**
```bash
# 确认备份文件存在
ls -la ~/.openclaw/openclaw.json.backup.*

# 确认备份内容有效
node -e "JSON.parse(require('fs').readFileSync('/Users/xxx/.openclaw/openclaw.json.backup.YYYYMMDD_HHMMSS'))"
```

**输出示例：**
```
✅ 备份完成：openclaw.json.backup.20260308_2003
```

---

### 第 2 步：按官方规范更新 🔧

**目标：** 保持配置 100% 合规

**操作：**

1. **阅读官方文档**
   - https://docs.openclaw.ai/config
   - https://docs.openclaw.ai/channels/telegram
   - 确保理解每个字段的含义

2. **编辑配置文件**
   ```bash
   # 使用喜欢的编辑器
   code ~/.openclaw/openclaw.json
   # 或
   nano ~/.openclaw/openclaw.json
   ```

3. **保持 JSON 规范**
   - ✅ 保持 JSON 结构完整
   - ✅ 字段命名 100% 准确
   - ✅ 数据类型正确（字符串、数字、布尔值、数组、对象）
   - ✅ 逗号、括号、引号匹配
   - ❌ 不使用 JSON5 特性（除非明确支持）

**示例修改：**
```json
// ✅ 正确
{
  "channels": {
    "telegram": {
      "groupPolicy": "allowlist",
      "groupAllowFrom": [284014484]
    }
  }
}

// ❌ 错误 - 缺少引号
{
  "channels": {
    "telegram": {
      groupPolicy: "allowlist"  // 字段名必须加引号
    }
  }
}
```

---

### 第 3 步：验证新配置 ✅

**目标：** 确保配置有效且功能正常

#### 3.1 语法验证

```bash
# 方法 1：使用 node
node -e "JSON.parse(require('fs').readFileSync('/Users/xxx/.openclaw/openclaw.json')); console.log('✅ JSON 语法验证通过')"

# 方法 2：使用 jq
jq '.' ~/.openclaw/openclaw.json > /dev/null && echo "✅ JSON 语法验证通过"

# 方法 3：使用 python
python3 -c "import json; json.load(open('/Users/xxx/.openclaw/openclaw.json')); print('✅ JSON 语法验证通过')"
```

**预期输出：**
```
✅ JSON 语法验证通过
```

#### 3.2 服务验证

```bash
# 检查 OpenClaw 配置
openclaw doctor

# 检查 Gateway 状态
openclaw gateway status

# 完整状态检查
openclaw status
```

**验证要点：**
- ✅ Gateway 运行正常
- ✅ 配置文件加载成功
- ✅ 模型/服务可用
- ✅ 通道（Telegram 等）正常

#### 3.3 功能验证

```bash
# 检查 agent 绑定
openclaw status | grep -A5 "Agents"

# 检查模型路由
openclaw status | grep -A5 "Sessions"

# 检查通道状态
openclaw status | grep -A5 "Channels"
```

**验证要点：**
- ✅ agent 绑定正确
- ✅ 模型路由正常
- ✅ 通道配置生效

---

### 第 4 步：问题处理 ⚠️

**目标：** 快速响应和修复问题

#### 若验证失败，立即提供：

**1. 错误根因分析 📋**

```bash
# 查看详细错误
openclaw doctor 2>&1 | tail -20

# 查看日志
tail -50 /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log

# 定位错误行
node -e "try{JSON.parse(require('fs').readFileSync('/Users/xxx/.openclaw/openclaw.json'))}catch(e){console.log('错误位置:',e.message)}"
```

**分析报告模板：**
```
错误类型：JSON 语法错误
错误位置：第 45 行，第 12 列
错误原因：缺少闭合括号
影响范围：Gateway 无法启动
```

**2. 可行的替代方案 💡**

提供 2-3 个解决方案：

```
方案 A（推荐）：修复 JSON 语法
  - 操作：添加缺少的闭合括号
  - 风险：低
  - 时间：1 分钟

方案 B：使用备份回滚
  - 操作：cp openclaw.json.backup.* openclaw.json
  - 风险：无
  - 时间：30 秒

方案 C：重新生成配置
  - 操作：openclaw wizard
  - 风险：中（可能丢失自定义配置）
  - 时间：5 分钟
```

**3. 回滚到备份的具体操作 🔙**

```bash
# 查看可用备份
ls -la ~/.openclaw/openclaw.json.backup.*

# 回滚到指定备份
cp ~/.openclaw/openclaw.json.backup.20260308_2003 ~/.openclaw/openclaw.json

# 重启 Gateway
openclaw gateway restart

# 验证回滚成功
openclaw gateway status
```

---

## 🎯 使用场景

### 适用场景

- ✅ 修改 Telegram Bot 配置
- ✅ 添加/删除模型配置
- ✅ 修改安全策略（groupPolicy 等）
- ✅ 调整 Gateway 设置
- ✅ 配置通道（Channel）参数
- ✅ 修改 Agent 绑定

### 不适用场景

- ❌ 临时测试配置（使用测试环境）
- ❌ 批量修改多个配置（使用脚本）
- ❌ 紧急故障修复（先恢复后分析）

---

## 📝 执行记录模板

每次配置修改后，记录到日志：

```markdown
## 配置修改记录

**日期：** 2026-03-08 20:03
**操作人：** AI 助理
**修改内容：** Telegram groupPolicy 改为 allowlist

**执行流程：**
1. ✅ 备份：openclaw.json.backup.20260308_2003
2. ✅ 修改：groupPolicy: open → allowlist
3. ✅ 验证：JSON 语法通过 + openclaw doctor 通过 + 实测通过
4. ✅ 结果：配置生效，Bot 正常响应

**回滚方案：**
cp ~/.openclaw/openclaw.json.backup.20260308_2003 ~/.openclaw/openclaw.json
openclaw gateway restart
```

---

## 🛡️ 安全提醒

1. **备份优先** - 任何修改前先备份
2. **小步快跑** - 每次只改一个配置项
3. **及时验证** - 修改后立即测试
4. **保留记录** - 记录每次修改内容和结果
5. **定期清理** - 保留最近 10 个备份即可

---

## 🔗 相关资源

- [OpenClaw 配置文档](https://docs.openclaw.ai/config)
- [OpenClaw 安全指南](https://docs.openclaw.ai/security)
- [OpenClaw 故障排除](https://docs.openclaw.ai/troubleshooting)
- [JSON 语法规范](https://www.json.org/json-zh.html)

---

## 📦 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0.0 | 2026-03-08 | 初始版本，包含完整的四步流程 |

---

## 🤝 贡献指南

欢迎提交 Issue 和 PR 改进此技能！

**GitHub:** https://github.com/richardlyx/openclaw-skills

---

_配置修改无小事，标准流程保平安！_
