# 🔧 配置修改标准流程 (OpenClaw Skill)

> **一备二改三验证，出了问题四步走**

这是 OpenClaw 配置修改的**标准操作流程**技能，确保每次配置修改都安全、可追溯、可回滚。

---

## 📦 安装

### 方式 A：ClawHub（推荐）

```bash
npx clawhub install config-standard-flow
```

### 方式 B：手动安装

```bash
git clone https://github.com/richardlyx/openclaw-skills.git
cp -r openclaw-skills/config-standard-flow ~/.openclaw/workspace-daily/skills/
openclaw gateway restart
```

---

## 🎯 核心原则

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

---

## 📋 快速开始

### 第 1 步：备份

```bash
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup.$(date +%Y%m%d_%H%M%S)
```

### 第 2 步：修改

```bash
# 编辑配置文件
code ~/.openclaw/openclaw.json

# 或使用其他编辑器
nano ~/.openclaw/openclaw.json
```

### 第 3 步：验证

```bash
# 语法验证
node -e "JSON.parse(require('fs').readFileSync('/Users/xxx/.openclaw/openclaw.json')); console.log('✅ 通过')"

# 服务验证
openclaw doctor
openclaw gateway status

# 功能验证
openclaw status
```

### 第 4 步：问题处理

如果验证失败：

1. **分析错误原因**
2. **提供替代方案**
3. **执行回滚操作**

```bash
# 回滚示例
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

## 📖 详细文档

完整的使用说明和示例请查看 [SKILL.md](./SKILL.md)

---

## 🔗 相关资源

- [OpenClaw 官方文档](https://docs.openclaw.ai)
- [ClawHub 技能市场](https://clawhub.com)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)

---

## 📄 许可证

MIT License

---

## 🤝 贡献

欢迎提交 Issue 和 PR！

**作者：** richardlyx  
**版本：** 1.0.0  
**更新日期：** 2026-03-08
