# Git Commands — Complete Reference Guide

A comprehensive guide to all essential Git commands, organized by category.

---

## Table of Contents

1. [Setup & Configuration](#1-setup--configuration)
2. [Creating Repositories](#2-creating-repositories)
3. [Basic Snapshotting](#3-basic-snapshotting)
4. [Branching & Merging](#4-branching--merging)
5. [Sharing & Updating (Remotes)](#5-sharing--updating-remotes)
6. [Inspection & Comparison](#6-inspection--comparison)
7. [Undoing Changes](#7-undoing-changes)
8. [Stashing](#8-stashing)
9. [Tagging](#9-tagging)
10. [Rebasing](#10-rebasing)
11. [Cherry-Pick](#11-cherry-pick)
12. [Submodules](#12-submodules)
13. [Advanced & Miscellaneous](#13-advanced--miscellaneous)
14. [Git Aliases (Shortcuts)](#14-git-aliases-shortcuts)
15. [.gitignore Patterns](#15-gitignore-patterns)

---

## 1. Setup & Configuration

### `git config`

Set configuration values for Git.

```bash
# Set your name (global)
git config --global user.name "Your Name"

# Set your email (global)
git config --global user.email "you@example.com"

# Set default branch name
git config --global init.defaultBranch main

# Set default editor
git config --global core.editor "code --wait"

# Enable colored output
git config --global color.ui auto

# List all configuration
git config --list

# List global configuration only
git config --global --list

# Show a specific config value
git config user.name

# Set config for current repository only (local)
git config user.name "Project-Specific Name"

# Unset a config value
git config --global --unset user.name

# Edit global config file directly
git config --global --edit
```

**Scope levels:**
| Scope | Flag | File Location |
|-------|------|---------------|
| System | `--system` | `/etc/gitconfig` |
| Global | `--global` | `~/.gitconfig` |
| Local | `--local` | `.git/config` (in repo) |

---

## 2. Creating Repositories

### `git init`

Create a new local Git repository.

```bash
# Initialize in current directory
git init

# Initialize in a new directory
git init my-project

# Initialize with a specific default branch name
git init --initial-branch=main

# Initialize a bare repository (for servers)
git init --bare my-project.git
```

### `git clone`

Clone (download) a repository from a remote source.

```bash
# Clone a repository
git clone https://github.com/user/repo.git

# Clone into a specific directory
git clone https://github.com/user/repo.git my-folder

# Clone a specific branch
git clone --branch develop https://github.com/user/repo.git

# Shallow clone (only latest commit — faster)
git clone --depth 1 https://github.com/user/repo.git

# Clone with SSH
git clone git@github.com:user/repo.git

# Clone including all submodules
git clone --recurse-submodules https://github.com/user/repo.git
```

---

## 3. Basic Snapshotting

### `git status`

Show the working tree status.

```bash
# Full status
git status

# Short/compact status
git status -s
git status --short

# Show branch info in short format
git status -sb
```

**Status codes (short format):**
| Code | Meaning |
|------|---------|
| `M` | Modified |
| `A` | Added (staged) |
| `D` | Deleted |
| `R` | Renamed |
| `C` | Copied |
| `U` | Unmerged (conflict) |
| `??` | Untracked |

### `git add`

Add file contents to the staging area (index).

```bash
# Add a specific file
git add filename.txt

# Add multiple files
git add file1.txt file2.txt file3.txt

# Add all files in a directory
git add src/

# Add all changes (new, modified, deleted)
git add -A
git add --all

# Add all changes in current directory
git add .

# Add only modified and deleted files (not new)
git add -u

# Interactive staging (choose hunks)
git add -p
git add --patch

# Add files matching a pattern
git add *.js
git add src/**/*.tsx
```

### `git commit`

Record changes to the repository.

```bash
# Commit with a message
git commit -m "Add new feature"

# Commit with multi-line message
git commit -m "Title" -m "Detailed description"

# Add all tracked changes and commit (skip git add)
git commit -am "Fix bug in login"

# Amend the last commit (change message or add files)
git commit --amend -m "Updated commit message"

# Amend without changing the message
git commit --amend --no-edit

# Commit with a specific author
git commit --author="Name <email@example.com>" -m "Message"

# Create an empty commit (useful for triggering CI)
git commit --allow-empty -m "Trigger build"

# Sign a commit with GPG
git commit -S -m "Signed commit"
```

### `git rm`

Remove files from the working tree and staging area.

```bash
# Remove a file (deletes from disk and stages removal)
git rm filename.txt

# Remove from Git tracking but keep on disk
git rm --cached filename.txt

# Remove a directory recursively
git rm -r directory/

# Force removal of modified file
git rm -f filename.txt
```

### `git mv`

Move or rename a file.

```bash
# Rename a file
git mv old-name.txt new-name.txt

# Move a file to a directory
git mv file.txt src/file.txt
```

---

## 4. Branching & Merging

### `git branch`

List, create, or delete branches.

```bash
# List local branches
git branch

# List all branches (local + remote)
git branch -a

# List remote branches only
git branch -r

# Create a new branch
git branch feature-login

# Create a branch from a specific commit
git branch feature-login abc1234

# Delete a branch (safe — only if merged)
git branch -d feature-login

# Force delete a branch (even if not merged)
git branch -D feature-login

# Rename current branch
git branch -m new-name

# Rename a specific branch
git branch -m old-name new-name

# Show last commit on each branch
git branch -v

# Show branches merged into current branch
git branch --merged

# Show branches NOT merged into current branch
git branch --no-merged

# Set upstream tracking branch
git branch --set-upstream-to=origin/main main

# Delete a remote branch
git push origin --delete feature-login
```

### `git checkout`

Switch branches or restore working tree files.

```bash
# Switch to a branch
git checkout main

# Create and switch to a new branch
git checkout -b feature-login

# Switch to previous branch
git checkout -

# Restore a file from last commit (discard changes)
git checkout -- filename.txt

# Checkout a specific commit (detached HEAD)
git checkout abc1234

# Checkout a file from another branch
git checkout main -- src/file.txt

# Checkout a remote branch
git checkout -b feature origin/feature
```

### `git switch` (modern alternative to checkout)

```bash
# Switch to a branch
git switch main

# Create and switch to a new branch
git switch -c feature-login

# Switch to previous branch
git switch -

# Create branch from a specific point
git switch -c feature-login origin/main
```

### `git restore` (modern alternative to checkout for files)

```bash
# Discard changes in working directory
git restore filename.txt

# Unstage a file (remove from staging area)
git restore --staged filename.txt

# Restore file from a specific commit
git restore --source=abc1234 filename.txt

# Restore all files
git restore .
```

### `git merge`

Join two or more development histories together.

```bash
# Merge a branch into current branch
git merge feature-login

# Merge with a commit message
git merge feature-login -m "Merge feature-login into main"

# Merge without fast-forward (always create merge commit)
git merge --no-ff feature-login

# Fast-forward only (fail if not possible)
git merge --ff-only feature-login

# Abort a merge in progress
git merge --abort

# Continue merge after resolving conflicts
git merge --continue

# Squash merge (combine all commits into one)
git merge --squash feature-login
```

---

## 5. Sharing & Updating (Remotes)

### `git remote`

Manage remote repository connections.

```bash
# List remotes
git remote

# List remotes with URLs
git remote -v

# Add a new remote
git remote add origin https://github.com/user/repo.git

# Add a second remote
git remote add upstream https://github.com/original/repo.git

# Remove a remote
git remote remove origin

# Rename a remote
git remote rename origin old-origin

# Change remote URL
git remote set-url origin https://github.com/user/new-repo.git

# Show detailed info about a remote
git remote show origin
```

### `git fetch`

Download objects and refs from a remote.

```bash
# Fetch from default remote (origin)
git fetch

# Fetch from a specific remote
git fetch origin

# Fetch a specific branch
git fetch origin main

# Fetch all remotes
git fetch --all

# Fetch and prune deleted remote branches
git fetch --prune
git fetch -p

# Fetch tags
git fetch --tags
```

### `git pull`

Fetch and integrate changes from a remote.

```bash
# Pull from tracked remote branch
git pull

# Pull from specific remote and branch
git pull origin main

# Pull with rebase instead of merge
git pull --rebase

# Pull with rebase (short form)
git pull -r

# Pull and auto-stash local changes
git pull --autostash

# Pull only if fast-forward is possible
git pull --ff-only
```

### `git push`

Upload local changes to a remote.

```bash
# Push to tracked remote branch
git push

# Push to specific remote and branch
git push origin main

# Push and set upstream tracking
git push -u origin main
git push --set-upstream origin main

# Push all branches
git push --all

# Push tags
git push --tags

# Push a specific tag
git push origin v1.0.0

# Force push (⚠️ dangerous — overwrites remote)
git push --force
git push -f

# Force push with safety (won't overwrite others' work)
git push --force-with-lease

# Delete a remote branch
git push origin --delete feature-login

# Push to a different remote branch name
git push origin local-branch:remote-branch
```

---

## 6. Inspection & Comparison

### `git log`

Show commit history.

```bash
# Show commit log
git log

# One-line format
git log --oneline

# Show last N commits
git log -5

# Show log with graph
git log --graph

# Pretty graph with branches
git log --oneline --graph --all --decorate

# Show log for a specific file
git log -- filename.txt

# Show log with diff (patch)
git log -p

# Show log with stats (files changed)
git log --stat

# Show commits by author
git log --author="John"

# Show commits since a date
git log --since="2024-01-01"
git log --after="2 weeks ago"

# Show commits until a date
git log --until="2024-12-31"
git log --before="yesterday"

# Search commit messages
git log --grep="fix bug"

# Show commits that changed a specific function
git log -S "functionName"

# Custom format
git log --pretty=format:"%h - %an, %ar : %s"

# Show merge commits only
git log --merges

# Show non-merge commits only
git log --no-merges

# Show commits between two branches
git log main..feature-login
```

**Format placeholders:**
| Placeholder | Description |
|-------------|-------------|
| `%H` | Full commit hash |
| `%h` | Short commit hash |
| `%an` | Author name |
| `%ae` | Author email |
| `%ar` | Author date (relative) |
| `%ad` | Author date |
| `%s` | Subject (commit message) |
| `%b` | Body |

### `git diff`

Show changes between commits, working tree, etc.

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged
git diff --cached

# Show all changes (staged + unstaged)
git diff HEAD

# Diff between two branches
git diff main..feature-login

# Diff between two commits
git diff abc1234 def5678

# Diff for a specific file
git diff filename.txt

# Show only file names that changed
git diff --name-only

# Show file names with status
git diff --name-status

# Show word-level diff
git diff --word-diff

# Show stat summary
git diff --stat

# Diff between working tree and a specific commit
git diff abc1234

# Ignore whitespace changes
git diff -w
git diff --ignore-all-space
```

### `git show`

Show information about a Git object.

```bash
# Show the last commit
git show

# Show a specific commit
git show abc1234

# Show a file from a specific commit
git show abc1234:src/file.txt

# Show a tag
git show v1.0.0

# Show only the commit message
git show --stat abc1234

# Show changes in a specific file from a commit
git show abc1234 -- filename.txt
```

### `git blame`

Show who last modified each line of a file.

```bash
# Show blame for a file
git blame filename.txt

# Show blame for specific lines
git blame -L 10,20 filename.txt

# Show blame with email
git blame -e filename.txt

# Ignore whitespace changes
git blame -w filename.txt
```

### `git shortlog`

Summarize git log output.

```bash
# Show commits grouped by author
git shortlog

# Show commit count by author
git shortlog -s -n

# Show for all branches
git shortlog --all
```

---

## 7. Undoing Changes

### `git reset`

Reset current HEAD to a specified state.

```bash
# Unstage a file (keep changes in working directory)
git reset filename.txt
git reset HEAD filename.txt

# Soft reset — move HEAD, keep staging and working directory
git reset --soft HEAD~1

# Mixed reset (default) — move HEAD, reset staging, keep working directory
git reset HEAD~1
git reset --mixed HEAD~1

# Hard reset — move HEAD, reset staging AND working directory (⚠️ destructive)
git reset --hard HEAD~1

# Reset to a specific commit
git reset --hard abc1234

# Reset to match remote branch
git reset --hard origin/main

# Unstage all files
git reset
```

**Reset modes comparison:**
| Mode | HEAD | Staging | Working Dir |
|------|------|---------|-------------|
| `--soft` | ✅ Moves | ❌ Unchanged | ❌ Unchanged |
| `--mixed` | ✅ Moves | ✅ Reset | ❌ Unchanged |
| `--hard` | ✅ Moves | ✅ Reset | ✅ Reset |

### `git revert`

Create a new commit that undoes a previous commit.

```bash
# Revert the last commit
git revert HEAD

# Revert a specific commit
git revert abc1234

# Revert without auto-committing
git revert --no-commit abc1234

# Revert a merge commit
git revert -m 1 abc1234

# Abort a revert in progress
git revert --abort
```

### `git clean`

Remove untracked files from the working tree.

```bash
# Show what would be removed (dry run)
git clean -n

# Remove untracked files
git clean -f

# Remove untracked files and directories
git clean -fd

# Remove ignored files too
git clean -fx

# Interactive clean
git clean -i
```

---

## 8. Stashing

### `git stash`

Temporarily save uncommitted changes.

```bash
# Stash current changes
git stash

# Stash with a message
git stash save "work in progress on login"
git stash push -m "work in progress on login"

# Stash including untracked files
git stash -u
git stash --include-untracked

# Stash including ignored files
git stash -a
git stash --all

# Stash specific files
git stash push -m "message" src/file1.txt src/file2.txt

# List all stashes
git stash list

# Apply the latest stash (keep in stash list)
git stash apply

# Apply a specific stash
git stash apply stash@{2}

# Apply and remove from stash list
git stash pop

# Pop a specific stash
git stash pop stash@{2}

# Show stash contents
git stash show

# Show stash diff
git stash show -p

# Drop a specific stash
git stash drop stash@{1}

# Clear all stashes
git stash clear

# Create a branch from a stash
git stash branch new-branch stash@{0}
```

---

## 9. Tagging

### `git tag`

Create, list, delete, or verify tags.

```bash
# List all tags
git tag

# List tags matching a pattern
git tag -l "v1.*"

# Create a lightweight tag
git tag v1.0.0

# Create an annotated tag (recommended)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag a specific commit
git tag -a v1.0.0 abc1234 -m "Release version 1.0.0"

# Show tag details
git show v1.0.0

# Delete a local tag
git tag -d v1.0.0

# Delete a remote tag
git push origin --delete v1.0.0

# Push a specific tag to remote
git push origin v1.0.0

# Push all tags to remote
git push origin --tags

# Checkout a tag (detached HEAD)
git checkout v1.0.0
```

---

## 10. Rebasing

### `git rebase`

Reapply commits on top of another base.

```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase (edit, squash, reorder commits)
git rebase -i HEAD~3

# Interactive rebase onto a branch
git rebase -i main

# Continue rebase after resolving conflicts
git rebase --continue

# Skip a conflicting commit
git rebase --skip

# Abort a rebase in progress
git rebase --abort

# Rebase and auto-squash fixup commits
git rebase -i --autosquash main

# Rebase preserving merge commits
git rebase --rebase-merges main
```

**Interactive rebase commands:**
| Command | Short | Description |
|---------|-------|-------------|
| `pick` | `p` | Use commit as-is |
| `reword` | `r` | Edit commit message |
| `edit` | `e` | Stop to amend commit |
| `squash` | `s` | Meld into previous commit |
| `fixup` | `f` | Like squash, discard message |
| `drop` | `d` | Remove commit |
| `exec` | `x` | Run a shell command |

---

## 11. Cherry-Pick

### `git cherry-pick`

Apply specific commits from another branch.

```bash
# Cherry-pick a single commit
git cherry-pick abc1234

# Cherry-pick multiple commits
git cherry-pick abc1234 def5678

# Cherry-pick without committing
git cherry-pick --no-commit abc1234

# Cherry-pick a range of commits
git cherry-pick abc1234..def5678

# Continue after resolving conflicts
git cherry-pick --continue

# Abort cherry-pick
git cherry-pick --abort
```

---

## 12. Submodules

### `git submodule`

Manage repositories inside repositories.

```bash
# Add a submodule
git submodule add https://github.com/user/lib.git libs/lib

# Initialize submodules after cloning
git submodule init

# Update submodules to latest
git submodule update

# Initialize and update in one step
git submodule update --init

# Update recursively (nested submodules)
git submodule update --init --recursive

# Show submodule status
git submodule status

# Remove a submodule
git submodule deinit libs/lib
git rm libs/lib
```

---

## 13. Advanced & Miscellaneous

### `git bisect`

Use binary search to find the commit that introduced a bug.

```bash
# Start bisecting
git bisect start

# Mark current commit as bad
git bisect bad

# Mark a known good commit
git bisect good abc1234

# After testing, mark as good or bad
git bisect good
git bisect bad

# End bisecting
git bisect reset

# Automated bisect with a test script
git bisect run npm test
```

### `git reflog`

Show a log of all reference updates (safety net).

```bash
# Show reflog
git reflog

# Show reflog for a specific branch
git reflog show main

# Recover a deleted branch using reflog
git reflog
git checkout -b recovered-branch abc1234
```

### `git worktree`

Manage multiple working trees.

```bash
# Add a new worktree
git worktree add ../feature-branch feature-login

# List worktrees
git worktree list

# Remove a worktree
git worktree remove ../feature-branch

# Prune stale worktree info
git worktree prune
```

### `git archive`

Create an archive of files from a named tree.

```bash
# Create a zip archive of HEAD
git archive --format=zip HEAD > project.zip

# Create a tar.gz archive
git archive --format=tar.gz HEAD > project.tar.gz

# Archive a specific branch
git archive --format=zip main > main.zip

# Archive a subdirectory
git archive HEAD src/ > src-only.zip
```

### `git gc`

Cleanup and optimize the repository.

```bash
# Run garbage collection
git gc

# Aggressive optimization
git gc --aggressive

# Prune unreachable objects
git gc --prune=now
```

### `git fsck`

Verify the integrity of the repository.

```bash
# Check repository integrity
git fsck

# Check for dangling objects
git fsck --full
```

### `git grep`

Search for patterns in tracked files.

```bash
# Search for a string
git grep "TODO"

# Search with line numbers
git grep -n "TODO"

# Search in a specific commit
git grep "TODO" abc1234

# Count matches per file
git grep -c "TODO"

# Search only in specific file types
git grep "TODO" -- "*.ts"
```

---

## 14. Git Aliases (Shortcuts)

Set up shortcuts for common commands:

```bash
# Common aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.amend "commit --amend --no-edit"
git config --global alias.undo "reset --soft HEAD~1"
```

After setting aliases:
```bash
git co main          # instead of: git checkout main
git br               # instead of: git branch
git ci -m "message"  # instead of: git commit -m "message"
git st               # instead of: git status
git lg               # pretty log graph
git undo             # undo last commit (keep changes)
```

---

## 15. .gitignore Patterns

Common patterns for the `.gitignore` file:

```gitignore
# Dependencies
node_modules/
vendor/

# Build output
dist/
build/
.next/
out/

# Environment files
.env
.env.local
.env.*.local

# OS files
.DS_Store
Thumbs.db

# IDE files
.vscode/
.idea/
*.swp
*.swo

# Logs
*.log
npm-debug.log*

# Coverage
coverage/

# Compiled files
*.js.map
*.d.ts

# Specific file
secret-config.json

# All files with extension
*.tmp

# Negate (don't ignore)
!important.log
```

---

## Quick Reference Cheat Sheet

| Task | Command |
|------|---------|
| Initialize repo | `git init` |
| Clone repo | `git clone <url>` |
| Check status | `git status` |
| Stage files | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| Pull | `git pull` |
| Create branch | `git switch -c branch-name` |
| Switch branch | `git switch branch-name` |
| Merge branch | `git merge branch-name` |
| View history | `git log --oneline` |
| Undo last commit | `git reset --soft HEAD~1` |
| Discard changes | `git restore filename` |
| Stash changes | `git stash` |
| Apply stash | `git stash pop` |
| Create tag | `git tag -a v1.0 -m "Release"` |

---

## Common Workflows

### Feature Branch Workflow

```bash
# 1. Create feature branch
git switch -c feature/new-login

# 2. Make changes and commit
git add .
git commit -m "Add login form"

# 3. Push feature branch
git push -u origin feature/new-login

# 4. Create Pull Request on GitHub

# 5. After PR is merged, clean up
git switch main
git pull
git branch -d feature/new-login
```

### Fixing a Mistake (Undo Last Commit)

```bash
# Keep changes staged
git reset --soft HEAD~1

# Keep changes unstaged
git reset HEAD~1

# Discard changes completely (⚠️ destructive)
git reset --hard HEAD~1
```

### Syncing a Fork

```bash
# Add upstream remote (one time)
git remote add upstream https://github.com/original/repo.git

# Sync
git fetch upstream
git switch main
git merge upstream/main
git push
```

---

*Generated for quick reference. For full documentation, visit [git-scm.com/docs](https://git-scm.com/docs)*
