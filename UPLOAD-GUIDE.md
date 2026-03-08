# 📤 GitHub 上传指南

## 快速开始

### 1. 创建 GitHub 仓库

访问 https://github.com/new 创建新仓库：

- **仓库名：** `openclaw-config-standard-flow`
- **描述：** OpenClaw 配置修改标准流程 Skill
- **可见性：** Public（公开）
- **初始化：** ❌ 不要添加 README/.gitignore/LICENSE（我们已经有）

### 2. 上传文件

```bash
# 进入技能目录
cd ~/.openclaw/workspace-daily/skills/config-standard-flow/

# 初始化 Git
git init

# 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/richardlyx/openclaw-config-standard-flow.git

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: 配置修改标准流程 v1.0.0"

# 推送
git branch -M main
git push -u origin main
```

### 3. 发布到 ClawHub（可选）

```bash
# 登录 ClawHub
npx clawhub login

# 发布技能
npx clawhub publish ~/.openclaw/workspace-daily/skills/config-standard-flow/
```

---

## 仓库结构

```
openclaw-config-standard-flow/
├── SKILL.md           # OpenClaw 技能主文件（必需）
├── README.md          # GitHub 展示用（必需）
├── _meta.json         # 技能元数据（推荐）
├── .gitignore         # Git 忽略文件（推荐）
├── LICENSE            # 许可证（推荐）
└── UPLOAD-GUIDE.md    # 上传指南（本文件）
```

---

## GitHub 仓库描述模板

```markdown
# 🔧 OpenClaw 配置修改标准流程

> 一备二改三验证，出了问题四步走

OpenClaw 配置修改的标准操作流程 Skill，确保每次配置修改都安全、可追溯、可回滚。

## 🚀 安装

```bash
npx clawhub install config-standard-flow
```

## 📋 核心流程

1. **备份** - 创建带时间戳的备份
2. **修改** - 按官方规范更新
3. **验证** - 语法 + 服务 + 功能
4. **问题处理** - 分析 + 方案 + 回滚

## ⚠️ 三条禁令

- ❌ 不备份就修改
- ❌ 修改后不验证
- ❌ 验证失败不汇报

## 📖 详细文档

查看 [SKILL.md](./SKILL.md) 获取完整使用说明。

## 📄 许可证

MIT License
```

---

## 标签建议

在 GitHub 仓库添加以下标签：

- `openclaw`
- `skill`
- `config`
- `workflow`
- `best-practice`
- `security`
- `cli`
- `automation`

---

## 后续维护

### 更新版本

1. 修改 `SKILL.md` 和 `_meta.json` 中的版本号
2. 更新 `CHANGELOG.md`（如创建）
3. 提交并推送
4. 发布到 ClawHub

### 收集反馈

- 启用 GitHub Issues
- 添加讨论区
- 监控下载量和使用情况

---

## 推广建议

1. **OpenClaw 社区** - 在 Discord/论坛分享
2. **社交媒体** - Twitter/微博发布
3. **博客文章** - 写使用教程
4. **视频教程** - 录制使用演示

---

**祝发布顺利！** 🎉
