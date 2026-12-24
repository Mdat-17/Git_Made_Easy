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
| `git log --oneline` | View commit history |
| `git remote -v` | View remote repository URLs |

### 4. Git Branching

- Understand branches and the `main` branch.
- Create and switch between branches.
- Develop and test features in separate branches.
- Keep experimental changes isolated from the main branch.
- Compare differences between branches.
- Merge completed changes into the main branch.

Commands practiced:

```bash
git branch
git switch main
git switch -c branch-01
git diff main branch-01
git merge branch-01
git push origin main
```

### 5. Branching Workflow Practice

I created a separate branch named `branch-01` to practice developing code independently from the `main` branch.

In this branch, I modified `script.py`, committed my changes, and practiced merging the experimental branch back into `main`.

This helped me understand how Git branches support isolated development, testing, and integration of new features.

### 6. Git Ignore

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

### 7. README and Markdown

- Create a `README.md` file.
- Use Markdown headings and text formatting.
- Write lists and code blocks.
- Preview Markdown in VS Code.
- Document project information and usage instructions.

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
 └── branch-01
        |
        ├── Modify script.py
        ├── Develop and test changes
        └── Commit changes
                |
                v
        Merge into main
                |
                v
        Push main to GitHub
```

## Tools Used

- Git
- GitHub
- Visual Studio Code
- Windows Command Prompt

## Learning Progress

This repository contains practical exercises and examples created while following the Git Made Easy course.

I am continuing to improve my understanding of version control, branching strategies, and collaborative development workflows.

## Author

Minh Dat
