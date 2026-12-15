---
name: pr-workflow
description: Branch, commit, open, and merge pull requests in starfen-labs repositories, covering branch names, Conventional Commit titles, PR descriptions, and squash merges into main. Use when starting a change, writing commits, opening or updating a pull request, or merging one.
---

# Pull request workflow

`main` is the only long-lived branch. Every change lands through a squash-merged pull request.

## Branch
Branch from the latest `main` as `<type>/<topic>`, e.g. `feat/session-reconnect`.

## Commit
- Commits are squashed on merge, so keep them clear but don't polish them.
- When an AI agent helped, end the message with its `Co-Authored-By:` trailer.

## Open
- One logical change per PR. Split unrelated work into separate PRs.
- Title: Conventional Commits, `type(scope): summary`, in the imperative and lowercase with no trailing period. CI checks it, and it becomes the commit on `main`.
  - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`.
  - Breaking change: `type!:` or `type(scope)!:`.
- Description:
  - **Summary**: what changed and why.
  - **Verification**: commands run and their results. State what you did not verify.
  - **Notes**: risks, follow-ups, and related issues (`Fixes #123`).
- Run the local checks before pushing. Open unfinished work as a draft.

## Merge
Squash-merge once the required checks pass. The branch is deleted automatically.
