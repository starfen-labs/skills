---
name: release-workflow
description: Release starfen-labs projects with SemVer tags on main, including release candidates, and handle requests to fix older versions. Use when preparing a release or pre-release, choosing a version number, or when someone asks for a fix in an older version.
---

# Release workflow

A release is a tag on `main`. Release branches exist only for fixing older supported versions.

## Release
1. Confirm CI on `main` is green.
2. Choose the version from the PR titles since the last tag: `fix` bumps patch, `feat` bumps minor, and a breaking change bumps major. Before 1.0.0, a breaking change bumps minor.
3. Open a PR that updates the version files, e.g. `Cargo.toml`, or `plugin.json` for a plugin.
4. After it merges, create the tag and release:
   - Release: `gh release create vX.Y.Z --target main --generate-notes`
   - Release candidate: `gh release create vX.Y.Z-rc.N --target main --generate-notes --prerelease`

Never move or delete a published tag. Release a new version instead.

## Fix an older version
Check the Supported Versions table in `SECURITY.md`.
- **Before 1.0.0:** only the latest release is supported. Fix on `main` and release a new version.
- **Supported line after 1.0.0:** branch `release/x.y` from the line's latest tag, once per line. Cherry-pick the fix from `main` in a PR to that branch, then tag the next patch version on it.
- **Unsupported:** ask the user to upgrade.
