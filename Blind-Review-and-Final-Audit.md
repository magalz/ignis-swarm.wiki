# Blind Review and Final Audit

`ignis-swarm` v2.0.0 uses a **two-level verification architecture** (`ignis-review`) to prevent confirmation bias, scope creep, and Goodharted tests. The plugin bundles **4 agents**: `@verifier`, `@blind-edge-hunter`, `@acceptance-auditor` and `@doc-auditor`.

---

## 1. Level 1: Per-Task `@verifier`

Paired with every 2-4 coding workers during Phase 2. A nuclear task is **not** done until `@verifier` posts `PASS` on the `/swarm` board after verifying:

1. **Scope check:** `git diff --name-only` touches **only** the worker's assigned files.
2. **BDD + TDD proof:** real Red to Green evidence exists and every `Given / When / Then` scenario has a behavioral test.
3. **Anti-cheat / anti-mock check:** no over-mocked internal units, weak or tautological assertions, skipped tests, or weakened pre-existing assertions.
4. **Code hygiene:** zero narrative inline comments and no YAGNI bloat.
5. **Independent execution:** `@verifier` runs the real test/build command itself and reports `PASS | ISSUES | BLOCKED` plus factual observed coverage %.

In `/swarm`, name it `verifier-N` and give it an explicit `model`. The gate refuses a worker without a model, and refuses a verifier on a model that reviews refuse (see [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]]).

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

- `blind-edge-hunter` has **no file viewer** (no `view_file`) and `inheritMcp: false`. Its `run_command` is meant for `git diff` only (`--text` for a file that the change marks as binary), and it is instructed (not technically prevented) to stay inside the diff — which is why headless execution (`run-blind-review.mjs`) provides stronger diff-only isolation.
- `acceptance-auditor` has `view_file` and `inheritMcp: true` to verify the approved plan, project trackers, and `docs/{adr,bdr}/`.
- **Reviewer models:** among Gemini models only Neon and Carbon may review. Hydrogen, Helium, Orchestrator, other Gemini families and the bare aliases `pro` and `flash` are refused; models of other families, such as Claude and GPT, pass. This rule covers reviews, not planning or coding. It is enforced in `scripts/lib/review-chain.mjs`, onboarding, all three review runners, and the `PreToolUse` gate ([ADR-026](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-026-reviewer-model-policy.md)).

### What it hunts
1. **Logic & invariant bugs:** off-by-one errors, inverted conditions, broken error propagation, missing state transitions, silent data loss.
2. **Edge cases & integration seams:** null/empty/zero/max inputs, partial failures, non-idempotent retries, race conditions, cross-file contract mismatches.
3. **Test cheating / Goodhart artifacts:** over-mocking, tautological assertions, skipped tests, tests that still pass if core logic is inverted.
4. **Policy violations:** narrative inline comments, `TODO`/`FIXME`, unjustified suppression pragmas.

---

## 4. Configurable Review Fallback Chains (`reviewRouting`)

Chosen during `/ignis-onboarding` (stored in `onboarding.json` under `reviewRouting` and `planReview`). Instead of a single external CLI plus a binary native fallback, `ignis-swarm` uses an ordered **1–5 step fallback chain** (`strategy: "chain"`, `fallbackChain: [{ provider, model, effort }, ...]`) across `claude`, `codex`, `agy` and the worker providers `deepseek`, `openrouter`, `opencode`, `commandcode` and `anthropic` ([ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md)).

### Review steps on a worker provider
A step such as `{ "provider": "commandcode", "model": "deepseek/deepseek-v4.1-flash", "effort": "max" }` runs that model with your own key, and the provider bills each review. Workers can stay off: a review step needs only the key.
- `model` is required. `effort` must be a level of that model, and is required when the model has levels.
- Saving a chain checks these steps against the model list of the provider. A step that cannot be checked (no key, no network) is saved with a notice.
- The step runs `agy` with the isolation of an `agy` step, through a gateway of its own. The runner runs it itself, also inside `/swarm`.
- OpenRouter, OpenCode and Anthropic are not tested with a real account. See [ADR-060](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-060-claude-format-and-reviewers-on-the-users-keys.md).

### Built-in Presets & Custom Chains
- **External CLI -> Internal Quota Claude -> Gemini Neon High** (3 steps, e.g. `claude` or `codex` → `agy/claude-opus-5-5-medium` → `agy/gemini-4-neon-high`)
- **Internal Quota Claude -> Gemini Neon High** (2 `agy` steps)
- **External CLI -> Gemini Neon High** (2 steps)
- **Gemini Neon High only** *(default)*: `[{ provider: "agy", model: "gemini-4-neon-high", effort: null }]`
- **Custom fallback chain:** any 1–5 ordered steps across `claude`, `codex`, `agy` and the worker providers. The chains can also be set on the Settings tab of the Ignis Workers panel.

### Validation & Legacy Compatibility
- Every model slug must match `^[A-Za-z0-9][A-Za-z0-9._:/-]{0,63}$` (blocks leading `-` flag injection).
- Refused reviewer models are rejected in saved chains, CLI flags, and the `PreToolUse` gate. The check reads the model name. Carbon is allowed with a cost notice: it reviews about as well as Neon and costs much more (Neon (high) matches Carbon (high) at less than half the cost per task, Artificial Analysis, 2026-11-18).
- `effort` on `claude` and `codex` steps is `low|medium|high|xhigh|max`. A `claude` step without one uses `medium`; a `codex` step without one leaves it to the Codex settings ([ADR-062](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-062-codex-effort.md)). `agy` steps take no `effort` and require an explicit model slug.
- **Legacy v1.x configs** (`antigravity_gemini_only`, `antigravity_first`, `headless_always`) continue working on `version: 1` via deterministic translation to chains that include `agy/gemini-4-neon-high`, and `SessionStart` emits a one-line migration notice until onboarding is re-saved.
- **Damaged settings** ([ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md)): a damaged `reviewRouting` or stored chain (invalid step, refused model, too many steps) leaves Phase 4 unconfigured. No step is dropped and no default chain is used. A damaged `planReview` chain makes Phase 0 `blocked`. Run `/ignis-onboarding` to choose again; a save that keeps the damaged chain is refused with `not saved:`.

---

## 5. Headless & Hybrid Runners (`run-blind-review.mjs` & `run-acceptance-review.mjs`)

Both Phase 4 reviewers share the same fallback-chain engine (`scripts/lib/review-chain.mjs` + `scripts/lib/headless-cli.mjs`) and support **hybrid execution**:
- **Standalone (`--execution-context standalone`, default):** runs every step (`claude`, `codex`, `agy` and worker providers) headlessly in order until one returns a verdict (see the verdict contract below).
- **Inside `/swarm` (`--execution-context swarm`):** runs external CLI steps (`claude`/`codex`) and worker provider steps headlessly; when execution reaches an `agy` segment, returns `{ "swarmHandoff": true, "swarmSteps": [...], "nextResumeIndex": ... }` and persists a `swarm_handoff` review state with `allowedSwarmModels` so the Coordinator can spawn a native `/swarm` worker on an explicit allowed slug, never with `fork`. If that `/swarm` segment fails and non-`agy` steps remain later in the chain, the Coordinator resumes the runner with `--start-index <nextResumeIndex>`. A handoff with a `stateError` was not recorded, and the gate will not accept the worker.

```bash
# Phase 4 blind diff review (standalone or inside /swarm)
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto [--execution-context swarm] --json

# Phase 4 acceptance & audit review (auto-loads .ignis-swarm/active/plan.md when --plan is omitted)
node <plugin-root>/scripts/run-acceptance-review.mjs --base <base-sha> --backend auto [--plan <plan.md>] [--checks <file>] [--execution-context swarm] --json

# Resume remaining chain steps after a failed /swarm segment
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto --execution-context swarm --start-index <n> --json

# Smoke-test any provider (agy and worker providers need --model; spends real usage)
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend agy --model gemini-4-neon-high
```

### Flags
- `--base <git-ref>`: base for `git diff <base>...HEAD` (required whenever a diff is collected; not needed for `--smoke-test`).
- `--cwd <dir>`: repository directory (default: the current directory).
- `--plan <file>` *(acceptance runner only)*: explicit plan file (max 512 KiB); a relative path is resolved against `--cwd`. When omitted, auto-loads `.ignis-swarm/active/plan.md` after verifying `lstatSync`/`realpathSync` containment inside `repoRoot`.
- `--checks <file>` *(acceptance runner only)*: the commands a `claude` step may run (see below).
- `--backend <auto|claude|codex|agy|deepseek|openrouter|opencode|commandcode|anthropic>`: routing mode (default `auto`). `--backend native` exits 1. A provider backend without `--model` needs exactly one step of that provider in the chain.
- `--execution-context <standalone|swarm>`: standalone headless execution (default) vs hybrid `/swarm` handoff for `agy` segments.
- `--start-index <n>`: resume index when continuing after a failed `/swarm` handoff segment.
- `--model <name>`, `--effort <level>`: overrides (a refused reviewer model exits 1; `--model` cannot be combined with `--backend auto` on a multi-step chain). With `--backend auto`, `--effort` changes the `claude` and `codex` steps.
- `--timeout-ms <ms>`: time limit of one step. Default `180000` for a review (a `claude` acceptance step adds the limits of all checks), `45000` for `--smoke-test`.
- `--json`: structured output including `attempts`, `verdict`, `swarmHandoff`, `swarmSteps`, `nextResumeIndex`, and `blocked`.
- `--smoke-test`: requires an explicit `--backend` (`agy` and worker providers also need `--model`, and a provider model with levels needs `--effort`); sends a one-word prompt and prints `{ "ok": ..., "backend", "model", "output", "stderr" }`. It exits 0 even when `ok` is false, so read the JSON.

The environment variables `IGNIS_CLAUDE_CMD`, `IGNIS_CODEX_CMD`, `IGNIS_AGY_CMD` and `IGNIS_REVIEW_MAX_DIFF_BYTES` (default 20 MiB) are listed on [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]].

### How isolation & safety work
- **Blind review (`run-blind-review.mjs`):**
  - **Claude Code:** diff on stdin, `--tools ""`, no setting sources, slash commands disabled, `--strict-mcp-config` with an empty MCP config, and no session persistence.
  - **Codex CLI:** `exec --sandbox read-only` with `approval_policy=never`, in an isolated empty temp `cwd`, with prompt + diff on stdin.
  - **Worker provider:** the same as `agy`; `agy` gets a token for that step, not your provider key.
  - **Antigravity (`agy`):** stream-json headless mode with a temporary `--settings` file denying all tools and an empty temporary `cwd`.
  - **Empty diff:** a zero-byte diff returns `blocked: true` with no verdict and a `reason` that names `--base`; no CLI is started (the state record is `empty`).
- **Acceptance review (`run-acceptance-review.mjs`):**
  - Runs in the real repository `cwd`. `claude`: `--restricted` (Claude Code 2.1.248 or later), `--tools Read,Grep,Glob` and no shell; a server made for that review gives `git_log`, `git_show` and `run_check` ([ADR-038](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-038-claude-reviewer-without-shell.md)). `codex`: `--sandbox read-only`. `agy` and worker providers: `--sandbox`, denying `write_file(*)`, `mcp(*)`, `execute_url(*)`, `read_url(*)`; a command that asks to leave the sandbox is refused ([ADR-059](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-059-no-command-leaves-the-sandbox.md)). On Windows these commands cannot write in the repository, so a check that writes files fails there.
  - **Working-tree immutability guard:** captures `snapshotWorkingTree` (`HEAD`, `git status --porcelain`, and bounded diff hash) before and after every step. If a reviewer modifies tracked/untracked files or creates a commit, the chain aborts immediately (`abort: true`, `mutatedWorkingTree: true`) and records `blocked` without falling through.
  - **Empty diff with a plan:** does **not** short-circuit when `planPath` is present, so plan compliance is still audited; when both `planPath` is null and `diffBytes === 0`, no reviewer runs and the result is `blocked: true` (state record `empty`).
  - **Checks for a `claude` step:** `--checks <file>` names JSON such as `{"checks":[{"name":"test","command":["npm","test"],"timeoutMs":600000}]}`. `command` is the program and then each argument, not a shell line. `timeoutMs` is optional (default 120000, at most 1800000). Git must not track the file. Without it, the reviewer cannot run tests and says so. Each check runs the code under review with your rights and without a sandbox ([SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md)).
- **Untrusted input:** every headless run puts the diff or plan between `BEGIN` and `END` lines that carry a random token made for that call, and tells the reviewer to treat the block as data ([ADR-030](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-030-headless-reviewer-isolation.md)).
- **What the diff may not show:** new folders that are git repositories of their own are not read; the result lists them in `nestedRepos`. See [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md) for submodules and files marked as binary.
- **Masking:** known secret values and common secret shapes are masked in failure reasons, stored output and run records. The answer of a review that succeeds is not changed. These are filters, not a guarantee.
- **Hook isolation:** an `agy` headless prompt starts with `[ignis-swarm:headless-review]`, so the plugin's `SessionStart`, `PostInvocation` and `Stop` hooks stand down in that session. `PreToolUse` and `PostToolUse` still apply.
- **Verdict contract** ([ADR-028](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-028-strict-review-verdict.md)): a headless runner approves only when the last non-blank line is a clean `Status: PASS` (one bare closing code fence may follow it). Otherwise any `Status: ISSUES` line is `ISSUES`. Anything else is no verdict, which is not an approval. Missing verdicts, timeouts, missing binaries, non-zero exits, and a missing or refused provider key fall through to the next step; `attempts` gives the reason of each. If every step fails, the runner returns `blocked: true` and persists `blocked`. A cancel, or a working tree changed during an acceptance step, ends the review with no further step. For a `/swarm` reviewer, the Coordinator reads the `**Status:**` line of its report.
- **Unreadable `onboarding.json`:** a file that exists and cannot be read or parsed makes both runners return `blocked: true`, and the gate denies reviewers. A missing file means the defaults ([ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md)).

### Live Reviewer Telemetry & Cooperative Cancellation (`ADR-025`)
All three headless review runners (`run-plan-review.mjs`, `run-blind-review.mjs`, and `run-acceptance-review.mjs`) execute via `executeFallbackChainAsync` / `invokeCliAsync` (while preserving 100% backwards-compatible synchronous library exports) and surface live progress in the Ignis Workers panel (`ui://ignis-swarm/workers.html`):
- **Fail-open telemetry:** atomic `0o600` records under `<dataDir>/review-runs/<runId>.json` capture active fallback chain steps, redacted stdout/stderr stream chunks (4 KiB per-event cap, `400ms` throttled flushes), and terminal verdicts. An unwritable data directory never alters runner exit codes or output.
- **Cooperative cancel:** clicking **Cancel** in the panel (or calling `worker_cancel` on `reviewer:<runId>`) writes an atomic `<runId>.cancel` file and marks the run `cancelled` (a run that finished in the meantime keeps its verdict). No signal is sent to any process ([ADR-048](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-048-cancel-sends-no-signal.md)). Inside the runner, `watchCancel` sees the file, aborts the active child process tree, guarantees `finally` temp-dir cleanup, and halts the fallback chain immediately without advancing to step `i + 1`. For acceptance reviews, `verifyAcceptanceWorkingTree` still runs before exit so any pre-cancel mutation is caught.
- **Cost:** a step on a worker provider shows an estimate on its own card when the review ends (`no estimate` when the price is not known), never in the totals. Steps on `claude`, `codex` and `agy` report `estimatedCostUsd: null`.

---

## 6. Role-Scoped Per-Workspace Review State

The runners are the only writers of review state; the `PreToolUse` gate is the reader.

- Separate directories per role so a blind diff review can never satisfy or overwrite an acceptance audit state (and vice versa):
  - `<dataDir>/blind-review/<sha256(key)>.json` (role `blind`)
  - `<dataDir>/acceptance-review/<sha256(key)>.json` (role `acceptance`)
- Valid statuses are `reviewed`, `empty`, `swarm_handoff`, and `blocked` (the legacy `"fallback"` status was removed in ADR-021).
- `swarm_handoff` records carry a validated, non-empty `allowedSwarmModels` list and are persisted **only** when `--backend auto` is used, every handoff model belongs to the configured chain, and any `--start-index` that skips a non-`agy` step is an accepted resume. A refused handoff is not recorded and the result carries a `stateError`.
- A handoff also stores `startIndex`, `nextResumeIndex` and a hash of the configured chain. A resume is accepted only when the stored record of that role has the same `HEAD` and chain hash, is at most **2 hours** old, and its `nextResumeIndex` or `startIndex` equals the requested index. The gate also treats a handoff recorded under another chain as missing ([ADR-029](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-029-resume-hybrid-review-chain.md)).
- A state is fresh for **10 minutes** and only while it matches the workspace's current `HEAD`: a new commit voids it.
- In a multi-root workspace, every git root needs a fresh state, and `reviewGateDecision()` fails closed (`allow: false`) if **any** root is `blocked`.

Full rules: [ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md), [ADR-008](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-008-per-workspace-review-state-and-verdict.md), and [ADR-005](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-005-headless-blind-review-runners.md).

---

## 7. Reviewer B: `@acceptance-auditor`

Runs via `scripts/run-acceptance-review.mjs` (using the same configured fallback chain and reviewer model rule) with access to the plan, the project's `trackers` from `ignis-project.mjs status --json` (none when `trackerSource` is `refused`), and `docs/{adr,bdr}/`:
1. Verifies every planned task, issue and BDD criterion is satisfied by code and passing behavioral tests.
2. Verifies cross-task integration seams hold together end to end.
3. Confirms every flagged `[ADR]`/`[BDR]` exists as its own file, is listed in `INDEX.md`, and is linked in the connected tracker (when `trackers` is non-empty and `trackerSource` is not `refused`).
4. Runs `/browser` verification on live UI flows whenever web/UI files changed.
5. In **Critical Mode** (auth, concurrency, persistence, billing), runs incremental mutation testing on the diff (`ignis-tdd-bdd`).

Unfixed Phase 4 findings (`LOW`, or any finding the user defers) are recorded once in the backlog by the coordinator from the main checkout (`ignis-project.mjs backlog add --title <t> --source review`, or one confirmed batch for a tracker destination). Workers never write the backlog directly.
