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
   - Pure [Agent Skills (AAIF)](https://agentskills.io/specification.md) frontmatter only (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`)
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

Before opening a PR, run the Python validator from [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (requires `PyYAML>=6.0.2,<7`):

```bash
python3 -c '
import pathlib, yaml
wf = yaml.safe_load(pathlib.Path(".github/workflows/ci.yml").read_text(encoding="utf-8"))
run = wf["jobs"]["validate"]["steps"][-1]["run"]
code = run.split("\n", 1)[1].rsplit("\nPY", 1)[0]
exec(compile(code, "ci_validate.py", "exec"), {})
'
```

If installed, also run:

- `actionlint` on `.github/workflows/ci.yml`
- `gitleaks dir . --no-banner --redact`
- `lychee --include-fragments --offline --hidden --exclude-path .agents/teamwork --no-progress './**/*.md'`

If you have the Antigravity CLI installed, also run:

```bash
agy plugin validate --strict .
```
