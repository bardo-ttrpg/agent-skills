---
name: worktrees
description: Create, push, move or remove a git worktree for a Bardo repository under ~/projects/.worktrees. Use before starting work on a new branch, when moving a worktree, and after its pull request merges.
---

# Worktrees

One worktree per branch, at `~/projects/.worktrees/<repo>/<name>`. The clones in `~/projects/<repo>` stay on a clean, current `main`.

## Create

1. `git -C ~/projects/<repo> fetch origin`
2. `git -C ~/projects/<repo> worktree add --no-track -b <branch> ~/projects/.worktrees/<repo>/<name> origin/main`
3. If the repo has a `package.json`: `pnpm install --frozen-lockfile --offline` in the worktree (seconds, from the local store). If the store lacks a package, run it again without `--offline`.

## First push

`git push -u origin <branch>`. The new branch does not track `origin/main`, so a later bare `git push` never goes to `main`. Open a draft PR right away.

## Move

`git worktree move <old> <new>`, then run the install again: pnpm's `node_modules/.bin` shims keep the old path.

## Remove, after the PR merges

1. `git -C ~/projects/<repo> fetch origin`
2. In the worktree: `gh pr view <branch> --json state,baseRefName,headRefOid` and `git rev-parse <branch>`. Go on only if the state is `MERGED`, the base is `main` and `headRefOid` is that commit; otherwise stop. This also covers squash and rebase merges.
3. `git -C <path> status --short --ignored`. Removing the worktree deletes these files for good, ignored ones too: copy out anything a command cannot recreate (`.env`, `private/`, notes).
4. `git worktree remove <path>`, then `git -C ~/projects/<repo> branch -D <branch>`.
