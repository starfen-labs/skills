---
name: issue-workflow
description: File, triage, and link GitHub issues in starfen-labs repositories. Use when reporting a bug, requesting a feature, sorting or labeling issues, or connecting a pull request to an issue.
---

# Issue workflow

Issue forms enforce the required fields. This skill covers what a form can't check.

## File
1. Search open and closed issues first. If one already covers it, add to that one.
2. Pick the matching form: bug or feature.
3. Bug: exact reproduction steps, expected and actual results, version and OS. Paste errors as text.
4. Feature: describe the problem before the solution. One request per issue.
5. Never include secrets, tokens, or private data. Report vulnerabilities as described in `SECURITY.md`, not in a public issue.

## Triage
- Label type and area.
- Close duplicates with a link to the original.
- Ask for missing details instead of guessing.

## Link
Write `Fixes #123` in the fixing PR's description. Merging into `main` closes the issue.
