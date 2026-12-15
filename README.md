<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/starfen-labs/.github/raw/main/assets/brand/banner/starfen-banner-dark.svg">
  <img alt="Starfen — Open Agent Environment. Where intelligence lives freely." src="https://github.com/starfen-labs/.github/raw/main/assets/brand/banner/starfen-banner-light.svg" width="100%">
</picture>

# Starfen Labs skills

Shared agent skills for [Starfen Labs](https://github.com/starfen-labs) repositories, packaged as a plugin marketplace. The skills use the open [Agent Skills](https://agentskills.io) format.

| Skill | Use it to |
| --- | --- |
| `issue-workflow` | File, triage, and link issues |
| `contributing` | Choose a fork or an upstream branch, and stay in sync |
| `pr-workflow` | Branch, commit, open, and squash-merge pull requests |
| `code-review` | Review pull requests against Starfen's principles |
| `release-workflow` | Tag releases and fix older versions |
| `brand` | Apply the Starfen brand and the Liquid Aurora design direction |

## Install

Claude Code:

```sh
claude plugin marketplace add starfen-labs/skills
claude plugin install starfen@starfen-labs
```

GitHub Copilot CLI:

```sh
copilot plugin marketplace add starfen-labs/skills
copilot plugin install starfen@starfen-labs
```

To have Claude Code offer the marketplace to everyone who opens a repository, commit this `.claude/settings.json`. Each collaborator still runs the install command once.

```json
{
  "extraKnownMarketplaces": {
    "starfen-labs": { "source": { "source": "github", "repo": "starfen-labs/skills" } }
  },
  "enabledPlugins": { "starfen@starfen-labs": true }
}
```

For other agents, such as Codex, Gemini CLI, and OpenCode, copy or symlink the folders in `plugins/starfen/skills/` into `.agents/skills/` or `~/.agents/skills/`.

## Updates

Installed plugins update when `version` in `plugins/starfen/.claude-plugin/plugin.json` changes. Releases are tagged on `main`. To update:

```sh
claude plugin marketplace update starfen-labs
```

Or turn on auto-update in `/plugin` under Marketplaces.

## License

[MIT](LICENSE)
