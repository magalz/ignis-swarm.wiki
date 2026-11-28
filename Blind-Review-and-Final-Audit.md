# Blind Review and Final Audit

`ignis-swarm` v1.2.0 uses a **two-level verification architecture** (`ignis-review`) to prevent confirmation bias, scope creep, and Goodharted tests, plus an optional **Phase 0 plan review runner** (`scripts/run-plan-review.mjs`). The plugin bundles **4 agents**: `@verifier`, `@blind-edge-hunter`, `@acceptance-auditor` and `@doc-auditor`.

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

Run **once** after all coding waves and Phase 3 (`@doc-auditor`) finish, splitting 3 non-overlapping lenses across **2 isolated reviewers**:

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

### The native `blind-edge-hunter`
Defined in `agents/blind-edge-hunter.md`: `subagent: true`, `mainAgent: false`, `model: pro`, `commandExecutionPolicy: sandbox`, `inheritMcp: false`.

- It has **no file viewer** (no `view_file`) and no MCP. Its `run_command` is meant for `git diff` only.
- It is **instructed**, not technically prevented, to stay inside the diff. It never edits code.
- That is the reason a headless reviewer (below) is the stronger isolation: it receives the diff and nothing else.

### What it hunts
1. **Logic & invariant bugs:** off-by-one errors, inverted conditions, broken error propagation, missing state transitions, silent data loss.
2. **Edge cases & integration seams:** null/empty/zero/max inputs, partial failures, non-idempotent retries, race conditions, cross-file contract mismatches.
3. **Test cheating / Goodhart artifacts:** over-mocking, tautological assertions, skipped tests, tests that still pass if core logic is inverted.
4. **Policy violations:** narrative inline comments, `TODO`/`FIXME`, unjustified suppression pragmas.

---

## 4. `reviewRouting` Strategies

Chosen during `/ignis-onboarding` (stored in `onboarding.json`). Onboarding first asks whether you want an external cross-family reviewer at all; only a yes leads to the strategy and CLI questions.

| `reviewRouting.strategy` | Behavior | Enforced by a hook? |
| :--- | :--- | :--- |
| **`antigravity_gemini_only`** *(default)* | Always invokes the bundled native `blind-edge-hunter`. No external CLI needed. | No |
| **`antigravity_first`** | Invokes the native `blind-edge-hunter` first. When native quota runs out, runs the runner with `--backend auto --fallback` to use your configured headless CLI. | No: only a `SessionStart` notice |
| **`headless_always`** | Runs the headless reviewer first (`--backend auto`) to save native quota. The native `blind-edge-hunter` is allowed **only** after the runner reports `fallbackToNative: true`. | Yes: a `PreToolUse` gate denies the native reviewer without a fresh fallback state |

The hook does not make anyone run Phase 4. It reacts only when the native `blind-edge-hunter` is invoked under `headless_always` ([ADR-006](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-006-enforced-phase4-blind-review-routing.md), decision 1).

---

## 5. Headless Runner (`scripts/run-blind-review.mjs`)

```bash
# Auto-route according to onboarding.json
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto

# Fallback pass under antigravity_first (native quota ran out)
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto --fallback

# Print the native decision without spawning anything
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend native --json

# Check the CLI and your entitlement before a slice (spends real usage)
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend claude
```

### Flags
- `--base <git-ref>`: base for `git diff <base>...HEAD` (required whenever a diff is collected; not needed for `--smoke-test` or `--backend native`).
- `--cwd <dir>`: repository directory (default: the current directory).
- `--backend <auto|native|claude|codex>`: routing mode (default `auto`). Anything else exits 1 with `unsupported backend: <name>`.
- `--fallback`: lets `auto` under `antigravity_first` invoke the configured `headlessBackend`.
- `--model <name>`, `--effort <level>`: overrides (Claude defaults to `opus`; effort defaults to the saved `reviewRouting.effort`, else `high`).
- `--timeout-ms <ms>`: default `180000` for a review, `45000` for `--smoke-test`.
- `--json`: structured output instead of the raw review text.
- `--smoke-test`: requires `--backend claude` or `codex` (it exits 1 otherwise); sends a one-word prompt and prints `{ "ok": ..., "backend", "model", "output", "stderr" }`. It exits 0 even when `ok` is false, so read the JSON.

The environment variables `IGNIS_CLAUDE_CMD`, `IGNIS_CODEX_CMD` and `IGNIS_REVIEW_MAX_DIFF_BYTES` (default 20 MiB) are listed on [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]].

### How headless isolation works
- **Claude Code:** runs with the diff on standard input, **no tools** (`--tools ""`), no setting sources, slash commands disabled, `--strict-mcp-config` with an empty MCP config, and no session persistence. It sees only the diff.
- **Codex CLI:** runs with `exec --sandbox read-only` and the prompt plus diff on standard input. Its flags have not been verified against every release.
- **Empty diff:** a zero-byte diff returns at once without spawning a CLI (state `empty`).
- **Graceful fallback:** a missing binary, a timeout, a non-zero exit, a diff over the size cap, or output without a verdict makes the runner print `{ "useNative": true, "fallbackToNative": true, "reason": "..." }`, so the Coordinator can then use the native `blind-edge-hunter`. For example, with a bad `IGNIS_CLAUDE_CMD` the reason reads `CLI binary not found: <name>`.
- **Verdict contract:** the reviewer must end with one line, `Status: PASS` or `Status: ISSUES`. A reply with no such line is treated as a fallback, so a zero exit code alone never counts as a review.

---

## 6. Per-Workspace Review State

The runner is the only writer of the review state; the `PreToolUse` gate is the reader.

- One JSON file per git workspace root: `<dataDir>/blind-review/<sha256(key)>.json`. No shared marker, no lock.
- Status is `fallback` (the headless reviewer gave no verdict; native review allowed), `reviewed` (a verdict came back) or `empty` (empty diff).
- A state is fresh for **10 minutes** and only while it matches the workspace's current `HEAD`: a new commit voids it.
- Uncommitted edits made after a review do not void it. After a `fallback`, the native reviewer reads the live diff; after `reviewed` or `empty`, the gate's deny lists the runner command for each git root, to run again when files changed since that review.
- In a multi-root workspace every git root needs a fresh state, and native review is allowed only when at least one root is a `fallback`.
- The runner writes state only with `--backend auto`, or when `--backend` equals the configured `headlessBackend`. For example, `--backend claude` under the default strategy writes nothing.

Full rules: [ADR-008](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-008-per-workspace-review-state-and-verdict.md) and [ADR-005](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-005-headless-blind-review-runners.md).

---

## 7. Reviewer B: `@acceptance-auditor`

Runs at the high-reasoning tier with access to the plan, tracker and `docs/{adr,bdr}/`:
1. Verifies every planned task, issue and BDD criterion is satisfied by code and passing behavioral tests.
2. Verifies cross-task integration seams hold together end to end.
3. Confirms every flagged `[ADR]`/`[BDR]` exists as its own file, is listed in `INDEX.md`, and is linked in the connected tracker (if enabled).
4. Runs `/browser` verification on live UI flows whenever web/UI files changed.
5. In **Critical Mode** (auth, concurrency, persistence, billing), runs incremental mutation testing on the diff (`ignis-tdd-bdd`).

---

## 8. Opt-In Phase 0 Plan Review (`scripts/run-plan-review.mjs`)

Sharing the zero-dependency headless CLI layer (`scripts/lib/headless-cli.mjs`) with `run-blind-review.mjs`, `scripts/run-plan-review.mjs` supports an optional 1-pass pre-proposal plan review configured via `onboarding.json` (`planReview.strategy`: `disabled` | `native_subagent` | `native_first` | `headless_always`; default `effort: "medium"`):

```bash
# Review a plan file using onboarding.json settings
node <plugin-root>/scripts/run-plan-review.mjs --plan <path-to-plan.md> --backend auto --json

# Or pipe plan text on stdin
cat plan.md | node <plugin-root>/scripts/run-plan-review.mjs --stdin --backend auto --json
```

- **Strict isolation from Phase 4:** never reads or writes `<dataDir>/blind-review/` state and never interacts with the `PreToolUse` subagent gate.
- **Validation-first & bounded reads:** validates options and reads at most `DEFAULT_MAX_PLAN_BYTES` (`512 KiB`, overridable via `IGNIS_PLAN_REVIEW_MAX_BYTES`) incrementally using chunked `fs.readSync` (`limit + 1` bytes) plus a pre-read `fs.statSync` size check on files; exits `1` on empty or oversized input without falling back.
- **No-repo-access headless execution:** Claude runs with `--tools ""`, `--setting-sources ""`, `--disable-slash-commands`, and an empty `--strict-mcp-config`; Codex runs `codex exec --skip-git-repo-check --sandbox read-only` inside a fresh empty temporary working directory (cleaned up in `finally`).
- **Graceful native fallback:** missing binary, timeout, non-zero exit, or missing `Status: PASS | ISSUES` verdict returns `{ "useNative": true, "fallbackToNative": true, "reason": "..." }` with exit `0`. See [ADR-011](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-011-adaptive-planning-plan-review-and-mode-handoffs.md).
