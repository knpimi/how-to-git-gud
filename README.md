# How to Git Gud — Hands-On Workshop Repo

Welcome! This repository is your sandbox for practicing the full Git & GitHub workflow from the **KNPiMI "How to Git Gud"** presentation.

No coding skills are required — every task is a quick Markdown edit in the [`tasks/`](./tasks) folder.

---

## Quick Start

### 1. Log in & clone the repository
```bash
gh auth login
gh repo clone knpimi/how-to-git-gud
cd how-to-git-gud
```

### 2. Pick a sub-issue
- Open the **Issues** tab or the **Workshop Board** in the **Projects** tab.
- Choose an open, unassigned sub-issue (grouped under 3 parent issues).
- Comment on the issue or assign yourself so teammates know you're working on it.

### 3. Follow the daily Git loop
```bash
# 1. Make sure main is up to date
git switch main
git pull origin main

# 2. Create your own branch (never commit directly to main!)
git switch -c feat/my-task

# 3. Edit the target .md file inside tasks/ in your code editor

# 4. Stage, commit, and push your branch
git add .
git commit -m "feat: complete my task"
git push -u origin feat/my-task
```

### 4. Open a Pull Request & auto-close the issue
```bash
gh pr create --fill
```
In your PR description, include **`Closes #<issue-number>`** (for example, `Closes #5`) so GitHub automatically closes the issue and updates the Kanban board when your PR is merged!
