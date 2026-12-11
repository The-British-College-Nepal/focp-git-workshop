# Git & GitHub Quick-Reference Cheatsheet

## One-Time Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@student.leedsbeckett.ac.uk"
```

## Starting a Repository
```bash
git clone <repository-url>      # Download a repo from GitHub
```

## Everyday Workflow
```bash
git status                      # See modified and untracked files
git add <file>                  # Stage one specific file
git add .                       # Stage all changed files
git commit -m "feat: short message"   # Save a snapshot locally (use feat/docs/fix/refactor/chore)
git push                        # Upload commits to GitHub
git pull                        # Download latest commits from GitHub
```

## Branching (Recommended Naming: `feature/...`, `week-03/...`, `docs/...`)
```bash
git branch                      # List local branches
git switch -c feature/my-task   # Create and switch to a new branch
git switch main                 # Switch back to main
git merge feature/my-task       # Merge branch into current branch
git branch -d feature/my-task   # Delete merged branch
```

## Inspecting History
```bash
git log --oneline               # Compact view of commit history
git diff                        # View unstaged line-by-line changes
```

## Safe Undo Commands
```bash
git restore <file>              # Discard uncommitted changes in a file
git restore --staged <file>     # Unstage a file (keeps your edits)
```
