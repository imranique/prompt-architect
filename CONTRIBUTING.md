# Contributing

Contributions are welcome. Keep changes small, clear, and faithful to the zero-script plugin design.

## Repository Layout

- `plugin.json` — Antigravity plugin manifest (`https://antigravity.google/schemas/v1/plugin.json`).
- `assets/logo.svg` — Scalable 1:1 SVG mark (transparent padding, light and dark legible).
- `skills/prompt-architect/SKILL.md` — Standalone runtime skill (zero scripts under `skills/`).
- `docs/how-it-works.md` — Step-by-step walkthrough with worked examples.
- `.github/workflows/ci.yml` — Offline validation, link check, secret scan, and workflow lint.

## Pull Request Norms

1. Open a focused pull request from a feature branch against `main` (squash-merge only).
2. Keep `skills/prompt-architect/SKILL.md` strictly within budget:
   - `<= 10,000` bytes
   - `<= 160` lines
   - `<= 120` characters per line
   - Pure AAIF frontmatter only (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`)
   - No scripts or helper files anywhere under `skills/`
3. Update `plugin.json` (`version`), `skills/prompt-architect/SKILL.md` (`Version:` / `Updated:`), and `CHANGELOG.md` together when cutting a release.
4. Explain *why* a rule or example changed in your PR description, and keep docs direct and jargon-free.

## Privacy & Hygiene Rules

Never commit:

- Secrets, API keys, or tokens
- Raw email addresses
- Personal home directory paths
- Google Docs URLs or IDs
- `file://` links
- Private repository names or internal issue history

## Local Verification

Before opening a PR, run:

- Validate `plugin.json`, `SKILL.md`, `assets/logo.svg`, hygiene, and relative links using the Python script in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (requires `PyYAML>=6.0.2,<7`).
- Run `actionlint` on `.github/workflows/ci.yml` if installed.
- Run `gitleaks dir . --no-banner --redact` if installed.
- Run `lychee --offline --hidden --exclude-path .agents/teamwork --no-progress './**/*.md'` if installed.

If you have the Antigravity CLI installed, also run:

```bash
agy plugin validate --strict .
```
