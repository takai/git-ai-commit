---
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git ai-commit:*), Bash(git branch:*), Bash(git log:*)
context: fork
description: Commit staged changes using git-ai-commit
argument-hint: ""
---

## Context

- Current git status: !`git status`
- Staged diff only: !`git diff --staged`
- Current branch: !`git branch --show-current`
- Recent commits: !`git log --oneline -10 2>/dev/null || true`

## Your task

Create a Git commit **only from already staged changes**.

- Do not stage, unstage, or modify any files: the user chose what goes into this commit.
- If there are no staged changes, do nothing.
- If the repository is in a merge, rebase, or cherry-pick state, stop immediately and report the state. Do not attempt a commit.
- Generate and apply the commit by invoking `git ai-commit`.
- Pass a short, human-readable summary via `--context` that describes the intent and the logical unit of this commit.
- Do not manually write a commit message and run `git commit` directly.
- If `git ai-commit` fails, stop immediately and report the error. Do not retry.

Don't narrate while working. When you finish, reply with the commit's hash and subject, or one line saying why you stopped.
