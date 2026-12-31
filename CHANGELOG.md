# Changelog

All notable changes to this project are documented in this file.
This project follows [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-31

### Added

- Antigravity plugin manifest (`plugin.json`) conforming to `https://antigravity.google/schemas/v1/plugin.json`.
- Scalable light/dark-legible vector icon (`assets/logo.svg`).
- Standalone zero-script runtime skill (`skills/prompt-architect/SKILL.md`) with pure [Agent Skills (AAIF)](https://agentskills.io/specification.md) frontmatter.
- Repo/project context inspection and explicit **Prescriptive vs. Outcome** prompt strategy selection.
- Tier 1/2/3 prompt sizing, batched `/plan /grill-me` interview flow, and surface-specific guidance for App, CLI (`agy -p`), Cloud/`/teamwork`, Mac, `/automation`, and Non-PR workflows.
- Safe, fail-open HTTPS self-update with frontmatter/`Version:` validation and user confirmation.
- Portable, optional `prompt-retro` reporting (3-bullet chat default; opt-in via `$PROMPT_RETRO_REPO` and Issues-only token).
- Public documentation (`README.md`, `docs/how-it-works.md`, `CONTRIBUTING.md`, `LICENSE`) and GitHub issue templates.
- Offline CI workflow validating `plugin.json`, `SKILL.md`, SVG integrity, links, secrets, hygiene, and privacy.
