# Git & GitHub Terminal Handbook
## Commands, Operations, Troubleshooting and Recovery

**Category:** Software Development / Version Control  
**Platform:** Windows PowerShell, Git Bash, VS Code Terminal  
**Purpose:** Practical Git and GitHub command reference.

---

# 1. Git Fundamentals

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

GitHub is a cloud-based platform for hosting Git repositories and collaborating with other developers.

### Important terminology

| Term | Meaning |
|---|---|
| Repository | Project tracked by Git |
| Commit | Snapshot of project changes |
| Branch | Independent development line |
| Main | Primary project branch |
| Origin | Default remote repository name |
| HEAD | Reference to current checkout |
| Staging | Preparing changes for a commit |
| Merge | Combining branch histories |
| Rebase | Reapplying commits onto another base |
| Clone | Copying a remote repository locally |
| Fetch | Downloading remote information |
| Pull | Fetching and integrating remote changes |
| Push | Uploading local commits |
| Stash | Temporarily storing uncommitted changes |
| Fork | Personal copy of another GitHub repository |
| Pull Request | Proposal to merge changes |

---

# 2. Initial Git Configuration

Configure your Git identity:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Check configuration:

```powershell
git config --list
```

Check individual settings:

```powershell
git config user.name
git config user.email
```

Set the default branch name:

```powershell
git config --global init.defaultBranch main
```

Set VS Code as the default Git editor:

```powershell
git config --global core.editor "code --wait"
```

Enable colored terminal output:

```powershell
git config --global color.ui auto
```

---

# 3. Repository Creation and Initialization

Initialize Git in an existing project:

```powershell
git init
```

Initialize with a specific branch:

```powershell
git init -b main
```

Check repository status:

```powershell
git status
```

Find the repository root:

```powershell
git rev-parse --show-toplevel
```

Check Git version:

```powershell
git --version
```

---

# 4. Connecting a Local Repository to GitHub

Add a GitHub remote:

```powershell
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

View configured remotes:

```powershell
git remote -v
```

Change the remote URL:

```powershell
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

Remove a remote:

```powershell
git remote remove origin
```

Rename a remote:

```powershell
git remote rename origin upstream
```

---

# 5. Cloning Repositories

Clone a repository:

```powershell
git clone https://github.com/USERNAME/REPOSITORY.git
```

Clone into a custom directory:

```powershell
git clone https://github.com/USERNAME/REPOSITORY.git project-folder
```

Clone a specific branch:

```powershell
git clone -b development https://github.com/USERNAME/REPOSITORY.git
```

Clone only the latest commit history:

```powershell
git clone --depth 1 https://github.com/USERNAME/REPOSITORY.git
```

---

# 6. Basic Git Workflow

The standard development cycle:

```text
Modify Files
     |
     v
git status
     |
     v
git add
     |
     v
git commit
     |
     v
git push
     |
     v
GitHub Repository
```

Check changes:

```powershell
git status
```

Stage one file:

```powershell
git add filename.py
```

Stage multiple files:

```powershell
git add file1.py file2.py
```

Stage everything:

```powershell
git add .
```

Commit staged changes:

```powershell
git commit -m "Add new feature"
```

Commit all tracked modifications:

```powershell
git commit -am "Update existing files"
```

Note: `-am` does not include untracked files.

Push to GitHub:

```powershell
git push origin main
```

---

# 7. Git Status and Difference Commands

Check working directory status:

```powershell
git status
```

Short status:

```powershell
git status --short
```

View unstaged changes:

```powershell
git diff
```

View staged changes:

```powershell
git diff --staged
```

Compare two branches:

```powershell
git diff main development
```

Compare two commits:

```powershell
git diff commit1 commit2
```

View changed filenames:

```powershell
git diff --name-only
```

View change statistics:

```powershell
git diff --stat
```

---

# 8. Commit Management

Create a commit:

```powershell
git commit -m "Commit message"
```

Modify the previous commit:

```powershell
git commit --amend
```

Amend without changing the commit message:

```powershell
git commit --amend --no-edit
```

View commit history:

```powershell
git log
```

Compact history:

```powershell
git log --oneline
```

Graphical commit history:

```powershell
git log --oneline --graph --decorate --all
```

Show the latest commit:

```powershell
git show HEAD
```

Show a specific commit:

```powershell
git show COMMIT_ID
```

---

# 9. Branch Management

Create a branch:

```powershell
git branch feature-name
```

Switch branches:

```powershell
git switch feature-name
```

Create and switch simultaneously:

```powershell
git switch -c feature-name
```

List local branches:

```powershell
git branch
```

List all branches:

```powershell
git branch -a
```

Rename the current branch:

```powershell
git branch -m new-branch-name
```

Delete a merged branch:

```powershell
git branch -d feature-name
```

Force-delete a branch:

```powershell
git branch -D feature-name
```

Push a new branch:

```powershell
git push -u origin feature-name
```

Delete a remote branch:

```powershell
git push origin --delete feature-name
```

---

# 10. Fetch, Pull and Push Operations

### Fetch

Download remote information without modifying your current branch:

```powershell
git fetch origin
```

Fetch all remotes:

```powershell
git fetch --all
```

Fetch and remove deleted remote-tracking branches:

```powershell
git fetch --all --prune
```

### Pull

Pull the latest changes:

```powershell
git pull origin main
```

Pull using rebase:

```powershell
git pull --rebase origin main
```

### Push

Push commits:

```powershell
git push origin main
```

Set upstream tracking:

```powershell
git push -u origin main
```

Push all local branches:

```powershell
git push --all origin
```

---

# 11. Merge and Rebase

### Merge

Switch to the destination branch:

```powershell
git switch main
```

Merge another branch:

```powershell
git merge feature-name
```

Abort an ongoing merge:

```powershell
git merge --abort
```

### Rebase

Rebase the current branch:

```powershell
git rebase main
```

Rebase onto the remote main branch:

```powershell
git fetch origin
git rebase origin/main
```

Continue after resolving conflicts:

```powershell
git add .
git rebase --continue
```

Abort a rebase:

```powershell
git rebase --abort
```

**Important:** Avoid rebasing commits that other collaborators already depend on unless the team has agreed to it.

---

# 12. Git Stash Management

Temporarily save working changes:

```powershell
git stash
```

Save untracked files too:

```powershell
git stash -u
```

Add a stash description:

```powershell
git stash push -u -m "Backup before synchronization"
```

List stashes:

```powershell
git stash list
```

Restore the latest stash:

```powershell
git stash apply
```

Restore and remove the latest stash:

```powershell
git stash pop
```

Restore a specific stash:

```powershell
git stash apply stash@{0}
```

Delete a stash:

```powershell
git stash drop stash@{0}
```

Delete all stashes:

```powershell
git stash clear
```

Warning: `git stash clear` permanently removes all stash entries.

---

# 13. Undo and Recovery Operations

### Restore unstaged modifications

```powershell
git restore filename.py
```

Restore all unstaged modifications:

```powershell
git restore .
```

Warning: This discards unstaged changes.

### Unstage a file

```powershell
git restore --staged filename.py
```

### Undo the latest commit but retain changes

```powershell
git reset --soft HEAD~1
```

### Undo the latest commit and unstage changes

```powershell
git reset HEAD~1
```

### Completely discard the latest commit and working changes

```powershell
git reset --hard HEAD~1
```

Warning: This can permanently destroy uncommitted work.

### Revert an existing commit safely

```powershell
git revert COMMIT_ID
```

### Recover using reflog

```powershell
git reflog
```

Recover a previous commit:

```powershell
git reset --hard COMMIT_ID
```

Use this only after identifying the correct commit and protecting current work.

---

# 14. Git Merge Conflict Resolution

Conflicts occur when Git cannot automatically combine changes.

Check conflicting files:

```powershell
git status
```

Open the conflicting file and locate:

```text
<<<<<<< HEAD
Your changes
=======
Incoming changes
>>>>>>> branch-name
```

Choose the required content and remove the conflict markers.

For a merge:

```powershell
git add .
git commit
```

For a rebase:

```powershell
git add .
git rebase --continue
```

Abort a merge:

```powershell
git merge --abort
```

Abort a rebase:

```powershell
git rebase --abort
```

---

# 15. Common Git and GitHub Errors

## Error 1: Repository not found

```text
remote: Repository not found.
fatal: repository not found
```

Possible causes:
- Incorrect repository URL.
- Repository does not exist.
- Missing permission.
- Authentication problem.

Check:

```powershell
git remote -v
```

Correct the URL:

```powershell
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

## Error 2: Failed to push because remote contains work

```text
! [rejected] main -> main (fetch first)
```

Solution:

```powershell
git fetch origin
git pull --rebase origin main
git push origin main
```

Resolve any conflicts before pushing.

## Error 3: Branches have diverged

```text
Your branch and 'origin/main' have diverged.
```

Inspect:

```powershell
git log --oneline --graph --decorate --all
```

Protect working changes:

```powershell
git stash push -u -m "Backup before synchronization"
```

Synchronize:

```powershell
git fetch origin
git rebase origin/main
```

Restore:

```powershell
git stash pop
```

Push:

```powershell
git push origin main
```

## Error 4: Nothing to commit

```text
nothing to commit, working tree clean
```

Possible explanation:
- No files have changed.
- Changes were already committed.
- Changes are ignored by `.gitignore`.

Check:

```powershell
git status
git status --ignored
```

## Error 5: Pathspec did not match

```text
error: pathspec 'filename' did not match any file(s)
```

Possible causes:
- Incorrect filename.
- Wrong working directory.
- File does not exist.

Check:

```powershell
Get-ChildItem -Force
```

## Error 6: Git restore requires a path

```text
fatal: you must specify path(s) to restore
```

Correct usage:

```powershell
git restore filename.py
```

## Error 7: Untracked files

```text
Untracked files:
    newfile.py
```

Stage:

```powershell
git add newfile.py
```

Or ignore the file through `.gitignore`.

## Error 8: Authentication failed

Check remote:

```powershell
git remote -v
```

For HTTPS authentication, use Git Credential Manager or an appropriately configured personal access token.

Never put your token directly into a Git remote URL or commit it to a repository.

## Error 9: Large file rejected

```text
remote: error: File exceeds GitHub's file size limit.
```

Possible solutions:
- Remove unnecessary large files from Git tracking.
- Add generated files to `.gitignore`.
- Use Git LFS for suitable large files.
- Remove oversized files from the relevant commit history if already committed.

---

# 16. .gitignore Configuration

A `.gitignore` file prevents selected files and folders from being tracked.

Example for Python and machine learning:

```gitignore
# Python cache
__pycache__/
*.py[cod]

# Virtual environments
venv/
.venv/
env/

# Jupyter checkpoints
.ipynb_checkpoints/

# Environment variables
.env
.env.*

# IDE
.vscode/
.idea/

# Operating system
.DS_Store
Thumbs.db
desktop.ini

# Logs
*.log

# Build directories
build/
dist/

# Temporary files
*.tmp
*.bak
```

Check ignored files:

```powershell
git status --ignored
```

Remove a tracked file from Git without deleting it locally:

```powershell
git rm --cached filename
```

Remove a tracked directory from Git without deleting its local contents:

```powershell
git rm -r --cached foldername
```

After modifying `.gitignore`:

```powershell
git add .gitignore
git commit -m "Update gitignore rules"
```

---

# 17. GitHub Collaboration Operations

### Fork workflow

1. Fork the repository on GitHub.
2. Clone your fork.
3. Create a feature branch.
4. Make changes.
5. Commit changes.
6. Push your branch.
7. Open a Pull Request.

### Add upstream repository

```powershell
git remote add upstream https://github.com/ORIGINAL-OWNER/REPOSITORY.git
```

Check remotes:

```powershell
git remote -v
```

Fetch upstream changes:

```powershell
git fetch upstream
```

Update local main:

```powershell
git switch main
git merge upstream/main
```

Push updated main to your fork:

```powershell
git push origin main
```

---

# 18. Git Tags and Releases

Create a tag:

```powershell
git tag v1.0.0
```

Create an annotated tag:

```powershell
git tag -a v1.0.0 -m "First stable release"
```

List tags:

```powershell
git tag
```

Push a tag:

```powershell
git push origin v1.0.0
```

Push all tags:

```powershell
git push origin --tags
```

Delete a local tag:

```powershell
git tag -d v1.0.0
```

Delete a remote tag:

```powershell
git push origin --delete v1.0.0
```

---

# 19. Git Repository Diagnostics

Check repository configuration:

```powershell
git config --list --show-origin
```

Check current branch:

```powershell
git branch --show-current
```

Check remote tracking:

```powershell
git branch -vv
```

Check remote information:

```powershell
git remote show origin
```

Check the current commit:

```powershell
git rev-parse HEAD
```

Check untracked files:

```powershell
git ls-files --others --exclude-standard
```

Check tracked files:

```powershell
git ls-files
```

Check repository size:

```powershell
git count-objects -vH
```

---

# 20. Useful PowerShell Commands for Git Users

| Command | Operation |
|---|---|
| `Get-Location` | Show current directory |
| `Get-ChildItem` | List files and folders |
| `Get-ChildItem -Force` | Show hidden files |
| `Set-Location folder` | Change directory |
| `New-Item -ItemType Directory name` | Create directory |
| `New-Item filename.md -ItemType File` | Create file |
| `Remove-Item filename` | Delete file |
| `Copy-Item source destination` | Copy files |
| `Move-Item source destination` | Move files |
| `Clear-Host` | Clear terminal |
| `Get-Command git` | Locate Git executable |
| `where.exe git` | Find Git installation |

---

# 21. Recommended Daily Git Workflow

For an individual developer:

```powershell
# 1. Check current branch
git branch --show-current

# 2. Check repository status
git status

# 3. Get remote updates
git fetch origin

# 4. Synchronize with remote
git pull --rebase origin main

# 5. Make project modifications

# 6. Review changes
git diff

# 7. Stage changes
git add .

# 8. Commit
git commit -m "Describe your changes"

# 9. Push
git push origin main
```

For collaborative development, use feature branches and Pull Requests rather than committing directly to main.

---

# 22. Important Git Safety Rules

1. Never use `git reset --hard` without understanding what will be lost.
2. Never use `git clean -fd` without checking untracked files first.
3. Always inspect `git status` before committing.
4. Never commit passwords, API keys or private credentials.
5. Use `.gitignore` for virtual environments, caches and generated files.
6. Use meaningful commit messages.
7. Fetch remote updates before synchronizing.
8. Create backups before complex rebases or history modifications.
9. Avoid force-pushing to shared branches.
10. Use `git revert` when undoing already-published commits is safer than rewriting history.

---

# 23. Quick Reference: Essential Commands

| Requirement | Command |
|---|---|
| Initialize repository | `git init` |
| Clone repository | `git clone URL` |
| Check status | `git status` |
| Stage changes | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| Pull | `git pull` |
| Fetch | `git fetch` |
| List branches | `git branch -a` |
| Create branch | `git switch -c branch` |
| Switch branch | `git switch branch` |
| Merge | `git merge branch` |
| Rebase | `git rebase main` |
| Stash | `git stash -u` |
| Restore stash | `git stash pop` |
| View history | `git log --oneline` |
| Undo unstaged changes | `git restore file` |
| Unstage changes | `git restore --staged file` |
| Revert commit | `git revert COMMIT_ID` |
| Inspect history recovery | `git reflog` |
| View remotes | `git remote -v` |

---

## Final Learning Objective

The goal is not simply to memorize Git commands.

A developer should understand:

- How Git tracks changes.
- How local and remote repositories synchronize.
- How branches isolate development.
- How commits preserve project history.
- How merge and rebase differ.
- How to diagnose conflicts.
- How to recover lost or accidentally modified work.
- How to collaborate through GitHub.

**Remember:** Git is not just a backup tool. It is a system for managing the evolution of software projects.
