# 🚀 Git Command Reference

A modern, practical guide to essential Git commands — for real-world development.  
All commands are run from a terminal (`bash`, `zsh`, or `cmd`).

---

## 1️⃣ Creating a Branch from `master`
```bash
# Make sure you're on master and up-to-date
git checkout master
git pull origin master

# Create a new branch from master
git checkout -b feature/new-feature
```

---

## 2️⃣ Creating a Branch from a Non-Master Branch
```bash
# Switch to the branch you want to branch from
git checkout develop

# Create a new branch from 'develop'
git checkout -b feature/new-feature-from-develop
```

---

## 3️⃣ Rebasing with Master Without Merging Other Branches
```bash
# Switch to your feature branch
git checkout feature/new-feature

# Fetch latest changes
git fetch origin

# Rebase your branch onto master
git rebase origin/master
```
💡 **Why rebase?** This keeps your branch history clean by placing your commits on top of master without a merge commit.

---

## 4️⃣ Creating a Merge Request (MR)
### Example: Merge to `master`
1. **Push your branch to remote**  
```bash
git push origin feature/new-feature
```
2. Open your Git hosting platform (GitHub, GitLab, Bitbucket).  
3. Create a **Merge Request / Pull Request** from your branch → `master`.  
4. Assign reviewers, add description, and submit.

---

## 5️⃣ Switching Branches
```bash
# List branches
git branch

# Switch to another branch
git checkout develop

# Create and switch in one command
git checkout -b hotfix/urgent-bug
```

---

## 6️⃣ Using `git log` (View Commit History)
```bash
# Basic log
git log

# One-line summary per commit
git log --oneline

# Graph view (branches + merges)
git log --oneline --graph --decorate --all

# Show commits for the last 2 weeks
git log --since="2 weeks ago" --oneline
```

---

## 📌 Additional Useful Git Commands

### 🔍 Check Status
```bash
git status
```
Shows which files are modified, staged, or untracked.

---

### 💾 Stage & Commit
```bash
# Stage all changes
git add .

# Commit with a message
git commit -m "Add new feature"
```

---

### ♻️ Undo Changes
```bash
# Discard local changes in a file
git checkout -- file.txt

# Unstage a file
git reset HEAD file.txt
```

---

### ⬇️ Pull Latest Changes
```bash
git pull origin master
```

---

### 🗑️ Delete a Branch
```bash
# Delete local branch
git branch -d old-branch

# Delete remote branch
git push origin --delete old-branch
```

---

### 📦 Stash Changes
```bash
# Save changes temporarily
git stash

# Apply last stash
git stash pop
```

---

## 🌐 Resources
- [Git Official Documentation](https://git-scm.com/doc)
- [Git Branching Guide](https://learngitbranching.js.org/)
- [Pro Git Book (Free)](https://git-scm.com/book/en/v2)
