---
name: code-review
description: Review pull requests in starfen-labs repositories against Starfen's principles, covering architecture boundaries, security and capability permissions, test quality, simplicity, and docs. Use when reviewing a pull request, self-reviewing before opening one, or when asked for a review.
---

# Code review

CI checks formatting, lints, dependency licenses and advisories, and secrets. Don't review what CI checks; if CI is red, ask for that to be fixed first.

Review for:
1. **Boundaries**: the server and client stay independent, agents stay independent with no mandatory orchestration, and nothing is locked to one model, runtime, or vendor. Prefer open standards to custom protocols.
2. **Security**: capabilities and permissions are explicit, untrusted input is validated, and secrets stay out of code and logs.
3. **Tests**: they exercise real behavior and failure paths, not only the happy path.
4. **Simplicity**: no abstraction without a second use, and no unneeded dependency or infrastructure.
5. **Docs**: the README, specs, and comments match the change.
6. **Brand**: UI keeps the fixed points of the `brand` skill: the names, the mark, and the brand colors. The rest of the design is open.

Mark each comment **blocking** or **suggestion**. Approve only when nothing blocking remains.
