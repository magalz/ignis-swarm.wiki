# Blind Review and Final Audit

`ignis-swarm` v1.5.0 uses a **two-level verification architecture** (`ignis-review`) to prevent confirmation bias, scope creep, and Goodharted tests. The plugin bundles **4 agents**: `@verifier`, `@blind-edge-hunter`, `@acceptance-auditor` and `@doc-auditor`.

---

## 1. Level 1: Per-Task `@verifier`

Paired with every 2-4 coding workers during Phase 2. A nuclear task is **not** done until `@verifier` posts `PASS` on the `/swarm` board after verifying:

1. **Scope check:** `git diff --name-only` touches **only** the worker's assigned files.
2. **BDD + TDD proof:** real Red to Green evidence exists and every `Given / When / Then` scenario has a behavioral test.
3. **Anti-cheat / anti-mock check:** no over-mocked internal units, weak or tautological assertions, skipped tests, or weakened pre-existing assertions.
4. **Code hygiene:** zero narrative inline comments and no YAGNI bloat.
5. **Independent execution:** `@verifier` runs the real test/build command itself and reports `PASS | ISSUES | BLOCKED` plus factual observed coverage %.

---

## 2. Level 2: Slice-End 3-Lens Final Audit (Phase 4)

Run **once** after all coding waves and Phase 3 (`@doc-auditor` and the coordinator's project-brief refresh) finish, splitting 3 non-overlapping lenses across **2 isolated reviewers**:

| Reviewer | Lenses | Information Access |
| :--- | :--- | :--- |
| **Reviewer A: `@blind-edge-hunter`** | Blind Logic Hunting + Edge Case / Anti-Cheat Hunting | **Only the raw `git diff <base>...HEAD`.** No plans, issue trackers or author rationales. |
| **Reviewer B: `@acceptance-auditor`** | Acceptance + Cross-Task Integration + Audit Compliance | The approved plan, the opt-in issue tracker (MCP), and `docs/{adr,bdr}/`. |

---

## 3. The Four Agents

| Agent | Tools | MCP | Role |
| :--- | :--- | :--- | :--- |
| `@verifier` | `view_file`, `grep_search`, `find_by_name`, `run_command` | not inherited | Level 1 per-task check; never edits files |
| `@blind-edge-hunter` | `grep_search`, `find_by_name`, `run_command` | not inherited | Phase 4 Reviewer A |
| `@acceptance-auditor` | `view_file`, `grep_search`, `find_by_name`, `run_command` | inherited | Phase 4 Reviewer B |
| `@doc-auditor` | `view_file`, `grep_search`, `find_by_name`, plus the three file-writing tools (`write_to_file`, `replace_file_content`, `multi_replace_file_content`) | inherited | Phase 3 documentation (ADR/BDR trail) |

### The native `blind-edge-hunter` and `acceptance-auditor`
Defined in `agents/blind-edge-hunter.md` and `agents/acceptance-auditor.md`: both set `subagent: true`, `mainAgent: false`, `model: inherit`, `commandExecutionPolicy: sandbox`.

- `blind-edge-hunter` has **no file viewer** (no `view_file`) and `inheritMcp: false`. Its `run_command` is meant for `git diff` only, and it is instructed (not technically prevented) to stay inside the diff — which is why headless execution (`run-blind-review.mjs`) provides stronger diff-only isolation.
- `acceptance-auditor` has `view_file` and `inheritMcp: true` to verify the approved plan, project trackers, and `docs/{adr,bdr}/`.
- **Hard model ban:** neither `blind-edge-hunter` nor `acceptance-auditor` may run on `"pro"`, Hydrogen, or Gemini Pro Orchestrator models. This is enforced structurally across `scripts/lib/review-chain.mjs`, onboarding, all three review runners, and the `PreToolUse` gate ([ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md)).

### What it hunts
1. **Logic & invariant bugs:** off-by-one errors, inverted conditions, broken error propagation, missing state transitions, silent data loss.
2. **Edge cases & integration seams:** null/empty/zero/max inputs, partial failures, non-idempotent retries, race conditions, cross-file contract mismatches.
3. **Test cheating / Goodhart artifacts:** over-mocking, tautological assertions, skipped tests, tests that still pass if core logic is inverted.
4. **Policy violations:** narrative inline comments, `TODO`/`FIXME`, unjustified suppression pragmas.

---

## 4. Configurable Review Fallback Chains (`reviewRouting`)

Chosen during `/ignis-onboarding` (stored in `onboarding.json` under `reviewRouting` and `planReview`). Instead of a single external CLI plus a binary native fallback, `ignis-swarm` uses an ordered **1–5 step fallback chain** (`strategy: "chain"`, `fallbackChain: [{ provider, model, effort }, ...]`) across `claude`, `codex`, and `agy` ([ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md)).

### Built-in Presets & Custom Chains
- **External CLI -> Internal Quota Claude -> Gemini Neon High** (3 steps, e.g. `claude` or `codex` → `agy/claude-opus-5-5-medium` → `agy/gemini-4-neon-high`)
- **Internal Quota Claude -> Gemini Neon High** (2 `agy` steps)
- **External CLI -> Gemini Neon High** (2 steps)
- **Gemini Neon High only** *(default)*: `[{ provider: "agy", model: "gemini-4-neon-high", effort: null }]`
- **Custom fallback chain:** any 1–5 ordered steps across `claude`, `codex`, and `agy`.

### Validation & Legacy Compatibility
- Every model slug must match `^[A-Za-z0-9][A-Za-z0-9._:/-]{0,63}$` (blocks leading `-` flag injection).
- `pro`, Hydrogen, and Gemini Pro Orchestrator models are **rejected unconditionally** in schemas, CLI flags, and `PreToolUse` hooks.
- `effort` is allowed only on `claude` steps (`low|medium|high|xhigh|max`); `agy` steps require an explicit non-Hydrogen model slug.
- **Legacy v1.x configs** (`antigravity_gemini_only`, `antigravity_first`, `headless_always`) continue working on `version: 1` via deterministic translation to chains ending in `agy/gemini-4-neon-high` (never `pro`/Hydrogen), and `SessionStart` emits a one-line migration notice until onboarding is re-saved.

---

## 5. Headless & Hybrid Runners (`run-blind-review.mjs` & `run-acceptance-review.mjs`)

Both Phase 4 reviewers share the same fallback-chain engine (`scripts/lib/review-chain.mjs` + `scripts/lib/headless-cli.mjs`) and support **hybrid execution**:
- **Standalone (`--execution-context standalone`, default):** runs every step (`claude`, `codex`, and `agy`) headlessly in order until one returns a valid verdict (`Status: PASS` or `Status: ISSUES`).
- **Inside `/swarm` (`--execution-context swarm`):** runs leading external CLI steps (`claude`/`codex`) headlessly; when execution reaches an `agy` segment, returns `{ "swarmHandoff": true, "swarmSteps": [...], "nextResumeIndex": ... }` and persists a `swarm_handoff` review state with `allowedSwarmModels` so the Coordinator can spawn a native `/swarm` worker on an explicit allowed slug. If that `/swarm` segment fails and non-`agy` steps remain later in the chain, the Coordinator resumes the runner with `--start-index <nextResumeIndex>`.

```bash
# Phase 4 blind diff review (standalone or inside /swarm)
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto [--execution-context swarm] --json

# Phase 4 acceptance & audit review (auto-loads .ignis-swarm/active/plan.md when --plan is omitted)
node <plugin-root>/scripts/run-acceptance-review.mjs --base <base-sha> --backend auto [--plan <plan.md>] [--execution-context swarm] --json

# Resume remaining chain steps after a failed /swarm segment
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto --execution-context swarm --start-index <n> --json

# Smoke-test any provider (claude, codex, or agy with --model <slug>; spends real usage)
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend agy --model gemini-4-neon-high
```

### Flags
- `--base <git-ref>`: base for `git diff <base>...HEAD` (required whenever a diff is collected; not needed for `--smoke-test`).
- `--cwd <dir>`: repository directory (default: the current directory).
- `--plan <file>` *(acceptance runner only)*: explicit plan file (max 512 KiB). When omitted, auto-loads `.ignis-swarm/active/plan.md` after verifying `lstatSync`/`realpathSync` containment inside `repoRoot`.
- `--backend <auto|claude|codex|agy>`: routing mode (default `auto`). `--backend native` exits 1.
- `--execution-context <standalone|swarm>`: standalone headless execution (default) vs hybrid `/swarm` handoff for `agy` segments.
- `--start-index <n>`: resume index when continuing after a failed `/swarm` handoff segment.
- `--model <name>`, `--effort <level>`: single-step overrides (disallowed `pro`/Hydrogen models exit 1; `--model` cannot be combined with `--backend auto` on a multi-step chain).
- `--timeout-ms <ms>`: default `180000` for a review, `45000` for `--smoke-test`.
- `--json`: structured output including `attempts`, `verdict`, `swarmHandoff`, `swarmSteps`, `nextResumeIndex`, and `blocked`.
- `--smoke-test`: requires `--backend claude`, `codex`, or `agy` (with `--model <slug>` for `agy`); sends a one-word prompt and prints `{ "ok": ..., "backend", "model", "output", "stderr" }`. It exits 0 even when `ok` is false, so read the JSON.

The environment variables `IGNIS_CLAUDE_CMD`, `IGNIS_CODEX_CMD`, `IGNIS_AGY_CMD` and `IGNIS_REVIEW_MAX_DIFF_BYTES` (default 20 MiB) are listed on [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]].

### How isolation & safety work
- **Blind review (`run-blind-review.mjs`):**
  - **Claude Code:** diff on stdin, `--tools ""`, no setting sources, slash commands disabled, `--strict-mcp-config` with an empty MCP config, and no session persistence.
  - **Codex CLI:** `exec --sandbox read-only` in an isolated empty temp `cwd` with prompt + diff on stdin.
  - **Antigravity (`agy`):** stream-json headless mode with a temporary `--settings` file denying all tools, an empty temporary `cwd`, and untrusted-input boundary markers.
  - **Empty diff:** a zero-byte diff returns immediately without spawning a CLI (state `empty`).
- **Acceptance review (`run-acceptance-review.mjs`):**
  - Runs in the real repository `cwd` with read-only permissions (`claude`: `--tools Read,Grep,Glob,Bash` + `--disallowedTools Edit,Write,NotebookEdit`; `codex`: `--sandbox read-only`; `agy`: `--sandbox` denying `write_file(*)`, `mcp(*)`, `execute_url(*)`, `read_url(*)`).
  - **Working-tree immutability guard:** captures `snapshotWorkingTree` (`HEAD`, `git status --porcelain`, and bounded diff hash) before and after every step. If a reviewer modifies tracked/untracked files or creates a commit, the chain aborts immediately (`abort: true`, `mutatedWorkingTree: true`) and records `blocked` without falling through.
  - **Empty diff with a plan:** does **not** short-circuit when `planPath` is present, so plan compliance is still audited; short-circuits to `empty` only when both `planPath` is null and `diffBytes === 0`.
- **Verdict contract:** every reviewer must end with `Status: PASS` or `Status: ISSUES`. Missing verdicts, timeouts, missing binaries, or non-zero exits fall through to the next step; if every step fails, the runner returns `blocked: true` and persists `blocked`.

### Live Reviewer Telemetry & Cooperative Cancellation (`ADR-025`)
All three headless review runners (`run-plan-review.mjs`, `run-blind-review.mjs`, and `run-acceptance-review.mjs`) execute via `executeFallbackChainAsync` / `invokeCliAsync` (while preserving 100% backwards-compatible synchronous library exports) and surface live progress in the unified Mission Control panel (`ui://ignis-swarm/workers.html`):
- **Fail-open telemetry:** atomic `0o600` records under `<dataDir>/review-runs/<runId>.json` capture active fallback chain steps, redacted stdout/stderr stream chunks (4 KiB per-event cap, `400ms` throttled flushes), and terminal verdicts. An unwritable data directory never alters runner exit codes or output.
- **Cooperative PID-safe cancel:** clicking **Cancel** in the side panel (or calling `worker_cancel` on `review:<runId>`) writes an atomic `<runId>.cancel` sentinel, marks the run `cancelled`, and on POSIX sends graceful `SIGTERM` to `runnerPid` (excluding protected PIDs `<= 1`, `process.pid`, `process.ppid`). Inside the runner, `watchCancel` aborts the active child process tree, guarantees `finally` temp-dir cleanup, and halts the fallback chain immediately without advancing to step `i + 1`. For acceptance reviews, `verifyAcceptanceWorkingTree` still runs before exit so any pre-cancel mutation is caught.
- **Zero USD cost accounting:** external and chain reviewers always report `usage.estimatedCostUsd: null` and never contribute to `DeepSeek Est. USD` totals.

---

## 6. Role-Scoped Per-Workspace Review State

The runners are the only writers of review state; the `PreToolUse` gate is the reader.

- Separate directories per role so a blind diff review can never satisfy or overwrite an acceptance audit state (and vice versa):
  - `<dataDir>/blind-review/<sha256(key)>.json` (role `blind`)
  - `<dataDir>/acceptance-review/<sha256(key)>.json` (role `acceptance`)
- Valid statuses are `reviewed`, `empty`, `swarm_handoff`, and `blocked` (the legacy `"fallback"` status was removed in ADR-021).
- `swarm_handoff` records carry a validated, non-empty `allowedSwarmModels` list and are persisted **only** when `--backend auto` is used, no non-`agy` step was skipped via `--start-index`, and every handoff model belongs to the configured chain.
- A state is fresh for **10 minutes** and only while it matches the workspace's current `HEAD`: a new commit voids it.
- In a multi-root workspace, every git root needs a fresh state, and `reviewGateDecision()` fails closed (`allow: false`) if **any** root is `blocked`.

Full rules: [ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md), [ADR-008](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-008-per-workspace-review-state-and-verdict.md), and [ADR-005](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-005-headless-blind-review-runners.md).

---

## 7. Reviewer B: `@acceptance-auditor`

Runs via `scripts/run-acceptance-review.mjs` (using the same configured fallback chain, never `pro`/Hydrogen) with access to the plan, the project's `trackers` from `ignis-project.mjs status --json` (none when `trackerSource` is `refused`), and `docs/{adr,bdr}/`:
1. Verifies every planned task, issue and BDD criterion is satisfied by code and passing behavioral tests.
2. Verifies cross-task integration seams hold together end to end.
3. Confirms every flagged `[ADR]`/`[BDR]` exists as its own file, is listed in `INDEX.md`, and is linked in the connected tracker (when `trackers` is non-empty and `trackerSource` is not `refused`).
4. Runs `/browser` verification on live UI flows whenever web/UI files changed.
5. In **Critical Mode** (auth, concurrency, persistence, billing), runs incremental mutation testing on the diff (`ignis-tdd-bdd`).

Unfixed Phase 4 findings (`LOW`, or any finding the user defers) are recorded once in the backlog by the coordinator from the main checkout (`ignis-project.mjs backlog add --title <t> --source review`, or one confirmed batch for a tracker destination). Workers never write the backlog directly.
