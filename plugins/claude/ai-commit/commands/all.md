---
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git ai-commit:*), Bash(git branch:*), Bash(git log:*)
context: fork
description: Stage and commit all changes using git-ai-commit
argument-hint: ""
---

## Context

- Current git status: !`git status`
- Staged diff: !`git diff --staged`
- Unstaged diff: !`git diff`
- Current branch: !`git branch --show-current`
- Recent commits: !`git log --oneline -10 2>/dev/null || true`

## Your task

Stage **all** pending changes (both staged and unstaged) and create a single Git commit.

- If there are no staged or unstaged changes, do nothing.
- If the repository is in a merge, rebase, or cherry-pick state, stop immediately and report the state. Do not attempt a commit.
- Stage all changes with `git add -A`.
- Generate and apply the commit by invoking `git ai-commit`.
- Pass a short, human-readable summary via `--context` that describes the intent and the logical unit of this commit.
- Do not manually write a commit message and run `git commit` directly.
- If `git ai-commit` fails, stop immediately and report the error. Do not retry.

Don't narrate while working. When you finish, reply with the commit's hash and subject, or one line saying why you stopped.
