---
name: github-push-skill
description: "Guide for pushing Claude Code skills from local environment to GitHub repositories. Use when users want to upload or publish a local skill to GitHub. Supports standard skill structure with skill files in subdirectory. Trigger words: push skill, upload skill to github, publish skill, share skill on github, deploy skill to github."
---

# GitHub Push Skill Guide

Guide for pushing Claude Code skills from local environment to GitHub repositories with proper subdirectory structure.

---

## 1. Overview

This skill helps users push their local Claude Code skills to GitHub with the recommended directory structure:
- Skill files are placed in a subdirectory matching the skill name
- README.md is placed at the repository root
- This structure makes it easier for others to install the skill

---

## 2. Directory Structure

### 2.1 Local Skill Structure

```
~/.claude/skills/
└── skill-name/                    # Skill root directory
    ├── SKILL.md                   # Required: Main skill file
    ├── references/                # Optional: Documentation
    ├── scripts/                   # Optional: Scripts
    └── assets/                    # Optional: Assets
```

### 2.2 GitHub Repository Structure

```
repo-name/                         # GitHub repository root
├── README.md                      # GitHub README (user-friendly)
├── LICENSE                        # License file (optional)
├── requirements.txt               # Dependencies (optional)
└── skill-name/                    # Skill subdirectory
    ├── SKILL.md                   # Skill definition
    ├── references/
    ├── scripts/
    └── assets/
```

### 2.3 Key Points

1. **SKILL.md must exist** in the skill subdirectory
2. **Skill files go in subdirectory** - named after the skill
3. **README.md at repo root** - for GitHub display
4. **Clean up .git** - remove from skill directory after push

---

## 3. Prerequisites

- Git installed and configured
- GitHub CLI (`gh`) installed and authenticated
- Local skill exists at `~/.claude/skills/skill-name/`
- SKILL.md exists in the skill directory

---

## 4. Complete Workflow

### Step 1: Gather Information

Ask user for:
- Skill name (directory name in `~/.claude/skills/`)
- GitHub username/organization
- Repository visibility (public or private)

### Step 2: Verify Local Skill

```bash
SKILL_NAME="skill-name"
SKILL_PATH="$HOME/.claude/skills/$SKILL_NAME"

# Check if skill exists
if [ ! -d "$SKILL_PATH" ]; then
    echo "✗ Skill not found: $SKILL_PATH"
    exit 1
fi

# Verify SKILL.md exists
if [ ! -f "$SKILL_PATH/SKILL.md" ]; then
    echo "✗ SKILL.md not found"
    exit 1
fi

echo "✓ Skill verified"
head -5 "$SKILL_PATH/SKILL.md"
```

### Step 3: Check for Existing GitHub Repo

```bash
gh repo view OWNER/$SKILL_NAME 2>/dev/null && echo "⚠ Repository exists" || echo "✓ Repository available"
```

### Step 4: Create Repository Structure

```bash
cd /tmp
REPO_DIR="repo-temp"

# Clean up if exists
rm -rf $REPO_DIR

# Create structure: repo/skill-name/
mkdir -p $REPO_DIR/$SKILL_NAME

# Copy skill files to subdirectory
cp -r ~/.claude/skills/$SKILL_NAME/* $REPO_DIR/$SKILL_NAME/

echo "✓ Structure created"
ls -la $REPO_DIR/
```

### Step 5: Generate README.md

Create README.md at the repository root (not in subdirectory). The README should include: title, description (Chinese), installation instructions, usage, and license.

```bash
cd /tmp/$REPO_DIR

# Create README.md with proper structure
# (Use LLM to generate content based on SKILL.md)

cat > README.md << 'ENDOFREADME'
# Skill Name

Skill description here...

Installation:
  git clone https://github.com/OWNER/skill-name.git
  cp -r skill-name/skill-name ~/.claude/skills/
  ls ~/.claude/skills/skill-name/SKILL.md

Usage:
  Trigger words: push skill, upload to github...

Directory Structure:
  skill-name/
  ├── README.md
  └── skill-name/
      ├── SKILL.md
      └── references/

License: MIT
ENDOFREADME

echo "✓ README.md created"
```

**README Content Guidelines:**
- Title: Skill name with badge
- Description: Extract from SKILL.md frontmatter (Chinese)
- Installation: Must emphasize copying subdirectory, not whole repo
- Usage: Trigger words and examples
- Structure: Visual directory tree
- License: MIT (recommended)

### Step 6: Initialize Git and Push

```bash
cd /tmp/$REPO_DIR

# Initialize git
git init
git add .
git commit -m "Initial commit of $SKILL_NAME"

# Create GitHub repo and push
gh repo create $SKILL_NAME \
  --public \
  --source=. \
  --remote=origin \
  --push

echo "✓ Pushed to GitHub"
```

### Step 7: Verify Push

```bash
# Verify on GitHub
gh repo view OWNER/$SKILL_NAME --json url,description

# Check file structure
gh api repos/OWNER/$SKILL_NAME/contents | jq -r '.[].name'
```

### Step 8: Clean Up

```bash
# Remove temporary directory
rm -rf /tmp/$REPO_DIR

# Clean up any .git in skill directory
cd ~/.claude/skills/$SKILL_NAME
rm -rf .git 2>/dev/null

echo "✓ Cleanup complete"
```

---

## 5. Push Methods Reference

### Method 1: Using gh CLI (Recommended)

One-command approach using gh CLI's built-in repo creation:

```bash
cd /tmp
SKILL_NAME="skill-name"

# Create structure
mkdir -p $SKILL_NAME/$SKILL_NAME
cp -r ~/.claude/skills/$SKILL_NAME/* $SKILL_NAME/$SKILL_NAME/
cd $SKILL_NAME

# Initialize and push in one command
git init
git add .
git commit -m "Initial commit"
gh repo create $SKILL_NAME --public --source=. --push

# Clean up
cd ..
rm -rf $SKILL_NAME
```

### Method 2: Manual Git Push

More control over the push process:

```bash
cd /tmp
SKILL_NAME="skill-name"
mkdir -p $SKILL_NAME/$SKILL_NAME
cp -r ~/.claude/skills/$SKILL_NAME/* $SKILL_NAME/$SKILL_NAME/
cd $SKILL_NAME

git init
git add .
git commit -m "Initial commit"

# Create repo separately
gh repo create $SKILL_NAME --public

# Add remote and push
git remote add origin https://github.com/OWNER/$SKILL_NAME.git
git branch -M main
git push -u origin main

cd ..
rm -rf $SKILL_NAME
```

### Method 3: Update Existing Repository

For updating a skill that's already on GitHub:

```bash
cd /tmp
SKILL_NAME="skill-name"

# Clone existing repo
gh repo clone OWNER/$SKILL_NAME
cd $SKILL_NAME

# Update skill subdirectory
rm -rf $SKILL_NAME/*
cp -r ~/.claude/skills/$SKILL_NAME/* $SKILL_NAME/

# Commit and push
git add .
git commit -m "Update skill files"
git push

# Clean up
cd ..
rm -rf $SKILL_NAME
```

---

## 6. Common Issues and Solutions

### Issue: Repository Already Exists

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

**Problem**: Files placed at repo root instead of subdirectory

**Solution**:
```bash
cd /tmp/repo-temp

# Create subdirectory and move files
mkdir -p skill-name
mv SKILL.md references scripts assets skill-name/ 2>/dev/null

# Verify structure
ls -la
# Should show: README.md, skill-name/
```

### Issue: GitHub Authentication Failed

```bash
# Check status
gh auth status

# Login
gh auth login
```

### Issue: SKILL.md Not Found

```bash
# Verify skill structure
ls ~/.claude/skills/skill-name/SKILL.md

# Check if wrong nesting level
ls ~/.claude/skills/skill-name/*/SKILL.md 2>/dev/null && echo "Too many nested directories"
```

---

## 7. Best Practices

1. **Always use subdirectory structure** - Keep skill files in `skill-name/` subdirectory
2. **Generate README.md** - Create user-friendly README at repo root
3. **Use consistent naming** - Repo name should match skill subdirectory name
4. **Clean up after push** - Remove temporary directories and .git folders
5. **Make repos public** - Unless skill contains sensitive information
6. **Verify before push** - Check SKILL.md exists and is valid

---

## 8. Quick Reference

| Task | Command |
|------|---------|
| Verify skill | `ls ~/.claude/skills/NAME/SKILL.md` |
| Create structure | `mkdir -p NAME/NAME && cp -r ~/.claude/skills/NAME/* NAME/NAME/` |
| Push to GitHub | `gh repo create NAME --public --source=. --push` |
| Verify push | `gh repo view OWNER/NAME` |
| Clean up | `rm -rf /tmp/repo-temp && rm -rf ~/.claude/skills/NAME/.git` |

---

## 9. README Generation Guide

### 9.1 When to Generate README

Always generate a README.md when pushing a skill to GitHub. The README:
- Is written in **Chinese** (for Chinese users)
- Goes at the **repository root** (not in skill subdirectory)
- Explains how to install from the subdirectory structure

### 9.2 README Generation Steps

1. **Read SKILL.md** from `skill-name/SKILL.md`
2. **Extract information**:
   - Name from frontmatter
   - Description (usually in Chinese)
   - Workflow and features
   - Trigger words
3. **Generate README** with:
   - Title and badge
   - Description
   - Installation instructions (emphasize subdirectory copy)
   - Usage examples
   - Directory structure diagram
   - Troubleshooting

### 9.3 Key Installation Instructions

The README must clearly explain the subdirectory installation. Example content:

```markdown
[Section: Installation]

\`\`\`bash
# Clone repository
git clone https://github.com/OWNER/skill-name.git

# Copy skill subdirectory (not the whole repo)
cp -r skill-name/skill-name ~/.claude/skills/

# Verify
ls ~/.claude/skills/skill-name/SKILL.md
\`\`\`

**Note**: Must copy subdirectory, not repository root!
```

### 9.4 README vs SKILL.md Comparison

| Aspect | README.md | SKILL.md |
|--------|-----------|----------|
| Location | Repo root | Skill subdirectory |
| Language | Chinese (for users) | Chinese (for Claude) |
| Audience | Human users | Claude AI |
| Purpose | User guide | AI instructions |
| Installation | Must explain subdirectory copy | Not applicable |

---

## 10. Example: Complete Push Process

```bash
#!/bin/bash

# Configuration
SKILL_NAME="my-skill"
OWNER="my-username"
REPO_DIR="/tmp/repo-temp"

echo "=== Step 1: Verify local skill ==="
if [ ! -f "$HOME/.claude/skills/$SKILL_NAME/SKILL.md" ]; then
    echo "✗ Skill not found"
    exit 1
fi
echo "✓ Skill verified"

echo "=== Step 2: Create repository structure ==="
rm -rf $REPO_DIR
mkdir -p $REPO_DIR/$SKILL_NAME
cp -r ~/.claude/skills/$SKILL_NAME/* $REPO_DIR/$SKILL_NAME/
echo "✓ Structure created"

echo "=== Step 3: Generate README.md ==="
cat > $REPO_DIR/README.md << 'ENDOFSCRIPT'
# My Skill

Skill description...

Installation:
  git clone https://github.com/OWNER/SKILL_NAME.git
  cp -r SKILL_NAME/SKILL_NAME ~/.claude/skills/

Usage: trigger words here
ENDOFSCRIPT
echo "✓ README created"

echo "=== Step 4: Push to GitHub ==="
cd $REPO_DIR
git init
git add .
git commit -m "Initial commit"
gh repo create $SKILL_NAME --public --source=. --push
echo "✓ Pushed"

echo "=== Step 5: Verify ==="
gh repo view $OWNER/$SKILL_NAME

echo "=== Step 6: Cleanup ==="
rm -rf $REPO_DIR
cd ~/.claude/skills/$SKILL_NAME
rm -rf .git 2>/dev/null
echo "✓ Complete"
```
