# Contributing

1. Fork the repository, or branch here if you're a member. Branch from `main` as `<type>/<topic>`.
2. Add or edit a skill in `plugins/starfen/skills/<name>/SKILL.md`, following the rules in [AGENTS.md](AGENTS.md).
3. Run the checks listed in [AGENTS.md](AGENTS.md). CI runs the same ones.
4. Open a pull request to `main` with a Conventional Commit title, e.g. `feat(pr-workflow): describe draft pull requests`. Pull requests are squash-merged.

A skill covers judgment only. If a rule can be checked by a program, propose a lint or CI check instead.
