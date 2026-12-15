---
name: contributing
description: Start contributing to a starfen-labs repository. Decides between a fork and an upstream branch, sets up remotes, and keeps work in sync with upstream. Use when working in a starfen-labs repository for the first time, without write access, or before starting or submitting a change.
---

# Contributing

## Set up
1. Check access: `gh repo view starfen-labs/<repo> --json viewerPermission`.
2. `WRITE`, `MAINTAIN`, or `ADMIN`: clone the repository and branch in it.
3. Anything else: `gh repo fork starfen-labs/<repo> --clone`. `origin` is the fork and `upstream` is starfen-labs.

## Work
1. Start from the latest upstream `main`: `git fetch upstream && git switch -c <type>/<topic> upstream/main`. Members use `origin`.
2. Follow the repository's `AGENTS.md` and run its local checks, which match CI.
3. Rebase onto the latest `main` before opening the PR.
4. Open the PR with the `pr-workflow` skill. On a fork, leave "Allow edits by maintainers" enabled.

A maintainer must approve CI runs for first-time contributors.

## Never
Create repositories in starfen-labs. The organization owner creates all of them; ask instead.
