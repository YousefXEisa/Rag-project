# Git Workflow (Solo)

## Rules

- Never push directly to `main`. Every change goes through a branch and a Pull Request.
- Branch naming: `feature/short-name` or `fix/short-name`.
- Never commit `.env` or API keys.

## New task

```bash
git checkout main
git pull
git checkout -b feature/short-name
```

Work, then:

```bash
git status                 # make sure .env is NOT listed
git diff                   # review the changes
git add .
git commit -m "Add short clear description"
git push -u origin feature/short-name
```

On GitHub: click "Compare & pull request", create it, merge it, then click "Delete branch".

## After the merge

```bash
git checkout main
git pull
git branch -d feature/short-name
```

## Continue on an existing branch

```bash
git checkout feature/short-name
git pull
```

Work, then `git status`, `git add .`, `git commit -m "..."` as above, and push with:

```bash
git push
```

New pushes appear in the open Pull Request automatically.

## Update your branch from main

Only needed if `main` changed while you were working.

```bash
git commit -m "message"            # or: git stash
git pull --no-edit origin main
git push
```

On conflicts: resolve them in PyCharm, then `git add .` and `git commit`.

## Useful commands

```bash
git log --oneline -10          # last 10 commits
git branch                     # list local branches
git stash / git stash pop      # save / restore uncommitted changes
git restore <file>             # discard uncommitted changes in a file
git reset --soft HEAD~1        # undo the last commit, keep the changes
```