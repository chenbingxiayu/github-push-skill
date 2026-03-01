---
name: github-push-skill
description: "Guide for pushing Claude Code skills from local environment to GitHub repositories. Use when users want to upload or publish a local skill to GitHub. Supports standard skill structure with skill files in subdirectory. Trigger words: push skill, upload skill to github, publish skill, share skill on github, deploy skill to github."
---

# GitHub Push Skill Guide

Guide for pushing Claude Code skills from local environment to GitHub repositories.

## Directory Structure Requirements

### Local Skill Structure (in `~/.claude/skills/`)

```
~/.claude/skills/
└── skill-name/                    # Skill root directory
    ├── SKILL.md                   # Required: Main skill file with YAML frontmatter
    ├── references/                # Optional: Documentation and reference materials
    ├── scripts/                   # Optional: Executable scripts
    └── assets/                    # Optional: Templates and assets
```

### GitHub Repository Structure (Recommended)

Following the pattern of `arxiv-daily-paper`, the GitHub repository should have:

```
repo-name/                         # GitHub repository root
├── README.md                      # GitHub README (auto-generated)
├── LICENSE                        # License file (optional)
├── requirements.txt               # Python dependencies (optional)
└── skill-name/                    # Skill subdirectory (contains actual skill files)
    ├── SKILL.md                   # Main skill file
    ├── references/
    ├── scripts/
    └── assets/
```

### Important Notes on Directory Structure

1. **SKILL.md is required** - Every skill must have this file in the skill subdirectory
2. **Skill files go in subdirectory** - The actual skill files should be in a subdirectory matching the skill name
3. **README.md goes to repo root** - GitHub README should be at repository root, not in skill directory
4. **No .git in skill directory** - Clean up git history before/after push

## Prerequisites

- Git installed and configured
- GitHub CLI (`gh`) installed and authenticated, OR GitHub account with SSH/token access
- Local skill directory exists at `~/.claude/skills/`

## Push Methods

### Method 1: Using gh CLI (Recommended)

This method creates the proper directory structure with skill files in a subdirectory.

```bash
# Step 1: Navigate to a temporary directory
cd /tmp

# Step 2: Create repository structure
SKILL_NAME="skill-name"
mkdir -p $SKILL_NAME/$SKILL_NAME

# Step 3: Copy skill files to subdirectory
cp -r ~/.claude/skills/$SKILL_NAME/* $SKILL_NAME/$SKILL_NAME/

# Step 4: Generate README.md (optional, recommended)
# README should be generated based on SKILL.md content and placed at repo root
cat > $SKILL_NAME/README.md << 'EOF'
# Skill Name

Description of the skill...

## Installation

```bash
git clone https://github.com/OWNER/skill-name.git
cp -r skill-name/skill-name ~/.claude/skills/
```
EOF

# Step 5: Add requirements.txt if needed (optional)
cat > $SKILL_NAME/requirements.txt << 'EOF'
# Add Python dependencies here
dependency-name>=1.0.0
EOF

# Step 6: Initialize git and push
cd $SKILL_NAME
git init
git add .
git commit -m "Initial commit of $SKILL_NAME"

# Step 7: Create GitHub repository and push
gh repo create skill-name --public --source=. --remote=origin --push

# Step 8: Clean up
rm -rf /tmp/$SKILL_NAME
```

### Method 2: Manual Git Push with Subdirectory Structure

```bash
# Step 1: Navigate to a temporary directory
cd /tmp

# Step 2: Create repository structure
SKILL_NAME="skill-name"
mkdir -p $SKILL_NAME/$SKILL_NAME

# Step 3: Copy skill files to subdirectory
cp -r ~/.claude/skills/$SKILL_NAME/* $SKILL_NAME/$SKILL_NAME/

# Step 4: Generate README.md at repo root (optional)
cat > $SKILL_NAME/README.md << 'EOF'
# Skill Name

Description here...
EOF

# Step 5: Initialize and push
cd $SKILL_NAME
git init
git add .
git commit -m "Initial commit of $SKILL_NAME"

# Step 6: Create GitHub repo and add remote
gh repo create skill-name --public
git remote add origin https://github.com/OWNER/skill-name.git
git branch -M main
git push -u origin main

# Step 7: Clean up
rm -rf /tmp/$SKILL_NAME
```

### Method 3: Update Existing Repository

If the repository already exists and you want to update the skill:

```bash
# Step 1: Clone existing repo
cd /tmp
gh repo clone OWNER/skill-name
cd skill-name

# Step 2: Update skill subdirectory
rm -rf skill-name/*
cp -r ~/.claude/skills/skill-name/* skill-name/

# Step 3: Commit and push
git add .
git commit -m "Update skill files"
git push

# Step 4: Clean up
cd ..
rm -rf skill-name
```

## Step-by-Step Workflow

### Step 1: Identify the Skill to Push

Ask user for:
- Skill name (directory name in `~/.claude/skills/`)
- GitHub username/organization
- Repository visibility (public or private)
- Repository description (optional)

### Step 2: Verify Local Skill

```bash
# Check if skill exists locally
SKILL_NAME="skill-name"
SKILL_PATH="$HOME/.claude/skills/$SKILL_NAME"

if [ -d "$SKILL_PATH" ]; then
    echo "✓ Skill found: $SKILL_PATH"
    ls -la "$SKILL_PATH"
else
    echo "✗ Skill not found: $SKILL_PATH"
    exit 1
fi

# Verify SKILL.md exists
if [ -f "$SKILL_PATH/SKILL.md" ]; then
    echo "✓ SKILL.md exists"
    head -5 "$SKILL_PATH/SKILL.md"
else
    echo "✗ SKILL.md not found - skill structure invalid"
    exit 1
fi
```

### Step 3: Check for Existing GitHub Repo

```bash
# Check if repo already exists on GitHub
gh repo view OWNER/skill-name 2>/dev/null && echo "Repository exists" || echo "Repository does not exist"
```

### Step 4: Create Repository Structure with Subdirectory

```bash
# Create temporary directory with proper structure
cd /tmp
SKILL_NAME="skill-name"
REPO_DIR="repo-temp"

# Clean up if exists
rm -rf $REPO_DIR

# Create repo structure
mkdir -p $REPO_DIR/$SKILL_NAME

# Copy skill files to subdirectory
cp -r ~/.claude/skills/$SKILL_NAME/* $REPO_DIR/$SKILL_NAME/

echo "✓ Repository structure created"
ls -la $REPO_DIR/
ls -la $REPO_DIR/$SKILL_NAME/
```

### Step 5: Generate README.md (Optional but Recommended)

Generate README.md based on SKILL.md content and place it at repo root:

```bash
cd /tmp/$REPO_DIR

# Generate README.md (content should be created based on SKILL.md)
cat > README.md << 'EOF'
# {Skill Name}

{Description from SKILL.md}

## Installation

```bash
# Clone the repository
git clone https://github.com/OWNER/skill-name.git

# Copy skill to Claude Code skills directory
cp -r skill-name/skill-name ~/.claude/skills/

# Verify installation
ls ~/.claude/skills/skill-name/SKILL.md
```

## Usage

{Usage instructions}

## Directory Structure

```
skill-name/
├── README.md              # This file
├── requirements.txt       # Dependencies (optional)
└── skill-name/            # Skill directory
    ├── SKILL.md           # Skill definition
    ├── references/        # Documentation
    └── scripts/           # Scripts (optional)
```

## License

MIT License
EOF

echo "✓ README.md created"
```

### Step 6: Initialize and Push

```bash
cd /tmp/$REPO_DIR

# Initialize git
git init
git add .
git commit -m "Initial commit of $SKILL_NAME"

# Create GitHub repo and push
gh repo create $SKILL_NAME --public --source=. --remote=origin --push

echo "✓ Pushed to GitHub"
```

### Step 7: Verify Push

```bash
# Verify files on GitHub
gh repo view OWNER/$SKILL_NAME --json url,description

# Check structure
gh api repos/OWNER/$SKILL_NAME/contents | jq -r '.[].name'
```

### Step 8: Clean Up

```bash
# Remove temporary directory
rm -rf /tmp/$REPO_DIR

# Clean up any .git that might have been copied from skill
cd ~/.claude/skills/$SKILL_NAME
rm -rf .git 2>/dev/null

echo "✓ Cleanup complete"
```

## Common Issues and Solutions

### Issue: Repository Already Exists

**Cause**: GitHub repo with same name already exists
**Solution**:
```bash
# Option 1: Use different name
SKILL_NAME="skill-name-v2"

# Option 2: Update existing repo
cd /tmp
gh repo clone OWNER/skill-name
cd skill-name
rm -rf skill-name/*
cp -r ~/.claude/skills/skill-name/* skill-name/
git add .
git commit -m "Update skill"
git push
```

### Issue: Wrong Directory Structure

**Cause**: Skill files placed at repo root instead of subdirectory
**Solution**:
```bash
# Correct structure should be:
# repo/
# ├── README.md
# └── skill-name/
#     ├── SKILL.md
#     └── references/

# Not:
# repo/
# ├── README.md
# ├── SKILL.md          <- Wrong!
# └── references/       <- Wrong!

# Fix by reorganizing
cd /tmp/repo-temp
mkdir -p skill-name
mv SKILL.md references scripts assets skill-name/ 2>/dev/null
```

### Issue: GitHub Authentication Failed

**Cause**: Not logged in to gh CLI or invalid token
**Solution**:
```bash
# Login to gh CLI
gh auth login

# Or check status
gh auth status
```

## Best Practices

1. **Always use subdirectory structure** - Skill files should be in `skill-name/` subdirectory
2. **Generate README.md** - Create user-friendly README at repo root
3. **Clean up after push** - Remove temporary directories and .git folders
4. **Use consistent naming** - Repo name should match skill subdirectory name
5. **Make repos public** unless skill contains sensitive information
6. **Add requirements.txt** if skill has Python dependencies

## Example: Complete Push Process

```bash
# Example: Push github-push-skill to GitHub with proper structure

SKILL_NAME="github-push-skill"
OWNER="chenbingxiayu"
REPO_DIR="/tmp/repo-temp"

# 1. Clean up any existing temp directory
rm -rf $REPO_DIR

# 2. Create repository structure with subdirectory
mkdir -p $REPO_DIR/$SKILL_NAME
cp -r ~/.claude/skills/$SKILL_NAME/* $REPO_DIR/$SKILL_NAME/

# 3. Verify structure
echo "Repository structure:"
ls -la $REPO_DIR/
echo ""
echo "Skill files:"
ls -la $REPO_DIR/$SKILL_NAME/

# 4. Generate README.md at repo root
cat > $REPO_DIR/README.md << 'EOF'
# GitHub Push Skill

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skill-blue.svg">
</p>

## 简介

Claude Code Skill，用于将本地 skill 上传到 GitHub 仓库。

## 安装

```bash
# 克隆仓库
git clone https://github.com/chenbingxiayu/github-push-skill.git

# 复制 skill 到 Claude Code 目录
cp -r github-push-skill/github-push-skill ~/.claude/skills/

# 验证安装
ls ~/.claude/skills/github-push-skill/SKILL.md
```

## 使用方法

触发词：push skill, upload skill to github, publish skill

## 目录结构

```
github-push-skill/
├── README.md                      # 本文件
└── github-push-skill/             # Skill 目录
    ├── SKILL.md                   # Skill 定义
    └── references/                # 参考文档
```

## License

MIT License
EOF

# 5. Initialize git and push
cd $REPO_DIR
git init
git add .
git commit -m "Initial commit of $SKILL_NAME"

# 6. Create GitHub repo and push
gh repo create $SKILL_NAME --public --source=. --remote=origin --push

# 7. Verify
gh repo view $OWNER/$SKILL_NAME

# 8. Clean up
cd ..
rm -rf $REPO_DIR

echo "✓ Skill pushed successfully!"
```

## Quick Reference

| Scenario | Command |
|---------|---------|
| Check skill exists | `ls ~/.claude/skills/NAME/SKILL.md` |
| Create repo structure | `mkdir -p NAME/NAME && cp -r ~/.claude/skills/NAME/* NAME/NAME/` |
| Create GitHub repo | `gh repo create NAME --public --source=. --push` |
| Verify structure | `gh api repos/OWNER/NAME/contents` |
| Clean up temp | `rm -rf /tmp/repo-temp` |

## Step 9: Generate GitHub README (Recommended)

After creating the repository structure, generate a README.md file at the repository root (not in the skill subdirectory).

**Important: Generate README in Chinese (中文)** - 由于 skill 的 description 通常是中文，README 应该使用中文编写，以便中文用户更好地理解。

### README Generation Process (中文)

Use LLM to generate **Chinese** README based on SKILL.md content:

1. **Read the skill's SKILL.md** from `skill-name/SKILL.md`
2. **Extract key information**:
   - Name and description from YAML frontmatter (通常是中文描述)
   - Core functionality and features
   - Workflow and usage instructions
   - Directory structure
   - Requirements and prerequisites

3. **Generate comprehensive Chinese README** including:
   - 技能标题和徽章
   - 描述（基于 frontmatter）
   - 安装说明（注意：用户需要复制子目录）
   - 使用方法
   - 工作流程
   - 目录结构
   - 环境要求
   - 故障排除

4. **Key difference for subdirectory structure**:
   - 安装说明需要特别说明要复制子目录：
   ```bash
   git clone https://github.com/OWNER/skill-name.git
   cp -r skill-name/skill-name ~/.claude/skills/
   ```

### README Template Structure (中文模板)

```markdown
# {skill-中文名或英文名}

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skill-blue.svg">
</p>

## 简介

{从 SKILL.md frontmatter 提取的中文描述}

## 安装

### 前提条件

- [Claude Code](https://claude.ai/code) 已安装并配置
- Python 3.8+（可选，用于直接运行脚本）

### 从 GitHub 安装

```bash
# 克隆仓库
git clone https://github.com/OWNER/{skill-name}.git

# 复制 skill 子目录到 Claude Code skills 目录
cp -r {skill-name}/{skill-name} ~/.claude/skills/

# 或使用完整路径
cp -r {skill-name}/{skill-name} ~/.claude/skills/{skill-name}

# 验证安装
ls ~/.claude/skills/{skill-name}/SKILL.md
```

### 使用方法

安装后，可以通过提及与 {skill-name} 相关的关键词来调用此 skill。

### 触发词
{从 description 中提取的触发词}

### 示例

```
用户: {示例用户输入}

Claude: {示例响应}
```

## 工作流程

此 skill 遵循以下工作流程：

### 步骤 1: {步骤名}
{步骤说明}

### 步骤 2: {步骤名}
{步骤说明}

...

## 目录结构

```
{skill-name}/                    # GitHub 仓库根目录
├── README.md                    # 本文件（GitHub README）
├── LICENSE                      # 许可证（可选）
├── requirements.txt             # Python 依赖（可选）
└── {skill-name}/                # Skill 子目录（实际 skill 文件）
    ├── SKILL.md                 # Skill 主定义文件
    ├── references/              # 参考资料
    └── scripts/                 # 脚本文件（可选）
```

### 关键文件

| 文件 | 位置 | 描述 |
|------|------|------|
| `README.md` | 仓库根目录 | GitHub 展示用说明文档 |
| `SKILL.md` | skill 子目录 | Skill 主定义和说明 |
| `references/` | skill 子目录 | 文档和参考材料 |
| `scripts/` | skill 子目录 | 可执行脚本（如有） |

## 环境要求

- Claude Code CLI 或桌面应用
- 已启用 Skills 功能
- {其他特定要求}

## 故障排除

### Skill 无法加载

1. 确认复制的是子目录，不是整个仓库
2. 验证 `SKILL.md` 是否在 `~/.claude/skills/{skill-name}/` 下
3. 检查 YAML frontmatter 格式是否正确
4. 重启 Claude Code 重新加载 skills

### 安装问题

**问题**: 克隆后 skill 无法使用
**解决**: 确保复制的是子目录，不是仓库根目录：
```bash
# 正确
ls ~/.claude/skills/{skill-name}/SKILL.md

# 如果看到以下结构，说明复制错了：
# ~/.claude/skills/{skill-name}/{skill-name}/SKILL.md
# 应该只有一个 {skill-name} 层级
```

## 许可证

MIT 许可证 - 详见 [LICENSE](LICENSE)

---

*为 Claude Code Skill {skill-name} 生成*
*此 README 基于 SKILL.md 自动生成*
```

### Best Practices for Chinese README

1. **使用中文编写** - 由于用户主要是中文使用者，README 应使用中文
2. **强调子目录结构** - 明确说明需要复制子目录，不是整个仓库
3. **保留英文关键词** - 代码示例、文件名、目录名保留英文
4. **清晰的安装步骤** - 分步说明如何正确安装
5. **常见问题部分** - 特别说明子目录复制的常见问题

### README vs SKILL.md

| 特性 | README.md | SKILL.md |
|------|-----------|----------|
| 位置 | 仓库根目录 | skill 子目录 |
| 语言 | **中文**（面向用户） | 中文（面向 Claude） |
| 受众 | 人类用户 | Claude AI |
| 目的 | 吸引和指导用户 | 指导 Claude 行为 |
| 格式 | 标准 Markdown | YAML frontmatter + Markdown |
| 安装说明 | 需说明子目录复制 | 不涉及安装 |
