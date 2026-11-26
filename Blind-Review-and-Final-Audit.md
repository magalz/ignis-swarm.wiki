# Blind Review and Final Audit

`ignis-swarm` uses a **two-level verification architecture** (`ignis-review`) to prevent confirmation bias, scope creep, and Goodharted tests.

---

## 1. Level 1 — Per-Task `@verifier`

Paired with every 2–4 coding workers during Phase 2. A nuclear task is **not** done until `@verifier` posts `PASS` on the `/swarm` board after verifying:

1. **Scope check:** `git diff --name-only` touches **only** the worker's assigned files.
2. **BDD + TDD proof:** Real Red → Green evidence exists and every `Given / When / Then` scenario has a behavioral test.
3. **Anti-cheat / anti-mock check:** No over-mocked internal units, weak/tautological assertions, skipped tests, or weakened pre-existing assertions.
4. **Code hygiene:** Zero narrative inline comments and no YAGNI bloat.
5. **Independent execution:** `@verifier` runs the real test/build command itself and reports `PASS | ISSUES | BLOCKED` plus factual observed coverage %.

---

## 2. Level 2 — Slice-End 3-Lens Final Audit (Phase 4)

Run **once** after all coding waves and Phase 3 (`@doc-auditor`) finish, splitting 3 non-overlapping lenses across **2 isolated reviewers**:

| Reviewer | Lenses | Information Access |
| :--- | :--- | :--- |
| **Reviewer A — `@blind-edge-hunter`** | Blind Logic Hunting + Edge Case / Anti-Cheat Hunting | **ONLY raw `git diff <base>...HEAD`** and repository code. Zero access to plans, issue trackers, or author rationales. |
| **Reviewer B — `@acceptance-auditor`** | Acceptance + Cross-Task Integration + Audit Compliance | Full access to the approved plan, opt-in issue tracker, and `docs/{adr,bdr}/`. |

---

## 3. Bundled `blind-edge-hunter` Subagent

Defined in `agents/blind-edge-hunter.md` with hard structural isolation:

- `subagent: true`, `mainAgent: false`
- `model: pro` (independent high-reasoning review tier)
- `inheritMcp: false` (cannot query issue trackers or external context)
- `commandExecutionPolicy: sandbox`
- **Read-only tools only:** `view_file`, `grep_search`, `find_by_name`, `run_command` (never edits code)

### What `blind-edge-hunter` Hunts
1. **Logic & Invariant Bugs:** Off-by-one errors, inverted conditions, broken error propagation, missing state transitions, silent data loss.
2. **Edge Cases & Integration Seams:** Null/empty/zero/max inputs, partial failures, non-idempotent retries/timeouts, race conditions, cross-file contract mismatches.
3. **Test Cheating / Goodhart Artifacts:** Over-mocking, tautological assertions, skipped tests, tests that still pass if core logic is inverted.
4. **Policy Violations:** Narrative inline comments, `TODO`/`FIXME`, unjustified suppression pragmas (`@ts-ignore`, `eslint-disable`, `nolint`, `#[allow(...)]`).

---

## 4. `reviewRouting` Strategies & Headless Runner (`scripts/run-blind-review.mjs`)

Configure your Phase 4 routing strategy during `/ignis-onboarding` (stored in `~/.ignis-broker/onboarding.json`):

| `reviewRouting.strategy` | Behavior |
| :--- | :--- |
| **`antigravity_gemini_only`** *(default)* | Always invokes the bundled native `blind-edge-hunter` subagent. Zero external CLI requirements. |
| **`antigravity_first`** | Invokes the bundled `blind-edge-hunter` subagent first. If Antigravity native quota runs out, runs `run-blind-review.mjs --base <sha> --backend auto --fallback` to use your configured headless CLI (`claude` or `codex`). |
| **`headless_always`** | Runs `run-blind-review.mjs --base <sha> --backend auto` directly to save Antigravity native quota, falling back to native `blind-edge-hunter` **only** if `{ "fallbackToNative": true }` is returned. |

### `scripts/run-blind-review.mjs` CLI Reference

```bash
# Auto-route according to ~/.ignis-broker/onboarding.json
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto

# Explicit fallback pass (used when antigravity_first native quota runs out)
node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto --fallback

# Force a specific backend and model
node <plugin-root>/scripts/run-blind-review.mjs --base main --backend claude --model opus --effort high
node <plugin-root>/scripts/run-blind-review.mjs --base main --backend codex --model <slug>

# Smoke-test CLI auth & entitlement before a slice
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend claude
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend codex [--model <slug>]
```

#### Supported Flags
- `--base <git-ref>` — Base commit/branch for `git diff <base>...HEAD` (required unless `--smoke-test` or `--backend native`).
- `--cwd <dir>` — Repository directory (defaults to `process.cwd()`).
- `--backend <auto|native|claude|codex>` — Routing mode (default `auto`).
- `--fallback` — Tells `auto` under `antigravity_first` to invoke the configured `headlessBackend`.
- `--model <name>` — Override model slug (defaults to `opus` for Claude; omits `-m` for Codex config default unless set).
- `--effort <level>` — Effort level for Claude Code (defaults to `onboarding.reviewRouting.effort` or `"high"`).
- `--timeout-ms <ms>` — Subprocess timeout (default `180000` for reviews, `45000` for `--smoke-test`).
- `--json` — Emit structured JSON result instead of raw review text.
- `--smoke-test` — Sends `"Reply with the exact word: OK"` to verify auth/entitlement.

### How Headless Isolation Works
- **Claude Code (`claude`):** Invoked with `-p <single-line-prompt> --model <model> --effort <effort> --permission-mode dontAsk --allowedTools Read Grep Glob --strict-mcp-config --mcp-config '{"mcpServers":{}}' --no-session-persistence`, receiving the unified `git diff` on `stdin`. This preserves your Claude OAuth or API key auth while blocking all MCP servers and write tools.
- **Codex CLI (`codex`):** Invoked with `[ -m <model> ] exec --sandbox read-only -c approval_policy="never" -`, receiving prompt + diff on `stdin`. During `--probe`, `ignis-broker` dynamically inspects `~/.codex/models_cache.json` and `~/.codex/config.toml` to surface available reasoning models.
- **Empty diff short-circuit:** If `git diff <base>...HEAD` is empty (`0` bytes), the runner returns immediately without spawning an external CLI.
- **Graceful fallback JSON:** If the external binary is missing, times out, or exits non-zero (e.g., quota exhausted), the runner emits `{ "useNative": true, "fallbackToNative": true, "reason": "..." }` so the Coordinator can seamlessly invoke the bundled `blind-edge-hunter` subagent.

---

## 5. Reviewer B — `@acceptance-auditor`

Runs at high-reasoning tier with full access to the plan, tracker, and `docs/{adr,bdr}/`:
1. Verifies every planned task, issue, and BDD criterion is genuinely satisfied by code + passing behavioral tests.
2. Verifies cross-task integration seams hold together end-to-end.
3. Confirms every flagged `[ADR]`/`[BDR]` exists as its own file, is listed in `INDEX.md`, and is linked in the connected tracker (if enabled).
4. Runs `/browser` verification on live UI flows whenever web/UI files changed.
5. In **Critical Mode** (auth, concurrency, persistence, billing), runs incremental mutation testing on the diff (`ignis-tdd-bdd`).
