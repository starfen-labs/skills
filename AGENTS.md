# Agent instructions

This repository is the Starfen Labs plugin marketplace for shared agent skills.

- `.claude-plugin/marketplace.json` lists one plugin, `plugins/starfen/`. Skills live in `plugins/starfen/skills/<name>/SKILL.md`.
- Write in English and keep it short. A skill holds only what needs judgment. If a program can check a rule, put it in lint, CI, or settings instead of prose.
- A skill fixes what must stay the same and points a direction. It doesn't ship implementation kits or screens to copy. Leave the design and the code to the agent.
- Frontmatter has `name` and `description`. The description says what the skill does and when to use it. CI checks the frontmatter against the Agent Skills spec.
- Keep each `SKILL.md` under 500 lines. Put long material in `references/` and templates in `assets/`.
- Before opening a PR, run the same checks as CI:

  ```sh
  claude plugin validate --strict .
  claude plugin validate --strict plugins/starfen
  for d in plugins/starfen/skills/*/; do uvx --from skills-ref agentskills validate "$d"; done
  ```

- Bump `version` in `plugins/starfen/.claude-plugin/plugin.json` only when releasing. Follow the plugin's own `pr-workflow` and `release-workflow` skills.
