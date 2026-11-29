# Lifecycle Hooks and Guardrails

`ignis-swarm` v1.3.0 ships **5 zero-dependency Node.js lifecycle hooks** registered in `hooks.json` (Node 22 or newer, macOS, Linux and Windows). Whether a hook fails open or fails closed depends on its job: see [section 4](#4-fail-open-or-fail-closed-per-hook). The design is recorded in [ADR-006](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-006-enforced-phase4-blind-review-routing.md).

---

## 1. Hook Overview (`hooks.json`)

| Hook Name | Lifecycle Event | Matcher | Script | Timeout |
| :--- | :--- | :--- | :--- | :--- |
| `ignis-workspace-context` | `SessionStart` | *(all)* | `hooks/session-start.mjs` | `5s` |
| `ignis-safety-guard` | `PreToolUse` | `run_command\|invoke_subagent` | `hooks/pre-tool-use.mjs` | `5s` |
| `ignis-audit-tracker` | `PostToolUse` | `edit_file\|write_file\|run_command` | `hooks/post-tool-use.mjs` | `5s` |
| `ignis-compaction-watch` | `PostInvocation` | *(all)* | `hooks/compaction-watch.mjs` | `3s` |
| `ignis-stop-gate` | `Stop` | *(all)* | `hooks/stop-gate.mjs` | `8s` |

---

## 2. Detailed Behavior per Hook

### `SessionStart` (`hooks/session-start.mjs`)
Runs once at session start inside project workspaces (detected by `.git`, `.ignis-swarm`, `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, or `docs`). It can print these notices:
1. **`[ignis-swarm][First-Run Onboarding Required]`** (main interactive sessions only): shown while `onboarding.json` is not `completed`. Subagents and `/swarm` workers never see it. The notice carries redacted MCP/CLI probe summaries.
2. **`[ignis-swarm][Memtrace]` / `[Memtrace Alert]`** (opt-in): only when onboarding is completed or skipped and `onboarding.memtrace.enabled === true`; runs `memtrace status` with a 3 s timeout.
3. **`[ignis-swarm][Phase 0 Plan Review]`** (main interactive sessions only and only when `planReview.strategy` is `headless_always`): names the resolved `scripts/run-plan-review.mjs` runner, backend, model and effort. With no backend configured it says so and points to `/ignis-onboarding`. While `onboarding.json` still stores the `native_first` strategy that v1.3.0 removed, one line with the same tag says that it now runs as `native_subagent` without the external CLI fallback and points to `/ignis-onboarding`; it stops once onboarding is saved again.
4. **`[ignis-swarm][Phase 4 Review Routing]`** (interactive sessions under `headless_always` or `antigravity_first`): the exact `scripts/run-blind-review.mjs` path to use, with `model=none` when no backend is configured. It depends on the saved strategy, not on whether onboarding finished. Silent for subagents and for `antigravity_gemini_only`.
5. **`[ignis-swarm][Active Plan]` / `[Active Plan Alert]`** (main interactive sessions only): when `.ignis-swarm/active/manifest.json` is `prepared` or `in_progress`, reports the slice ID, goal archetype, mode, status, short base SHA and the plan's age in days. It tells the agent to ask you whether to resume before acting on it, and gives the `ignis-workspace archive` command to abandon it. An invalid or unreadable manifest prints the `[Active Plan Alert]` variant instead, with the same archive command.
6. **Decision index hint:** if `docs/adr/INDEX.md` or `docs/bdr/INDEX.md` exists, it reminds the agent to read the relevant ADRs/BDRs before planning or changing architecture.
7. **`[ignis-broker Alert]`:** validates `.agents/ignis-broker.json` in-process and reports a local config error (`Local config error detected`). An untrusted or changed config names the `trust` command to run.
8. **`[ignis-broker Notice]`:** the latest fallback, taken from an already-running broker daemon with a 400 ms timeout. It never cold-starts the daemon inside the 5 s budget.

### `PreToolUse` (`hooks/pre-tool-use.mjs`)
A small dispatcher. It sends `run_command` to the command rules (`hooks/command-rules.mjs`) and `invoke_subagent` to the subagent gate (`hooks/subagent-gate.mjs`, loaded lazily only for that tool). Any other tool gets no opinion.

**Command rules.** The list lives in `hooks/command-rules.mjs`:
- **Denied:** `--no-verify` (and `commit -n`) or a `core.hooksPath` override on `commit`, `push`, `merge`, `rebase` and `cherry-pick`; plain force pushes whose refspec names `main` or `master`; deleting `main`/`master` on a remote; `git reset --hard`; deleting a filesystem root or home directory.
- **Asks the user first (`force_ask`):** other force pushes (a bare `git push --force`, and `--force-with-lease` to any branch), `git push --mirror`, `git clean -f`, command lines nested or large enough that the parser stops analysing them, and `ignis-broker trust` (so an agent cannot accept a repository's local broker config on its own; see [[Resilient MCP Broker|Resilient-MCP-Broker]]).
- **Limits:** a best-effort pattern scan of the command text, not a sandbox. It cannot see a command assembled at run time or hidden inside a script file. See the "Command guard" section of [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).

**Subagent gate.** Only under `reviewRouting.strategy: "headless_always"` and only for the `blind-edge-hunter` subagent: the call is denied unless every git root has a fresh review state for its current `HEAD` and at least one of them is `fallback`. If every root is already `reviewed` or `empty`, the native reviewer is denied too, and the deny lists the runner command for each git root, to run again if files changed since that review. A call whose subagent type is missing or blank is denied under `headless_always`. Details in [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] and [ADR-008](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-008-per-workspace-review-state-and-verdict.md). It does not force a review to happen: a model that never reviews is not stopped.

### `PostToolUse` (`hooks/post-tool-use.mjs`)
Appends one JSON line per `edit_file`, `write_file` or `run_command` call to `<dataDir>/audit/<conversationId>.jsonl` (default `~/.ignis-broker/audit/`).
- Stores timestamp, `stepIdx`, `tool`, `error`, the edited `path` or the command cut to 240 characters, and tags `isTest: true` for recognised test and mutation runners (`cargo test`, `go test`, `npm/pnpm/yarn test`, `vitest`, `jest`, `pytest`, `node --test`, `dotnet test`, `ctest`, `mutants`, `stryker`, `mutmut`).
- Only the `run_command` text is redacted (by pattern); a secret in another shape stays in the log. The `error` field and `Path` are stored as they are.
- At 5 MiB the log is renamed to `<conversationId>.1.jsonl` (replacing an older `.1`) and a new log starts.

### `PostInvocation` (`hooks/compaction-watch.mjs`)
A deterministic context-pressure reminder for interactive sessions (subagents are skipped).
- Counts transcript bytes since the last JSON line of `"type":"CHECKPOINT"`.
- Compares them with `compaction.transcriptThresholdKb` in `onboarding.json` (default **550 KB**).
- Above the threshold it injects a `[ignis-swarm][Compaction Checkpoint]` notice and stays quiet until the transcript grows another **150 KB**.
- The notice tells the agent to pause at the end of the current step or wave, to tell the user to run `/compact` **manually through the slash menu**, and to emit only a copyable payload starting with `Preserve: ...` (active goal, modified files, key decisions, open blockers, exact next step). The `/compact` command itself never goes inside the block: a pasted `/compact` is sent as plain text. Rationale: ADR-006 decision 8.

### `Stop` (`hooks/stop-gate.mjs`)
Runs on normal turn termination. It returns `decision: "continue"` with the findings if either check fails, but blocks **at most twice per user turn** (`executionNum` `0` and `1`). On a third or later attempt in the same turn it still runs both checks; if issues remain it writes them to stderr and the turn ends, so the problem is reported but not enforced. The loop-breaker and its evidence are recorded in [ADR-012](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-012-stop-gate-loop-breaker.md).
1. **Unindexed ADR/BDR:** every `ADR-NNN*.md` in `docs/adr/` and `BDR-NNN*.md` in `docs/bdr/` must be listed in that directory's `INDEX.md` (matched by exact filename or word-bounded ID, so `ADR-0010` never masks `ADR-001`).
2. **Banned diff shortcuts:** added lines in the committed, staged, unstaged and untracked changes since the merge-base with the upstream branch (excluding `.md`/`.markdown`/`.txt`; no test file is exempt any more) are scanned for `.only(`, `.skip(`, `#[ignore]`, `t.Skip(`, `@ts-ignore`/`@ts-nocheck`, `eslint-disable`, a bare `nolint`, and new `TODO`/`FIXME`. A diff over 64 MB is reported instead of scanned.

---

## 3. PreToolUse Host Decision Semantics

What the host (`agy` 1.5.18, headless mode) does with the hook's stdout. This comes from an experiment recorded in [ADR-006](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-006-enforced-phase4-blind-review-routing.md), decision 5; it is one CLI version and headless mode only, so re-check it when the host changes.

| `PreToolUse` stdout | Result |
| :--- | :--- |
| `{"decision":"deny"}` | Denied by the hook |
| `{}` or `{"reason":"..."}` | **Denied** (an object without a `decision` counts as deny) |
| `{"decision":"allow"}` | "No objection": the user's review policy and any `deny` rule still decide |
| empty output | Needs approval; the user's policy decides |
| `{"decision":"force_ask"}` | Needs approval |
| hook exits with status 1 | The tool call fails ("hook failed") |

So the hook never grants approval. The dispatcher's "no opinion" output is exactly `{"decision":"allow"}`, and it catches its own errors so a crash does not fail the call.

---

## 4. Fail-Open or Fail-Closed, per Hook

"Closed" means the hook blocks or holds the action when it cannot decide; "open" means the action proceeds as if the hook had no opinion.

| Hook | Behavior |
| :--- | :--- |
| `PreToolUse` command rules | **Closed** on a match (`deny` or `force_ask`), and `force_ask` for a command too nested or large to analyse. Open for an empty command or any other tool. |
| `PreToolUse` subagent gate | **Closed** (`deny`) under `headless_always`: for `blind-edge-hunter` when there is no fresh `fallback` state or on any git or state error, and for any call whose subagent type is missing or blank. **Open** when the strategy is another one, the subagent is another agent, the onboarding state is unreadable, or the gate module fails to load. |
| `PreToolUse` dispatcher | Open on an unreadable payload or an internal error (it prints the no-opinion string). If the process itself crashes, the host fails the call. |
| `PostToolUse`, `Stop`, `SessionStart`, `PostInvocation` | **Open**: on any error they print `{}` and do nothing. `Stop` asks the agent to continue only when its scan finds issues and it has not already blocked twice this turn. |

The asymmetry is deliberate: only the two checks whose job is to stop something can hold an action. The accepted cost is that an unreadable onboarding state, or a gate that cannot load, switches the review gate off.

---

## 5. Environment Variables Reference

Runtime state defaults to `~/.ignis-broker` with no configuration. These variables override paths or binaries:

| Variable | Default | Used By | Purpose |
| :--- | :--- | :--- | :--- |
| `IGNIS_BROKER_HOME` | `~/.ignis-broker` | broker CLI, hooks | Root for `servers.json`, `.env` and the default data dir |
| `IGNIS_BROKER_DATA` | `$IGNIS_BROKER_HOME` | broker CLI, hooks, runner | Daemon lock/info, `onboarding.json`, `trusted-local-configs.json`, `audit/`, `spill/`, `blind-review/` |
| `IGNIS_BROKER_CMD` | *(unset: in-process check)* | `hooks/session-start.mjs` | External broker binary for the `SessionStart` status check |
| `IGNIS_MCP_CONFIG_PATH` | `~/.gemini/config/mcp_config.json` | `hooks/session-start.mjs` | MCP config used for the first-run probe |
| `IGNIS_MEMTRACE_CMD` | `memtrace` | `hooks/session-start.mjs`, broker CLI fallback | Binary for the opt-in `memtrace status` check and the broker's `memtrace` CLI fallback |
| `IGNIS_CLAUDE_CMD` | `claude` | `scripts/run-blind-review.mjs` | Binary for the headless Claude Code reviewer |
| `IGNIS_CODEX_CMD` | `codex` | `scripts/run-blind-review.mjs` | Binary for the headless Codex CLI reviewer |
| `IGNIS_REVIEW_MAX_DIFF_BYTES` | `20971520` (20 MiB) | `scripts/run-blind-review.mjs` | Largest diff the runner sends to a headless reviewer |

The compaction threshold is not an environment variable; it is `compaction.transcriptThresholdKb` in `onboarding.json`.
