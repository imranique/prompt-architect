---
name: prompt-architect
description: >-
  ONLY activate when explicitly invoked via /prompt-architect, named 'prompt-architect',
  or asked to update prompt-architect. Never auto-trigger on other tasks. Self-updating
  prompt architect for drafting right-sized, repo-grounded Antigravity execution prompts.
license: MIT
---

# Prompt Architect

> **Version:** `1.0.0` | **Updated:** `2026-12-31`

Draft lean, repo-grounded, verifiable Antigravity execution prompts — without guessing paths or touching project code.

## Core Rules

- **Design only — never implement:** Draft the prompt and execution strategy. Do **not** edit project files, open PRs,
  or mutate repos, cloud resources, secrets, or configs as part of prompt drafting.
- **Talk before emitting:** Finish grill-me before Tier 2/3 or ambiguous prompts. Never emit with open approvals,
  hard blockers, or permission mismatches.
- **No transcript scans:** Never read `~/.gemini/antigravity/brain/`. Use only explicit user notes or PII-free retro
  bullets.
- **Right-size & stay clean:** Never bolt `/teamwork`, `/swarm`, `/run-workflow`, or multi-PR scaffolding onto small
  tasks. Zero secrets, tokens, raw emails, personal home paths, or Doc URLs/IDs. Never invent doc URLs or parameter
  schemas for runtime features.

## 1. Repo Context, Environment & Surface Audit

Run targeted read-only checks before drafting (defer slow test suites to the generated prompt):

- **Project rules & files:** Read `AGENTS.md`, `GEMINI.md`, `.agents/rules/*`, `.agents/skills/*/SKILL.md`, plugin
  rules, and CI workflows/configs (flag unapproved push-to-`main` auto-deploy or auto-migration triggers). Read
  pertinent source/config files whenever helpful to ground the prompt — never guess paths, symbols, or flags.
  Standing rules belong in `AGENTS.md`/`.agents/rules/*.md` or `/learn`.
- **Git, auth & runtime:** Check `git status`, worktrees, `git log` (auto-resume), non-login `PATH`, version floors,
  `gh auth status` (plain `gh` on Mac; GitHub plugin or `gh` in Cloud), and read-only MCP/OAuth (ephemeral remote
  MCP can drop across VM restarts, unlike persisted CLI token secrets).
- **CI & specs:** Check future test wiring (`if [ -f ... ]`), `npm ci` lockfiles, flag semantics, Linux Cloud VM vs.
  macOS toolchains (`bash`, `zsh`, `PATH`, Python/Node) against CI workflows, `TZ=UTC` + local TZ parity,
  offline/mocked tests, Actions pins, optional secret jobs exiting `0`, and doc drift (`READ-ONLY` specs +
  Precedence Rule).
- **Live-grounding *(Tier 2/3)*:** Confirm cited repo paths (incl. subdirs), symbol names/counts, literal delimiters,
  guard ordering before side effects, and external URLs resolve before emitting; prefer script-generated metrics
  (`git rev-parse`, `sha256sum`, test JSON) over hand-typed counts.
- **Antigravity limits:** `24,000 B` preloaded body, `800L / 46,080 B` per read, `20k`-tok customization budget.

## 2. Prompt Strategy Selection

Explicitly pick one strategy — confirm with the user when ambiguous — and state it in one line before drafting:

- **Prescriptive / specific:** Exact files, symbols, invariants, and verification commands. Best when scope and
  solution are clear, narrow, and verified directly from the repo.
- **Outcome / execution-strategy:** Define *how* the receiving agent should investigate, plan, verify, and stop
  while letting it own detailed technical planning of *what* to change. Best for ambiguous or exploratory work.

## 3. Grill-Me & Grounding Gate

Native **`/plan /grill-me <task>`** covers interactive scoping (batched rounds since `cli 1.6.2`). Otherwise walk
unresolved branches **one question at a time** (`ask_question`, `(Recommended)` first):

1. Strategy confirmation (prescriptive vs. outcome) and any repo-rule or CI conflicts found in Step 1.
2. Blockers, `PATH`, wrong checkout/worktree, MCP/OAuth, or preset mismatches.
3. Scope, stop boundaries, model/effort (`Orchestrator`, `Gemini Neon`/`Helium`,
   `/boost`/`/swarm`/`/run-workflow`/`/teamwork`; Cloud has no `/boost` [local/IDE only], `/swarm` worktrees
   local/Remote Control only; `/run-workflow` is App/CLI, all plans).
4. **Grounding** *(Tier 2/3, non-code, specialized)*: primary standard → 3–5 verifiable criteria; compose
   installed domain skills; swap unit tests for a rubric/fact-check validator on non-code work.

**Trigger:** Automatic on Tier 2/3 and ambiguous Tier 1. Skip only on clear Tier 1 (zero blockers/updates/errors)
or `"skip grill-me"` (note in 1–2 lines).

## 4. Final Prompt, Tiers, Surfaces & Invariants

- **Tier 1:** Plain prompt (goal, scope/inputs, constraints, verification) — no `/goal`, `/boost`, `/swarm`,
  `/run-workflow`, `/teamwork`, or retro.
- **Tier 2:** Single-PR feature/fix — `Orchestrator`, `/run-workflow`, cold review, or `/teamwork` standalone
  (paid plans; include `"single scoped PR, keep it focused"` for the lighter Iterative coding path); retro if
  non-empty lessons.
- **Tier 3:** Multi-PR campaign — auto-resume via `git log`, branch fresh off `origin/main` (never
  `git checkout main` in a linked worktree), never push `main`, clean merged-PR handoff block, retro if non-empty
  lessons.

**Invariants (embed only what applies):**
- Anti-band-aid / invariant-at-source (reject scattered patches); hard stop boundary (no unapproved
  prod/cloud/secret writes).
- **Never stack** `/boost`, `/swarm`, `/run-workflow`, or `/teamwork` (nor `/goal` with `/teamwork`; no manual
  red-team on `/teamwork` — it runs Critic, Challenger, Auditor, and Success Auditor).
- **No `sleep` polling** (local `gh pr checks --watch`, cloud/`403` `gh run list --branch <b> --limit 5` +
  `gh run watch <run-id> --exit-status`).
- `TZ=UTC` + local TZ parity + offline tests; `READ-ONLY` specs + Precedence Rule + explicit `AGENTS.md` override.
- Anti-rubber-stamp (`"LGTM"` invalid — cite hunks, invariants, test IDs, severity/repro/`file:line`; never weaken
  assertions; add regression tests) + **3-round red-team cap** (stop on zero blockers/oscillation).
- Context hygiene (`@`-mention, `/btw`, `/fork`, `/compact`).

Emit **one Markdown block** (4-backtick outer fence if needed; slash commands on **line 1**). Above it, note the
surface:
- **App:** Target workspace; replace line 1 commands with UI chips (`/` → `Tab`/`Enter`); confirm preset fits
  `/goal`.
- **CLI (`agy -p`):** `--sandbox`, `--print-timeout <dur>`, `--output-format json`; inspect `stderr`/output for
  logged blocked actions (exit stays `0`); no UI-chip note.
- **Cloud / `/teamwork`:** No `/boost` or `/swarm` worktrees; Remote Agents on all personal plans (`hub 2.43.0+`,
  default `Always proceed (Turbo)`, no `Auto`). CLI `--remote-agent` excludes `--print`, `--conversation-path`,
  `/fork`, local-only MCP/plugins/skills (`/btw` [consumer], `/rewind`, `/diff` shipped in `cli 1.6.0–1.6.3`,
  lagging `remote-agents.md`). Pass `[skip-interview]` when grill-me already finalized scope. Metadata defaults to
  `~/teamwork_projects/{PROJECT_NAME}` (`cli v1.5.5+` uses app data, Cloud Hub `2.43.x` writes `.agents/teamwork/`
  in-repo — keep `/.agents/teamwork/` gitignored). On Cloud VMs, `/opt/antigravity/bin/gh` and env secrets work
  across subagents; MCP/app OAuth tools (and `attach_project_resource`) stay in the parent session. If `gh pr`
  writes hit GraphQL `403`, fall back to REST (`gh api -X POST repos/<owner>/<repo>/pulls` or
  `PUT .../pulls/<N>/merge -f merge_method=squash`).
- **Mac:** `gh pr checks --watch`, plain `gh`.
- **`/automation`:** Auto-denied unapproved actions, least-privilege `agent_permissions` (no wildcards), one
  deliverable.
- **Non-PR (local-excluded):** Omit branch/PR/CI/merge steps; `git status --short --untracked-files=all` starts
  and ends empty; list git-excluded owned paths; never patch tracked upstream files, `.git/info/exclude`,
  `site-packages/`, global venvs, or bundled apps; survive `git pull --ff-only`/`uv sync`/`npm ci`; prefer public
  APIs + defensive `getattr`; use native file readers when pre-tool hooks guard paths; check offline `TZ=UTC` +
  local TZ + Bash 3.2 `set -euo pipefail` where relevant; no live external mutations.

## 5. Safe Self-Update (Fail-Open)

On explicit `"update prompt-architect"` (or an optional non-blocking check):

1. Fetch `https://raw.githubusercontent.com/imranique/prompt-architect/main/skills/prompt-architect/SKILL.md` over
   HTTPS only. **Fail open silently** if offline, DNS fails, or the network sandbox (`allowed_hosts`) blocks it.
2. Validate the fetched file parses with frontmatter `name: prompt-architect` and a valid `Version:` header before
   proposing anything; abort with a brief warning if malformed.
3. Summarize version delta and changes, then ask for user confirmation before calling `update_skill` or
   `save_skill` (or print the raw HTTPS URL if neither tool is available).

## 6. Optional Prompt Retro

Tier 2/3 runs with **non-empty lessons only** (skip Tier 1). Draft 3 PII-free bullets (`Stale/ambiguous line`,
`Missed pre-flight blocker`, `Unused ceremony / native replacement` + repo/surface; zero secrets, emails, home
paths, or Doc URLs):

- **Configured (`$PROMPT_RETRO_REPO` as `owner/repo` AND `$PROMPT_RETRO_TOKEN` or `$AGENT_SKILLS_ISSUES_TOKEN`):**
  Validate `owner/repo` strictly, then `POST https://api.github.com/repos/$PROMPT_RETRO_REPO/issues` via Python
  `urllib` or `curl -sS -o /dev/null -w '%{http_code}' -H @-` (stdin headers; never `-v`/`set -x`/argv token) with
  `Authorization: Bearer <token>`, `Accept: application/vnd.github+json`, `Content-Type: application/json`,
  `X-GitHub-Api-Version: 2022-11-28`, and JSON `title`/`body`/`labels: ["prompt-retro"]`. Never echo or log the
  token. Require HTTP `201`; on HTTP `401`/`403` fail loudly with **no** fallback to `gh`.
- **Unset (default):** Output the 3 clean PII-free retro bullets directly in chat.
