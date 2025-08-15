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
2️⃣ Creating a Branch from a Non-Master Branch
bash
Copy
Edit
# Switch to the branch you want to branch from
git checkout develop

# Create a new branch from 'develop'
git checkout -b feature/new-feature-from-develop
3️⃣ Rebasing with Master Without Merging Other Branches
bash
Copy
Edit
# Switch to your feature branch
git checkout feature/new-feature

# Fetch latest changes
git fetch origin

# Rebase your branch onto master
git rebase origin/master
💡 Why rebase? This keeps your branch history clean by placing your commits on top of master without a merge commit.

4️⃣ Creating a Merge Request (MR)
Example: Merge to master
Push your branch to remote

bash
Copy
Edit
git push origin feature/new-feature
Open your Git hosting platform (GitHub, GitLab, Bitbucket).

Create a Merge Request / Pull Request from your branch → master.

Assign reviewers, add description, and submit.

5️⃣ Switching Branches
bash
Copy
Edit
# List branches
git branch

# Switch to another branch
git checkout develop

# Create and switch in one command
git checkout -b hotfix/urgent-bug
6️⃣ Using git log (View Commit History)
bash
Copy
Edit
# Basic log
git log

# One-line summary per commit
git log --oneline

# Graph view (branches + merges)
git log --oneline --graph --decorate --all

# Show commits for the last 2 weeks
git log --since="2 weeks ago" --oneline
📌 Additional Useful Git Commands
🔍 Check Status
bash
Copy
Edit
git status
Shows which files are modified, staged, or untracked.

💾 Stage & Commit
bash
Copy
Edit
# Stage all changes
git add .

# Commit with a message
git commit -m "Add new feature"
♻️ Undo Changes
bash
Copy
Edit
# Discard local changes in a file
git checkout -- file.txt

# Unstage a file
git reset HEAD file.txt
⬇️ Pull Latest Changes
bash
Copy
Edit
git pull origin master
🗑️ Delete a Branch
bash
Copy
Edit
# Delete local branch
git branch -d old-branch

# Delete remote branch
git push origin --delete old-branch
📦 Stash Changes
bash
Copy
Edit
# Save changes temporarily
git stash

# Apply last stash
git stash pop
