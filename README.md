# Git Made Easy – Learning Repository

## About This Repository

This repository documents my learning journey through the **Git Made Easy** course.

I use this repository to practice Git commands, understand version control concepts, and learn how to manage source code using Git and GitHub.

## Learning Objectives

- Understand Git and version control fundamentals.
- Manage local and remote repositories.
- Track changes and maintain commit history.
- Work with branches to develop features independently.
- Merge experimental changes into the main branch.
- Synchronize local code with GitHub.
- Understand how to undo changes and manage commit history.
- Practice collaboration using GitHub Forks and Pull Requests.
- Learn code review workflows and collaborative development practices.
- Organize repositories using `.gitignore` and `README.md`.

## Topics Learned and Practiced

### 1. Git Fundamentals

- What Git is and why version control is important.
- Difference between Git and GitHub.
- Local repositories and remote repositories.
- Working Directory, Staging Area, and Local Repository.
- Understanding commits and version history.

### 2. Repository Management

- Initialize a repository using `git init`.
- Clone an existing repository using `git clone`.
- Connect a local repository to GitHub using `git remote add origin`.
- Check remote repository URLs using `git remote -v`.
- Configure Git username and email.
- Understand local and remote repository synchronization.

### 3. Basic Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a local repository |
| `git clone` | Clone a remote repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save staged changes |
| `git push` | Push commits to a remote repository |
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate remote updates |
| `git diff` | Compare changes |
| `git diff --staged` | Compare staged changes |
| `git log` | View commit history |
| `git log --oneline` | View a compact commit history |
| `git remote -v` | View remote repository URLs |

### 4. Git Branching

- Understand branches and the `main` branch.
- Create and switch between branches.
- Develop and test features in separate branches.
- Keep experimental changes isolated from the main branch.
- Compare differences between branches.
- Merge completed changes into the main branch.
- Push local branches to GitHub.

Commands practiced:

```bash
git branch
git switch main
git switch -c branch-01
git diff main branch-01
git merge branch-01
git push origin main
git push -u origin branch-01
```

### 5. Branching Workflow Practice

I created separate branches to practice developing code independently from the `main` branch.

In these branches, I modified Python files, committed changes, and practiced merging experimental branches back into `main`.

This helped me understand how Git branches support isolated development, testing, and integration of new features.

### 6. Git Stash

Learned how to temporarily save uncommitted changes and restore them later.

- Temporarily save modifications without creating a commit.
- Switch tasks or branches without losing unfinished work.
- Restore stashed changes when returning to a previous task.
- List multiple stashes and understand how to select the correct one.
- Apply or remove stashed changes.
- Understand how stash helps manage unfinished work during collaboration.

Commands practiced:

```bash
git stash
git stash list
git stash apply
git stash pop
git stash drop
```

### 7. Git Reset and Revert

Learned how to undo changes and manage commit history.

- Understand how `git reset` moves the current branch pointer to an earlier commit.
- Use `git reset --soft` to keep changes staged.
- Use `git reset --mixed` to keep changes unstaged in the working directory.
- Use `git reset --hard` to discard changes and reset the working directory.
- Understand the risks of rewriting local commit history.
- Use `git revert` to undo a previous commit by creating a new commit.
- Understand how `git revert` preserves existing commit history and is safer for shared repositories.
- Compare `git reset` and `git revert` and understand when to use each command.

Commands practiced:

```bash
git reset --soft <commit-hash>
git reset --mixed <commit-hash>
git reset --hard <commit-hash>
git revert <commit-hash>
git log --oneline
```

**Key Difference:**

- `git reset`: Moves the branch pointer backward and may remove commits from the current branch history.
- `git revert`: Creates a new commit that reverses the changes introduced by an earlier commit, preserving the existing history.

### 8. Git Ignore

Learned how to use `.gitignore` to exclude unnecessary files from Git tracking.

Examples:

```gitignore
*.log
.env
```

- Ignore specific files and file types.
- Exclude generated files and local configuration.
- Share `.gitignore` rules with other contributors.
- Understand that `.gitignore` does not automatically untrack files already tracked by Git.

### 9. README and Markdown

- Create a `README.md` file.
- Use Markdown headings and text formatting.
- Write lists and code blocks.
- Preview Markdown in VS Code.
- Document project information and usage instructions.

### 10. Git Fork and Upstream Repository

Learned how to fork repositories on GitHub to work independently on someone else's project.

- Fork a public repository into my own GitHub account.
- Understand the relationship between the original repository and a fork.
- Clone a forked repository to my local machine.
- Make changes and push commits to my own fork.
- Understand the concept of an upstream repository.
- Synchronize a fork with updates from the original repository.
- Contribute changes back to the original project using Pull Requests.

### 11. GitHub Pull Requests

Practiced creating Pull Requests to propose changes before merging them into the main branch.

- Create a feature or bugfix branch.
- Commit and push changes to GitHub.
- Compare the source branch with the target branch.
- Create a Pull Request with a descriptive title and explanation.
- Review changed files and additions or deletions.
- Discuss changes and provide feedback.
- Merge approved Pull Requests into the target branch.
- Delete branches after merging when they are no longer needed.

### 12. Code Review and Collaboration

Learned how GitHub supports collaborative code review before merging changes.

- Review code through the `Files changed` tab.
- Add comments directly to specific lines of code.
- Start a review and submit multiple comments together.
- Submit review feedback using `Comment`, `Approve`, or `Request changes`.
- Understand how developers update their Pull Requests after receiving feedback.
- Review new commits and changes before approving a Pull Request.
- Merge code after it meets the required standards.

## Git Workflow

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
GitHub Remote Repository
```

## Branching Workflow

```text
main
 |
 └── feature-branch
        |
        ├── Modify source files
        ├── Develop and test changes
        ├── Commit changes
        └── Push branch to GitHub
                |
                v
        Create Pull Request
                |
                v
        Code Review
                |
                ├── Request Changes
                |       |
                |       v
                |   Update Code
                |   Commit and Push Again
                |
                v
        Approve and Merge
                |
                v
        Update main Branch
```

## Tools Used

- Git
- GitHub
- Visual Studio Code
- Windows Command Prompt

## Learning Progress

This repository contains practical exercises and examples created while following the Git Made Easy course.

I am continuing to improve my understanding of version control, branching strategies, GitHub collaboration, code review, and professional development workflows.

## Author

Minh Dat