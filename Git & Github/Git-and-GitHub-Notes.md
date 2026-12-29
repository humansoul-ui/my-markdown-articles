---
title: Git & GitHub — Quick Study Notes
aliases:
  - Git Notes
  - GitHub Notes
tags:
  - git
  - github
  - version-control
created: 2026-12-18
---

# Git & GitHub — Quick Study Notes

> [!abstract] What this note covers
> A compact reference to Git concepts, common collaboration workflows, GitHub features, repository files, and everyday commands. Each item has a short reminder and, where useful, a practical example.

## Table of Contents

- [[#1. File States and File Removal]]
- [[#2. Development Workflows]]
- [[#3. GitHub Features]]
- [[#4. Important Repository Files]]
- [[#5. Git Commands]]
- [[#6. Quick Command Comparisons]]
- [[#7. A Typical Git Workflow]]

---

## 1. File States and File Removal

### Untracked
A file that exists in your working directory but is not yet tracked by Git. Git knows the file is there, but it is not part of the next commit until you stage it.

```bash
git status
git add file.txt
```

### Modified
A tracked file whose contents have changed since the last commit. The changes are not necessarily staged yet.

```bash
git status
git add file.txt
```

### Deleted
A tracked file that has been deleted from your working directory. Git reports the deletion; stage it to include that deletion in the next commit.

```bash
rm file.txt
git add file.txt
# Alternatively, stage the deletion directly:
git rm file.txt
```

### Delete vs. Remove
These words can overlap in everyday language, but Git gives you a useful distinction:

- **Delete a file manually:** remove it from your working directory; Git then shows it as deleted, and you still need to stage that change.
- **`git rm file.txt`:** delete the file from your working directory **and** stage its removal from the repository.
- **`git rm --cached file.txt`:** stop tracking the file in Git, but keep the local copy on your computer. This is useful when a file was committed accidentally and should no longer be tracked.

> [!warning] Important
> `git rm --cached` does not erase the local file. Add the file to `.gitignore` as well if you do not want Git to start tracking it again.

---

## 2. Development Workflows

A **branching workflow** is a shared way for a team to organize changes, branches, reviews, and releases.

### Git Flow
A structured branching model with dedicated long-lived branches, commonly `main` and `develop`, plus supporting feature, release, and hotfix branches. It can suit projects with scheduled releases, but it introduces more branch management.

**Typical branch types:** `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`.

### GitHub Flow
A lightweight workflow: create a short-lived branch, make changes, open a pull request, review and test it, then merge it into `main`. It works well for teams that deploy frequently.

**Typical path:** `main` → feature branch → pull request → review → merge.

### Trunk-Based Development
Developers integrate small changes into one main shared branch (the **trunk**) frequently. Short-lived branches may be used, but they are merged quickly. Automated tests and feature flags can help keep the trunk stable.

**Key idea:** keep changes small and integrate them often.

> [!tip] Remember the difference
> - **Git Flow:** several branch types and a more formal release process.
> - **GitHub Flow:** short-lived branches and pull requests.
> - **Trunk-Based Development:** integrate into the main line very frequently, usually with minimal branching.

---

## 3. GitHub Features

### GitHub Pages
A GitHub service for publishing static websites directly from a repository. It is commonly used for project sites, documentation, and personal websites.

### Gist
A simple way to share small pieces of code, notes, or text. A Gist can contain one or more files and can be public or secret. A **secret Gist is not private**; anyone with its URL may be able to view it.

### GitHub Codespaces
A cloud-based development environment that lets you work on a repository in a configured editor and development container, without setting up the whole environment locally.

### GitHub Actions
GitHub's automation platform. It can run tests, build projects, lint code, publish packages, or deploy applications when something happens in a repository.

### Workflow
A workflow is an automated process defined in a YAML file, usually stored in `.github/workflows/`. It is made up of events that trigger it, jobs, and steps.

**Example location:** `.github/workflows/ci.yml`

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
```

- **Event / trigger:** what starts the workflow, such as `push` or `pull_request`.
- **Job:** a group of steps executed on a runner.
- **Step:** an individual command or reusable action.
- **Runner:** the machine/environment that executes a job.

---

## 4. Important Repository Files

### `README.md`
The main introduction to a repository. It usually explains what the project does, how to install or run it, how to use it, and how to contribute. GitHub commonly displays it on the repository homepage.

### `.gitkeep`
A naming convention used to keep an otherwise empty directory in Git. Git tracks files, not empty directories, so a placeholder file can make the folder appear in the repository. `.gitkeep` is **not** a special Git command or built-in file type.

### `.gitignore`
A text file containing patterns for files and directories that Git should ignore when they are untracked. It is commonly used for build output, temporary files, logs, dependencies, and local secrets.

**Example:**

```gitignore
# Dependencies
node_modules/

# Build output
dist/
build/

# Environment variables
.env

# Operating-system files
.DS_Store
```

> [!warning] Already-tracked files
> Adding a file to `.gitignore` does not stop Git from tracking it if it has already been committed. To untrack it while keeping the local file, use `git rm --cached <file>` and then commit the change.

---

## 5. Git Commands

> [!info] Before you start
> A **working directory** is where you edit files. The **staging area** (also called the index) holds the changes selected for the next commit. A **commit** is a saved snapshot in the repository's history.

### `git init`
Create a new, empty Git repository in the current directory. Git creates the hidden `.git` directory, where repository data and history are stored.

```bash
git init
```

### `git clone`
Copy an existing remote repository to your computer, including its history and remote-tracking information. It also sets up the usual `origin` remote.

```bash
git clone https://github.com/user/project.git
```

### `git config`
Read or change Git settings, such as your name, email, default editor, or preferred behavior.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

`--global` applies the setting to your user account; omitting it usually applies the setting to the current repository.

### `git status`
Show the current branch and the state of files: untracked, modified, staged, or deleted. This is one of the most useful commands to run regularly.

```bash
git status
```

### `git add`
Stage changes so they will be included in the next commit. It can stage new files, modifications, and deletions.

```bash
git add file.txt
git add .
```

### `git commit`
Save the staged changes as a new commit in the repository's history. A commit should have a clear, descriptive message.

```bash
git commit -m "Add login form"
```

### `git commit --amend`
Replace the most recent commit with a new one, often to correct its message or include additional staged changes. It changes the commit's identity (hash).

```bash
git add forgotten-file.txt
git commit --amend
# Or change only the message:
git commit --amend -m "Correct commit message"
```

> [!warning] Shared history
> Avoid amending a commit that you have already pushed and that other people may have based work on, unless your team has agreed to rewrite that history.

### `git branch`
List, create, rename, or delete branches. Running it without an option lists local branches; the current branch is marked with `*`.

```bash
git branch                 # List local branches
git branch feature/login   # Create a branch
git branch -d feature/login # Delete a merged branch
```

### `git checkout`
Switch to another branch or restore a file from a commit. It is an older command with multiple jobs; newer commands such as `git switch` and `git restore` make the intention clearer.

```bash
git checkout main
```

### `git checkout -b`
Create a new branch and switch to it in one command.

```bash
git checkout -b feature/login
```

### `git merge`
Combine the changes from another branch into the branch you currently have checked out. Git may create a merge commit, or it may fast-forward the current branch.

```bash
git switch main
git merge feature/login
```

### `git tag`
Create, list, or inspect tags. Tags commonly mark important points in history, especially releases such as `v1.0.0`.

```bash
git tag                    # List tags
git tag v1.0.0             # Create a lightweight tag
git tag -a v1.0.0 -m "Version 1.0.0" # Create an annotated tag
```

### `git stash`
Temporarily save changes in your working directory so you can work on something else without making a commit. By default, untracked files are not included.

```bash
git stash
# Include untracked files too:
git stash -u
```

### `git stash pop`
Reapply the most recent stash and remove it from the stash list if it applies successfully. If conflicts occur, resolve them; the stash may remain available.

```bash
git stash pop
```

### `git stash apply`
Reapply a stash but keep it in the stash list. Useful when you want to apply the same saved changes more than once.

```bash
git stash apply
# Apply a specific stash:
git stash apply stash@{1}
```

### `git remote`
Manage connections to remote repositories. A remote is a named reference to another repository; `origin` is the conventional name for the remote you cloned from.

```bash
git remote -v
git remote add origin https://github.com/user/project.git
```

### `git fetch`
Download new commits, branches, and tags from a remote, updating your remote-tracking references. It does **not** merge those changes into your current local branch.

```bash
git fetch origin
```

### `git pull`
Fetch changes from a remote and integrate them into the current branch. Depending on configuration or options, integration may happen by merge or rebase.

```bash
git pull
# Explicit remote and branch:
git pull origin main
```

### `git diff`
Show differences between versions of files. With no arguments, it compares your working directory with the staging area, showing changes that have not been staged.

```bash
git diff
```

### `git diff --staged`
Show changes that are staged and ready for the next commit. It compares the staging area with the last commit. `--cached` is an equivalent option.

```bash
git diff --staged
```

### `git diff HEAD`
Compare your current working directory with the `HEAD` commit (the commit currently checked out). This shows both staged and unstaged changes relative to that commit.

```bash
git diff HEAD
```

### `git rebase`
Move or replay commits on top of another base commit. It can create a cleaner, more linear history, but it rewrites commit identities.

```bash
git switch feature/login
git rebase main
```

> [!warning] Rewriting history
> Be careful rebasing commits that have already been shared with others. For a branch that other people use, coordinate before rewriting its history.

### `git restore`
Restore file contents in the working directory. By default, it replaces the file with the version currently in the staging area, discarding unstaged changes to that file. You can choose another source explicitly, such as `HEAD`.

```bash
git restore file.txt
```

### `git restore --staged`
Unstage a file while keeping its changes in your working directory. In other words, it removes the file from the staging area but does not discard the edits.

```bash
git restore --staged file.txt
```

### `git reset --soft`
Move the current branch pointer to another commit while keeping changes from the removed commits staged. Often used to combine or redo recent commits.

```bash
git reset --soft HEAD~1
```

### `git reset --hard`
Move the current branch pointer and reset both the staging area and working directory to the target commit. Changes that are not saved elsewhere can be lost.

```bash
git reset --hard HEAD~1
```

> [!danger] Destructive command
> `git reset --hard` can permanently discard uncommitted work. Check `git status` first, and use it only when you are certain you do not need those changes.

### `git revert`
Create a new commit that reverses the changes introduced by an earlier commit. It preserves the existing history, which makes it a safer choice than resetting a commit that has already been shared.

```bash
git revert <commit-hash>
```

### `git submodule`
Add and manage another Git repository inside your repository. A submodule records a specific commit of the external repository rather than copying all of its history into the parent repository.

```bash
git submodule add https://github.com/user/library.git lib/library
git submodule update --init --recursive
```

When cloning a project that uses submodules, this is often convenient:

```bash
git clone --recurse-submodules https://github.com/user/project.git
```

---

## 6. Quick Command Comparisons

### `git diff` vs. `git diff --staged` vs. `git diff HEAD`

| Command | What it compares | What it shows |
|---|---|---|
| `git diff` | Working directory ↔ staging area | Unstaged changes |
| `git diff --staged` | Staging area ↔ `HEAD` | Staged changes |
| `git diff HEAD` | Working directory ↔ `HEAD` | Staged + unstaged changes |

### `git fetch` vs. `git pull`

| Command | Main purpose | Does it integrate changes into the current branch? |
|---|---|---|
| `git fetch` | Download remote updates | No |
| `git pull` | Fetch, then integrate updates | Yes |

### `git stash pop` vs. `git stash apply`

| Command | Reapplies changes? | Removes stash entry after successful application? |
|---|---|---|
| `git stash pop` | Yes | Yes |
| `git stash apply` | Yes | No |

### `git reset` vs. `git revert`

| Command | What it does | Typical use |
|---|---|---|
| `git reset` | Moves the branch pointer; effect on staged/working files depends on the option | Rework local history |
| `git revert` | Adds a new commit that reverses an earlier commit | Undo a change while preserving shared history |

### `git restore` vs. `git reset`

- **`git restore`** is mainly for restoring file contents and managing the staging area.
- **`git reset`** moves the current branch pointer and can also change the staging area and working directory, depending on the option.

---

## 7. A Typical Git Workflow

A simple feature-branch workflow might look like this:

```bash
# 1. Download the project (first time only)
git clone https://github.com/user/project.git
cd project

# 2. Get the latest changes
git pull origin main

# 3. Create and switch to a feature branch
git checkout -b feature/my-change

# 4. Edit files, then inspect the changes
git status
git diff

# 5. Stage and review what will be committed
git add .
git diff --staged

# 6. Save a commit
git commit -m "Describe my change"

# 7. Publish the branch
git push -u origin feature/my-change

# 8. Open a pull request on GitHub, get it reviewed, and merge it.
```

> [!tip] A useful habit
> Before committing, run `git status` and `git diff --staged`. They help you confirm exactly what will go into your commit.

---

## Mini Glossary

- **Repository (repo):** the project folder together with its Git history and metadata.
- **Working directory:** the files you currently see and edit.
- **Staging area / index:** the changes selected for the next commit.
- **Commit:** a recorded snapshot of staged changes.
- **Branch:** a movable pointer to a line of development.
- **`HEAD`:** the reference to the commit (or branch) currently checked out.
- **Remote:** another repository, often hosted on GitHub.
- **Pull request (PR):** a GitHub collaboration feature for proposing, discussing, reviewing, and merging changes.
- **Merge conflict:** a situation where Git cannot automatically combine changes and needs you to resolve the affected files.


