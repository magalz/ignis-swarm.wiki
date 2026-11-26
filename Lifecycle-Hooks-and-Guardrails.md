# Lifecycle Hooks and Guardrails

`ignis-swarm` ships **5 zero-dependency Node.js lifecycle hooks** registered in `hooks.json`. Every hook fails open safely if malformed input occurs and runs strictly cross-platform (macOS, Linux, Windows).

---

## 1. Hook Overview (`hooks.json`)

| Hook Name | Lifecycle Event | Matcher | Script | Timeout |
| :--- | :--- | :--- | :--- | :--- |
| `ignis-workspace-context` | `SessionStart` | *(all)* | `hooks/session-start.mjs` | `5s` |
| `ignis-safety-guard` | `PreToolUse` | `run_command` | `hooks/pre-tool-use.mjs` | `5s` |
| `ignis-audit-tracker` | `PostToolUse` | `edit_file\|write_file\|run_command` | `hooks/post-tool-use.mjs` | `5s` |
| `ignis-compaction-watch` | `PostInvocation` | *(all)* | `hooks/compaction-watch.mjs` | `3s` |
| `ignis-stop-gate` | `Stop` | *(all)* | `hooks/stop-gate.mjs` | `8s` |

---

## 2. Detailed Behavior per Hook

### `SessionStart` — `hooks/session-start.mjs`
Runs once at session start inside project workspaces (detected by `.git`, `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, or `docs`):
1. **First-run onboarding check (main interactive sessions only):** Checks `~/.ignis-broker/onboarding.json`. If not completed, checks `isInteractiveUserSession(payload)` (rejects subagents and `/swarm` workers) before injecting the `[First-Run Onboarding Required]` notice with redacted MCP/CLI probe summaries.
2. **Opt-in Memtrace health check:** Only when `onboarding.completed === true` and `onboarding.memtrace.enabled === true`, runs `memtrace status` (3s timeout) and injects `[Memtrace] Active` or `[Memtrace Alert]`.
3. **Decision index detection:** If `docs/adr/INDEX.md` or `docs/bdr/INDEX.md` exists, reminds the agent to check relevant ADRs/BDRs before planning or modifying architecture.
4. **Local broker config & fallback check:** Validates `.agents/ignis-broker.json` in-process and checks an already-running broker daemon with a 400ms timeout (never cold-starts the daemon inside the 5s `SessionStart` budget) to surface local config errors or recent global fallbacks.

### `PreToolUse` — `hooks/pre-tool-use.mjs`
Inspects every `run_command` invocation before execution:

- **Hard `DENY` (blocked unconditionally):**
  - `git commit|push|merge|cherry-pick ... --no-verify`
  - `git push --force` / `-f` (without `-with-lease`) targeting `main` or `master`
  - `git reset --hard`
  - Destructive root/wildcard deletions: `rm -rf /`, `rm -fr /`, `rm -r -f /`, `rm -rf *`, `rm -rf ~`, `rm -rf C:\` (including chained commands)
  - Destructive PowerShell root deletions: `Remove-Item -Recurse -Force C:\` / `/` / `*` (regardless of flag order)
- **Interactive `ASK` (requires explicit user confirmation):**
  - Any `git push --force`, `-f`, or `--force-with-lease` on non-`main`/`master` branches
  - `git clean -f` (deleting untracked files)

### `PostToolUse` — `hooks/post-tool-use.mjs`
Appends one lightweight JSONL audit entry per `edit_file`, `write_file`, or `run_command` call to:
- `~/.ignis-broker/audit/<conversationId>.jsonl` (directory `0o700`, file `0o600`)
- Captures timestamp, `stepIdx`, `tool`, `error`, edited `path` or truncated `command` (240 chars), and tags `isTest: true` for recognized test/mutation runners (`cargo test`, `go test`, `npm/pnpm/yarn test`, `vitest`, `jest`, `pytest`, `node --test`, `dotnet test`, `ctest`, `mutants`, `stryker`, `mutmut`).

### `PostInvocation` — `hooks/compaction-watch.mjs`
Deterministic context-window pressure monitor (skips subagents automatically):
- Measures active bytes in `transcriptPath` since the latest compaction marker (`compact_boundary`, `compaction_boundary`, or `isCompactSummary`).
- Compares against `onboarding.compaction.transcriptThresholdKb` (default **`550 KB`**).
- When exceeded, persists `{ lastPromptedBytes, lastMarkerEnd }` to `~/.ignis-broker/compact-watch-<conversationId>.json` (`0o600`) and injects a `[Compaction Checkpoint]` prompt instructing the agent to pause at the end of the current step/wave and emit a pre-filled `/compact Preserve: ...` command.
- Uses a **`150 KB` cooldown** between alerts within the same compaction boundary, resetting immediately after a compaction occurs.

### `Stop` — `hooks/stop-gate.mjs`
Runs on normal turn termination (`NO_TOOL_CALL`, skipping if `continuationActive === true`). Returns `decision: "continue"` with actionable findings if either check fails:

1. **Unindexed ADR/BDR check:** Every `ADR-NNN*.md` in `docs/adr/` and `BDR-NNN*.md` in `docs/bdr/` must be listed in its directory's `INDEX.md` (matched by exact filename or word-bounded ID so `ADR-0010` never masks `ADR-001`).
2. **Banned git-diff shortcut scan:** Inspects added lines (`+`) in unstaged and staged diffs (`git diff` + `git diff --cached`, excluding `.md`/`.txt` and `hooks.test.*`) for:
   - Focused tests: `.only(`
   - Skipped tests: `.skip(`, `#[ignore]`, `t.Skip(`, `t.Skipf(`, `t.SkipNow(`
   - Type/lint suppressions: `@ts-ignore`, `@ts-nocheck`, `eslint-disable`, bare `// nolint` without justification
   - Unresolved `TODO` / `FIXME` comments in new code

---

## 3. Environment Variables Reference

All runtime state defaults cleanly to `~/.ignis-broker` with zero configuration required. You can override paths or binaries via environment variables:

| Variable | Default | Used By | Purpose |
| :--- | :--- | :--- | :--- |
| `IGNIS_BROKER_HOME` | `~/.ignis-broker` | `config.mjs`, all hooks & broker CLI | Root directory for `servers.json`, `.env`, and default data dir |
| `IGNIS_BROKER_DATA` | `$IGNIS_BROKER_HOME` | `config.mjs`, `onboarding.mjs`, hooks | Directory for daemon lock/info, `onboarding.json`, `audit/`, `spill/`, and `compact-watch-*.json` |
| `IGNIS_BROKER_CMD` | *(unset — uses in-process check)* | `hooks/session-start.mjs` | Optional external broker binary to invoke for `SessionStart` status checks |
| `IGNIS_MCP_CONFIG_PATH` | `~/.gemini/config/mcp_config.json` | `hooks/session-start.mjs` | Custom source path for MCP server discovery during first-run probe |
| `IGNIS_MEMTRACE_CMD` | `memtrace` | `hooks/session-start.mjs` | Override binary/path for opt-in `memtrace status` check |
| `IGNIS_CLAUDE_CMD` | `claude` | `scripts/run-blind-review.mjs` | Override binary/script path for headless Claude Code blind review |
| `IGNIS_CODEX_CMD` | `codex` | `scripts/run-blind-review.mjs` | Override binary/script path for headless Codex CLI blind review |
