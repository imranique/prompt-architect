<p align="center">
  <img src="assets/logo.svg" alt="Prompt Architect logo" width="96" height="96" />
</p>

<h1 align="center">Prompt Architect</h1>

<p align="center">
  Turn rough ideas into right-sized, repo-grounded, verifiable Antigravity execution prompts.
</p>

<p align="center">
  <a href="https://github.com/imranique/prompt-architect/actions/workflows/ci.yml"><img src="https://github.com/imranique/prompt-architect/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/imranique/prompt-architect/releases"><img src="https://img.shields.io/github/v/release/imranique/prompt-architect?label=release" alt="Release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
  <a href="plugin.json"><img src="https://img.shields.io/badge/Antigravity-plugin-4F46E5.svg" alt="Antigravity Plugin" /></a>
</p>

---

Handing a builder a napkin sketch gets you walls in the wrong place; handing them a clear checklist gets the room built right the first time.
Prompt Architect reads your project's own rules, asks a few quick questions, and turns a rough idea into a clear prompt your AI coding agent can follow.
It plans the checklist only—it never edits your files or guesses your setup.

## Before vs. After

**Before** (vague request that forces the agent to guess):

```text
Fix the timezone bug in our invoice tests and open a PR.
```

**After** (Prompt Architect output — *Mac / App, Tier 2*):

```markdown
Goal: Fix the failing invoice due-date test under non-UTC timezones.
Strategy: Prescriptive (narrow bug in one module and test file).
Scope: Single scoped PR, keep it focused. Do not refactor unrelated billing code.

1. Read `src/billing/due_date.py` and `tests/test_due_date.py` before editing.
2. Convert invoice timestamps to UTC explicitly at the parsing boundary (fix the cause, not the test assertion).
3. Add a regression test covering `America/Los_Angeles` and `UTC` across a midnight boundary.
4. Run both:
   - `TZ=UTC pytest tests/test_due_date.py`
   - `TZ=America/Los_Angeles pytest tests/test_due_date.py`
5. Stop after opening the PR. Do not merge or change CI settings.
```

## How It Works

```mermaid
flowchart TD
  A["Rough idea"] --> B["Read repo rules & pertinent files"]
  B --> C{"Pick strategy"}
  C -->|"Clear & narrow"| D["Prescriptive (exact files & steps)"]
  C -->|"Open-ended"| E["Outcome (plan / verify / stop rules)"]
  D --> T{"Tier 2/3 or ambiguous?"}
  E --> T
  T -->|"Yes"| F["Batched interview (/plan /grill-me)"]
  T -->|"No (clear Tier 1)"| G["One copy-paste prompt block"]
  F --> G
  G -.->|"After you run it"| H["Optional retro (Tier 2/3 only)"]
```

Want the full phase-by-phase breakdown with worked examples? Read **[How Prompt Architect Works](docs/how-it-works.md)**.

## Install

Pick whichever install method fits your setup. There are no scripts to run and no dependencies to install.

### 1. Antigravity Plugin CLI (recommended)

```bash
agy plugin install https://github.com/imranique/prompt-architect
```

### 2. Plugins > Skills (Antigravity UI / Remote Agents)

Download `SKILL.md` into a folder named `prompt-architect/`:

```bash
mkdir -p prompt-architect && curl -fsSL https://raw.githubusercontent.com/imranique/prompt-architect/main/skills/prompt-architect/SKILL.md -o prompt-architect/SKILL.md
```

(Manual option: open [`skills/prompt-architect/SKILL.md`](skills/prompt-architect/SKILL.md), click **Download raw file**, and place it in `prompt-architect/`.)

```text
prompt-architect/
└── SKILL.md
```

Then open **Plugins > Skills** and click **+** (**Add Skill**) to upload that folder. Remote Agents accepts skill folders up to 2 MiB and 100 files containing a `SKILL.md`.

### 3. Project / workspace copy

Commit the standalone skill directly inside any repository:

```bash
mkdir -p .agents/skills/prompt-architect
curl -fsSL https://raw.githubusercontent.com/imranique/prompt-architect/main/skills/prompt-architect/SKILL.md \
  -o .agents/skills/prompt-architect/SKILL.md
```

## Quick Usage

Invoke explicitly with `/prompt-architect` or by naming `'prompt-architect'`. It never auto-triggers on unrelated chats.

| What you need | What to type | What you get |
|---|---|---|
| Small bug fix | `/prompt-architect Plan a fix for the CSV header typo` | Plain Tier 1 prompt, no extra ceremony |
| Single-PR feature | `/prompt-architect Draft a prompt for adding webhook retries` | Interview + Tier 2 scoped-PR prompt |
| Open-ended refactor | `/prompt-architect Help me scope splitting our auth middleware` | Outcome-based prompt letting the agent plan the details |
| Check for updates | `update prompt-architect` | Version diff and confirmation before saving |

## Self-Update & Optional Retro

- **Self-update:** On request (`update prompt-architect`), it fetches `SKILL.md` over HTTPS from `main`, checks frontmatter and `Version:`, and asks before saving. If you are offline or blocked by a sandbox, it fails open silently.
- **Optional retro:** After Tier 2/3 tasks with useful lessons, it prints 3 PII-free bullets in chat by default. Set `PROMPT_RETRO_REPO` plus an Issues-only token (`PROMPT_RETRO_TOKEN`; legacy alias documented in [the guide](docs/how-it-works.md#phase-8--optional-prompt-retro-setup)) only if you want it to open `prompt-retro` issues in your own repo.

See **[docs/how-it-works.md](docs/how-it-works.md)** for full setup steps, surface quirks (App, CLI, Cloud/`/teamwork`, Mac, `/automation`, Non-PR), and worked examples.

## Docs & Contributing

- [How It Works](docs/how-it-works.md) — step-by-step walkthrough with worked examples
- [Changelog](CHANGELOG.md) — release history (`v1.0.0`)
- [Contributing](CONTRIBUTING.md) — local checks, PR norms, and hygiene rules

## License

[MIT](LICENSE) © 2026 imranique
