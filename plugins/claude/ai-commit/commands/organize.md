---
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git reset:*), Bash(git ai-commit:*), Bash(git log:*), Bash(git branch:*)
context: fork
description: Organize changes into atomic commits using git-ai-commit
argument-hint: ""
---

## Context

- Current git status: !`git status`
- Staged diff: !`git diff --staged`
- Unstaged diff: !`git diff`
- Current branch: !`git branch --show-current`
- Recent commits: !`git log --oneline -10 2>/dev/null || true`

## Your task

Organize all pending changes (staged and unstaged) into atomic, logical commits, one per coherent unit of work (a refactor, a feature, a fix, docs, tests), until `git status` is clean.

For each unit:

- Stage only its files with `git add <path>`. Staging works on whole files, so a file that mixes units goes with the unit most of its changes belong to. Undo a mistaken stage with `git reset <path>`.
- Commit by invoking `git ai-commit`, passing a short, human-readable summary via `--context` that describes the intent and the logical unit of this commit.
- Do not manually write a commit message and run `git commit` directly.

### Safety rules

- If `git ai-commit` fails, stop immediately and report the error. Do not retry.
- If the repository is in a merge, rebase, or cherry-pick state, stop immediately and report the state. Do not attempt commits.
- Do not loop more than 20 iterations. If changes remain after 20 commits, stop and report.

### Output rules

- Don't narrate while working. When you finish, list each commit's hash and subject, or say why you stopped.
- Do not use any tools other than those listed in `allowed-tools`.
