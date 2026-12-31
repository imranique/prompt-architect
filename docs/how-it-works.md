# How Prompt Architect Works

This guide walks through every phase of `/prompt-architect` with concrete examples, from reading your repo rules to emitting a single copy-paste prompt. For a quick overview and install instructions, see the [README](../README.md).

## Contents

1. [Phase 1 — Inspect repo rules, files & environment](#phase-1--inspect-repo-rules-files--environment)
2. [Phase 2 — Pick the prompt strategy](#phase-2--pick-the-prompt-strategy)
3. [Phase 3 — Right-size with Tiers 1, 2, and 3](#phase-3--right-size-with-tiers-1-2-and-3)
4. [Phase 4 — Surface & environment checks](#phase-4--surface--environment-checks)
5. [Phase 5 — Batched `/plan /grill-me` interview](#phase-5--batched-plan-grill-me-interview)
6. [Phase 6 — Final prompt block & invariants](#phase-6--final-prompt-block--invariants)
7. [Phase 7 — Safe, fail-open self-update](#phase-7--safe-fail-open-self-update)
8. [Phase 8 — Optional `prompt-retro` setup](#phase-8--optional-prompt-retro-setup)

---

## Phase 1 — Inspect repo rules, files & environment

Prompt Architect never edits your project code during drafting. First, it runs fast, read-only checks to ground the prompt in facts instead of guesses:

- **Standing rules:** `AGENTS.md`, `GEMINI.md`, `.agents/rules/*`, `.agents/skills/*/SKILL.md`, and plugin rules.
- **CI workflows & configs:** `.github/workflows/*` (flagging push-to-`main` auto-deploy or migration triggers), lockfiles (`npm ci`), Python/Node version floors, timezone parity (`TZ=UTC` + local TZ), and optional secret jobs that exit `0`.
- **Pertinent source files:** Reads the actual modules, tests, and config files involved so paths, symbols, flags, and error strings are verified before writing the prompt.
- **Git & auth state:** Checks `git status`, active worktrees, `git log` (for resuming multi-PR work), non-login `PATH`, `gh auth status`, and read-only MCP/OAuth state.
- **Live-grounding (Tier 2/3):** Confirms every cited subdirectory path, function name, delimiter, guard ordering, and external URL resolves. Prefers script-generated metrics (`git rev-parse`, `sha256sum`, test JSON) over hand-typed counts.

### Worked example — Inspection notes before drafting

Suppose you ask: *"Add a `--dry-run` flag to our invoice export script."*

Instead of inventing flags or test paths, Prompt Architect checks:

1. `AGENTS.md` → sees `"run pytest with TZ=UTC and open PRs on feature branches; squash-merge only"`.
2. `.github/workflows/ci.yml` → sees Python `3.10–3.12` matrix and `ruff check .`.
3. `scripts/export_invoices.py` → finds `def export_batch(rows, dest):` already exists, with no `--dry-run` argument yet.
4. `git status` → clean on `main`, synced with `origin/main`.

Those verified facts go straight into the prompt—zero invented paths, zero missed CI checks.

---

## Phase 2 — Pick the prompt strategy

Before writing a single line of the final prompt, Prompt Architect chooses one of two strategies (and asks you to confirm whenever the choice is ambiguous):

| Strategy | Best for | What Prompt Architect specifies | What the executing agent decides |
|---|---|---|---|
| **Prescriptive / specific** | Clear, narrow bugs, config edits, well-known API tweaks | Exact file paths, symbol names, invariants, edge cases, and exact verification commands | Minor implementation syntax inside the given boundaries |
| **Outcome / execution-strategy** | Ambiguous features, cross-cutting refactors, exploratory debugging | *How* to investigate, plan, verify, handle blockers, and stop | *What* architecture, files, and edits best satisfy the outcome |

### Side-by-side worked example

**Task A (Prescriptive):** *"Fix the empty-input crash in `parse_amount()`."*

Because the repo inspection confirmed a single function and clear expected error type, Prompt Architect emits a **prescriptive** prompt:

```markdown
Strategy: Prescriptive (narrow fix in one verified helper).

1. Open `src/money.py` and inspect `parse_amount`.
2. Raise `ValueError("amount cannot be empty")` on `""` or whitespace-only strings before calling `Decimal()`.
3. Add unit tests for `""`, `"   "`, and `"12.50"` in `tests/test_money.py`.
4. Run `pytest tests/test_money.py` and `ruff check src/money.py tests/test_money.py`.
5. Stop before opening a PR if existing callers expect `None`.
```

**Task B (Outcome / Delegate-Planning):** *"Our dashboard slows down when a team has 5,000+ rows. Fix it."*

We do not yet know if the bottleneck is SQL N+1 queries, JSON serialization, or DOM rendering. Guessing exact edits upfront would send the agent down the wrong path. Prompt Architect emits an **outcome / execution-strategy** prompt:

```markdown
Strategy: Outcome / execution-strategy (root cause is not yet profiled).

Goal: Keep the team dashboard responsive with 5,000+ rows without changing visible behavior or API contracts.

1. Investigate first: profile API latency, DB query count, and client render time using synthetic local data.
2. Share a brief root-cause note and a minimal fix plan before editing production code.
3. Implement the smallest fix at the source of the bottleneck (no speculative caching layers or unrelated refactors).
4. Verify with before/after timing numbers, existing tests, and a regression test for the 5,000-row case.
5. Hard stop: do not run database migrations on shared or production environments.
```

---

## Phase 3 — Right-size with Tiers 1, 2, and 3

Adding heavy multi-agent workflows to a two-line typo fix wastes time and tokens. Prompt Architect sizes every prompt into one of three tiers:

| Tier | Typical task | Orchestration | Branch / PR rules | Retro |
|---|---|---|---|---|
| **Tier 1** | Typo, tiny bug, doc tweak, quick script check | Plain prompt only (no `/goal`, `/boost`, `/swarm`, `/run-workflow`, `/teamwork`) | Optional; keep minimal | Skipped |
| **Tier 2** | Single-PR feature or focused multi-file fix | `Orchestrator`, `/run-workflow`, cold review, or standalone `/teamwork` (paid plans) | Include `"single scoped PR, keep it focused"` for the lighter iterative path | Only if non-empty lessons |
| **Tier 3** | Multi-PR campaign, migration, major split | Auto-resume via `git log`, clean handoff between merged PRs | Branch fresh off `origin/main`; never `git checkout main` in a linked worktree; never push `main` | Only if non-empty lessons |

### Worked sizing examples

- **Tier 1:** *"Update the copyright year in `LICENSE` to 2026."* → Plain 4-line prompt. No grill-me needed. No `/teamwork`.
- **Tier 2:** *"Add retry backoff to `webhook_client.py` with tests."* → Grilled once for retry cap/jitter, then a single-PR prompt with `"single scoped PR, keep it focused"` and CI check commands.
- **Tier 3:** *"Split a monorepo package into two repos with independent CI and a v1.0.0 release."* → Multi-PR campaign with explicit resume checks (`git log`), fresh branches off `origin/main`, red-team review cap (3 rounds), and hard stop before publishing.

---

## Phase 4 — Surface & environment checks

Antigravity surfaces have real differences. Prompt Architect notes the target surface right *above* the final prompt block and adjusts commands accordingly:

| Surface | Key quirks baked into the prompt |
|---|---|
| **App** | Names the target workspace; reminds you to turn line-1 slash commands into UI chips (`/` → `Tab`/`Enter`); confirms the preset fits `/goal`. |
| **CLI (`agy -p`)** | Uses `--sandbox`, `--print-timeout <dur>`, and `--output-format json`; checks `stderr`/output for logged blocked actions (exit code can still be `0`); omits UI-chip notes. |
| **Cloud / `/teamwork`** | No `/boost` (local/IDE only) and no `/swarm` worktrees (local/Remote Control only). Remote Agents run on personal plans (`hub 2.43.0+`, default `Always proceed (Turbo)`, no `Auto`). CLI `--remote-agent` excludes `--print`, `--conversation-path`, `/fork`, and local-only MCP/plugins/skills (note: `/btw` [consumer], `/rewind`, and `/diff` shipped in `cli 1.6.0–1.6.3`, ahead of some docs). Adds `[skip-interview]` when grill-me already settled scope. Keeps `/.agents/teamwork/` gitignored (`cli v1.5.5+` writes app data; Cloud Hub `2.43.x` writes in-repo). On Cloud VMs, `/opt/antigravity/bin/gh` and env secrets work across subagents while MCP/app OAuth tools (and `attach_project_resource`) stay in the parent session. Falls back to REST if `gh pr` writes hit GraphQL `403` (`gh api -X POST repos/<owner>/<repo>/pulls`, `PUT .../pulls/<N>/merge -f merge_method=squash`). |
| **Mac** | Uses plain `gh` and `gh pr checks --watch`. |
| **`/automation`** | Unapproved actions are auto-denied; uses least-privilege `agent_permissions` (no wildcards); aims for one clear deliverable per run. |
| **Non-PR (local-excluded)** | Drops branch/PR/CI/merge steps; verifies `git status --short --untracked-files=all` starts and ends empty; lists git-excluded owned paths; never edits tracked upstream files, `.git/info/exclude`, `site-packages/`, global venvs, or bundled apps; survives `git pull --ff-only`/`uv sync`/`npm ci`; checks Bash 3.2 `set -euo pipefail` where relevant; makes zero live external mutations. |

---

## Phase 5 — Batched `/plan /grill-me` interview

For Tier 2/3 tasks and ambiguous Tier 1 tasks, Prompt Architect talks through open decisions *before* emitting the prompt.

- **Native path:** Uses `/plan /grill-me <task>`, which asks related questions in batched rounds (`cli 1.6.2+`).
- **Fallback:** Walks unresolved branches one question at a time via `ask_question`, placing the `(Recommended)` option first.
- **Skip rule:** Skips only for clear Tier 1 tasks (no blockers or conflicts) or when you explicitly say `"skip grill-me"` (noted in 1–2 lines).

Four decision branches are checked:

1. **Strategy & repo conflicts** — Confirm prescriptive vs. outcome strategy and flag any rule/CI conflicts found in Phase 1.
2. **Environment blockers** — Missing tools on `PATH`, wrong checkout/worktree, auth/MCP mismatches, or preset limits.
3. **Scope, stop line & effort** — What is explicitly out of scope, where to stop, and which model/mode fits (`Orchestrator`, `Gemini Neon`/`Helium`, `/run-workflow`, `/teamwork`).
4. **Grounding** *(Tier 2/3, non-code, specialized)* — Primary standard → 3–5 verifiable criteria, relevant domain skills, and a rubric/fact-check validator when unit tests don't apply.

### Worked interview exchange

```text
Prompt Architect (batched round):
1. Strategy: Use Prescriptive (Recommended — narrow fix in `src/billing/export.py`) or Outcome?
2. Empty batch behavior for `--dry-run`: Print `0 invoices` and exit 0 (Recommended), or exit non-zero?
3. Stop line: Open PR and wait for CI (Recommended), or stop at local commit only?
```

Once answered, every choice is locked into the generated prompt—no lingering guesswork.

---

## Phase 6 — Final prompt block & invariants

Prompt Architect emits **one copy-paste Markdown block** (using a 4-backtick outer fence whenever the prompt itself contains triple-backtick blocks). Slash commands sit on **line 1**, and the short surface note sits right **above** the block.

### Core invariants (embedded only when relevant)

- **Fix the cause:** Reject scattered patches when a single invariant at the source solves it.
- **Hard stop:** Name what the agent must *not* do (no unapproved prod deploys, cloud mutations, or secret writes).
- **Never stack orchestrators:** Never combine `/boost`, `/swarm`, `/run-workflow`, and `/teamwork`—and never stack `/goal` with `/teamwork` or add a manual red-team on top of `/teamwork` (it already runs its own Critic, Challenger, Auditor, and Success Auditor).
- **No `sleep` polling:** Use `gh pr checks --watch` locally, or `gh run list --branch <b> --limit 5` + `gh run watch <run-id> --exit-status` in Cloud or on GraphQL `403`.
- **Timezone & offline parity:** Run `TZ=UTC` and local TZ tests offline whenever dates, formatting, or scripts are involved.
- **Anti-rubber-stamp review:** `"LGTM"` is invalid. Reviews must cite hunks, invariants, test IDs, severity, repro, and `file:line`, and cap at **3 red-team rounds** (stopping on zero blockers or oscillation).
- **Context hygiene:** Keep prompts focused with `@`-mentions, `/btw`, `/fork`, and `/compact`.

### Worked output block

Surface note (above the block): *Cloud / `/teamwork` — `[skip-interview]` applied; keep `/.agents/teamwork/` gitignored; REST fallback if `gh pr` hits GraphQL `403`.*

````markdown
[skip-interview]
Goal: Add `--dry-run` to `scripts/export_invoices.py` without changing default export behavior.
Strategy: Prescriptive. Single scoped PR, keep it focused.

Context (verified read-only):
- Standing rules: `AGENTS.md` (squash-only PRs, `TZ=UTC` test pass required).
- CI: `.github/workflows/ci.yml` runs Python `3.10–3.12` and `ruff check .`.
- Target function: `export_batch(rows, dest)` in `scripts/export_invoices.py`.

Requirements:
1. Add `--dry-run` flag to the CLI parser; print the exact count of rows that would be written and skip file writes.
2. Empty input under `--dry-run` prints `0 invoices` and exits `0`.
3. Add offline unit tests in `tests/test_export_invoices.py` covering non-empty, empty, and default (non-dry-run) runs.

Verification:
- `ruff check scripts/export_invoices.py tests/test_export_invoices.py`
- `TZ=UTC pytest tests/test_export_invoices.py`
- `TZ=America/Los_Angeles pytest tests/test_export_invoices.py`

Stop & CI:
- Open one PR on a new branch off `origin/main`. Never push to `main`.
- Watch CI with `gh run list --branch <branch> --limit 5` and `gh run watch <run-id> --exit-status` (no `sleep` loops).
- If `gh pr create` hits GraphQL `403`, use `gh api -X POST repos/<owner>/<repo>/pulls`.
- Stop after CI is green and report the PR URL and test output. Do not merge.
````

---

## Phase 7 — Safe, fail-open self-update

When you say `update prompt-architect` (or during an optional non-blocking check):

1. **HTTPS fetch only:** Requests `https://raw.githubusercontent.com/imranique/prompt-architect/main/skills/prompt-architect/SKILL.md`.
2. **Fail open silently:** If you are offline, DNS fails, or a sandbox (`allowed_hosts`) blocks the host, it exits quietly and never interrupts your work.
3. **Validate before proposing:** Parses the downloaded file to confirm frontmatter `name: prompt-architect` and a valid `Version:` header. Malformed files are rejected with a short warning.
4. **Confirm before saving:** Summarizes the version change and asks for your approval before updating via `update_skill` / `save_skill`. If those tools are not available in your session, it prints the raw HTTPS URL so you can inspect and copy it yourself.

---

## Phase 8 — Optional `prompt-retro` setup

After Tier 2 or Tier 3 runs that produce genuinely useful lessons (never Tier 1), Prompt Architect drafts 3 PII-free bullets:

- **Stale/ambiguous line**
- **Missed pre-flight blocker**
- **Unused ceremony / native replacement**

No secrets, tokens, raw emails, personal home paths, or Doc URLs are ever included.

### Default mode (zero setup)

If no retro environment variables are set, Prompt Architect prints the 3 clean bullets straight in chat. Nothing leaves your session.

### Optional GitHub Issues mode

To save those bullets as `prompt-retro` issues in your own repository:

1. Create a **fine-grained GitHub personal access token** scoped to **one repository** with **Issues: Read and write** permission only (no code write, no workflow write).
2. Create the `prompt-retro` label in that repository.
3. Set two environment variables in your shell or Remote Agent environment:
   - `PROMPT_RETRO_REPO`: `owner/repo` (strictly validated; no URLs or extra path segments).
   - `PROMPT_RETRO_TOKEN`: your Issues-only token (`AGENT_SKILLS_ISSUES_TOKEN` is also supported as an alias if already configured).

When configured, Prompt Architect sends a direct `POST https://api.github.com/repos/$PROMPT_RETRO_REPO/issues` request via Python `urllib` or `curl -H @-` (keeping the token out of process arguments and logs, never using `-v` or `set -x`). It checks for HTTP `201`, and fails loudly on HTTP `401`/`403` without falling back to `gh`.

---

Back to [README](../README.md).
