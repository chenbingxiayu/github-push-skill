# GitHub Push Skill

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skill-blue.svg">
</p>

## 简介

Claude Code Skill，用于将本地 skill 上传到 GitHub 仓库。

支持标准 skill 结构，skill 文件存放在子目录中，GitHub README 放在仓库根目录。

## 安装

```bash
# 克隆仓库
git clone https://github.com/chenbingxiayu/github-push-skill.git

# 复制 skill 子目录到 Claude Code skills 目录
cp -r github-push-skill/github-push-skill ~/.claude/skills/

# 验证安装
ls ~/.claude/skills/github-push-skill/SKILL.md
```

## 使用方法

触发词：push skill, upload skill to github, publish skill, share skill on github, deploy skill to github

### 示例

```
用户: 请把我的 skill 上传到 GitHub

Claude: 我来帮你将 skill 上传到 GitHub。首先让我确认一下信息...
```

## 工作流程

此 skill 遵循以下工作流程：

### 步骤 1: 确定要 Push 的 Skill
- 询问用户 skill 名称
- 确认 GitHub 用户名/组织
- 确认仓库可见性（public/private）

### 步骤 2: 验证本地 Skill
- 检查 skill 是否存在于 `~/.claude/skills/`
- 验证 `SKILL.md` 是否存在且格式正确

### 步骤 3: 创建仓库结构
- 在临时目录创建仓库结构
- 将 skill 文件复制到子目录中
- 生成 README.md 到仓库根目录

### 步骤 4: 初始化并 Push
- 初始化 git 仓库
- 创建 GitHub 仓库
- 推送到 GitHub

### 步骤 5: 验证和清理
- 验证 GitHub 上的文件
- 清理临时目录

## 目录结构

```
github-push-skill/                    # GitHub 仓库根目录
├── README.md                         # 本文件（GitHub README）
└── github-push-skill/                # Skill 子目录（实际 skill 文件）
    ├── SKILL.md                      # Skill 主定义文件
    └── references/                   # 参考资料
        ├── directory-structure.md
        └── gh-cli-commands.md
```

### 关键文件

| 文件 | 位置 | 描述 |
|------|------|------|
| `README.md` | 仓库根目录 | GitHub 展示用说明文档 |
| `SKILL.md` | skill 子目录 | Skill 主定义和说明 |
| `references/` | skill 子目录 | 文档和参考材料 |

## 环境要求

- Claude Code CLI 或桌面应用
- 已启用 Skills 功能
- GitHub CLI (`gh`) 已安装和认证
- Git 已安装和配置

## 故障排除

### Skill 无法加载

1. 确认复制的是子目录，不是整个仓库：
```bash
# 正确
ls ~/.claude/skills/github-push-skill/SKILL.md

# 错误（多了一层目录）
ls ~/.claude/skills/github-push-skill/github-push-skill/SKILL.md
```

2. 验证 `SKILL.md` 的 YAML frontmatter 格式是否正确
3. 重启 Claude Code 重新加载 skills

### GitHub 认证问题

```bash
# 检查 gh CLI 认证状态
gh auth status

# 重新登录
gh auth login
```

## 许可证

MIT License

---

*为 Claude Code Skill github-push-skill 生成*
