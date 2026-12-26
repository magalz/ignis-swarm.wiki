# Lifecycle Hooks and Guardrails

`ignis-swarm` v2.0.0 ships **5 zero-dependency Node.js lifecycle hooks** registered in `hooks.json` (Node 22 or newer, macOS, Linux and Windows). Whether a hook fails open or fails closed depends on its job: see [section 4](#4-fail-open-or-fail-closed-per-hook). The design is recorded in [ADR-006](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-006-enforced-phase4-blind-review-routing.md), [ADR-017](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-017-project-brief-in-native-rules.md), [ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md), [ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md), [ADR-030](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-030-headless-reviewer-isolation.md), and [ADR-031](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-031-paths-in-suggested-commands.md).

---

## 1. Hook Overview (`hooks.json`)

| Hook Name | Lifecycle Event | Matcher | Script | Timeout |
| :--- | :--- | :--- | :--- | :--- |
| `ignis-workspace-context` | `SessionStart` | *(all)* | `hooks/session-start.mjs` | `5s` |
| `ignis-safety-guard` | `PreToolUse` | `run_command\|invoke_subagent\|swarm` | `hooks/pre-tool-use.mjs` | `5s` |
| `ignis-audit-tracker` | `PostToolUse` | `edit_file\|write_file\|run_command` | `hooks/post-tool-use.mjs` | `5s` |
| `ignis-compaction-watch` | `PostInvocation` | *(all)* | `hooks/compaction-watch.mjs` | `3s` |
| `ignis-stop-gate` | `Stop` | *(all)* | `hooks/stop-gate.mjs` | `8s` |

---

## 2. Detailed Behavior per Hook

### `SessionStart` (`hooks/session-start.mjs`)
Runs once at session start inside project workspaces (detected by `.git`, `.ignis-swarm`, `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, or `docs`). Per ADR-010 §4 and ADR-017 §7, it never injects project-file text — only fixed sentences, validated counts, and absolute CLI paths. For project commands, `--cwd "<root>"` is appended only when `<root>` holds no control character, double quote (straight or curly), `$`, backtick, `%` or `!` and does not end in a backslash; otherwise `--cwd` is omitted. An unsafe plugin path is printed as `<plugin-root>/scripts/<file>` (the update notice then gives the manual `agy plugin install` command). In a headless review session the hook does nothing. Subagents, `/swarm` workers and plugin workers get no notice meant for the user. Damaged stored settings are reported as `[ignis-swarm][Onboarding Warning]` lines. It can print these notices:
1. **`[ignis-swarm][First-Run Onboarding Required]`** (main interactive sessions only): shown while `onboarding.json` is neither `completed` nor `skipped`. Subagents and `/swarm` workers never see it. The notice carries redacted MCP/CLI probe summaries.
2. **Project notices and static state alerts** (main interactive sessions only; checked by `buildProjectNotices`):
   - **Tracked state alert (short-circuits all other project/backlog notices):** shown if git tracks any file under `.ignis-swarm/` (in any letter case):
     > `[ignis-swarm][Project State Alert] git tracks files under .ignis-swarm/; project state is ignored.`
   - **Invalid `project.json` alert:** shown if `.ignis-swarm/project.json` fails to parse or validate (or if a fingerprinted key file is unreadable), never echoing file content:
     > `[ignis-swarm][Project State Alert] .ignis-swarm/project.json is invalid or unreadable. Check it with: node "<PROJECT_CLI>" status[--cwd "<root>"]`
   - **Project setup offer:** shown only when global onboarding is completed or skipped and `.ignis-swarm/project.json` does not exist (while onboarding is pending, only the onboarding notice appears):
     > `[ignis-swarm][Project Setup] This project has no ignis-swarm setup. Before the user's request, offer it: load skill ignis-project-setup (the user can choose now, later, or never for this project). Status: node "<PROJECT_CLI>" status --json[--cwd "<root>"]`
   - **Stale project brief:** shown when `compareFingerprint` finds `changed + added + removed > 0` key files since the fingerprint was recorded (counts only, no file names):
     > `[ignis-swarm][Project Brief] <n> key files changed since the brief was last checked. Offer to refresh it; the list: node "<PROJECT_CLI>" status --json[--cwd "<root>"]`
   - **Local brief pointer:** shown only when `brief.location === "local"`, `.git` exists, git confirms nothing under `.ignis-swarm/` is tracked, and `.ignis-swarm/project-brief.md` is a regular file (omitted if git fails or there is no `.git`):
     > `[ignis-swarm][Project Brief] Read .ignis-swarm/project-brief.md before planning or editing.`
   - **Open local backlog count:** shown only when `.ignis-swarm/backlog.json` exists, git confirms nothing under `.ignis-swarm/` is tracked, and the open item count is greater than zero:
     > `[ignis-swarm][Backlog] <n> open items in the local backlog. List them before planning: node "<PROJECT_CLI>" backlog list[--cwd "<root>"]`
   - **Invalid `backlog.json` alert:** shown when `.ignis-swarm/backlog.json` exists (and `.ignis-swarm/` is untracked) but fails to parse or validate, never echoing file content:
     > `[ignis-swarm][Project State Alert] .ignis-swarm/backlog.json is invalid or unreadable.`
3. **`[ignis-swarm][Memtrace]` / `[Memtrace Alert]`** (opt-in): only when onboarding is completed or skipped and `onboarding.memtrace.enabled === true`; runs `memtrace status` with a 3 s timeout.
4. **`[ignis-swarm][Phase 0 Plan Review]`** (main interactive sessions only, when `planReview.strategy` is `chain` or `headless_always`): names the resolved `scripts/run-plan-review.mjs` runner and effective fallback chain (or backend/model/effort), or says that `planReview` is unconfigured. While `onboarding.json` still stores the removed strategy `native_first`, one line with the same tag says that it now runs as `native_subagent` and points to `/ignis-onboarding`.
5. **`[ignis-swarm][Phase 4 Review Routing]`** (main interactive sessions): summarizes the effective Phase 4 fallback chain and the `scripts/run-blind-review.mjs` and `scripts/run-acceptance-review.mjs` runner paths (with `--checks <checks-file>` when the chain has a `claude` step), plus the reviewer model policy (among Gemini models only Neon, or Carbon at a much higher cost), and a one-line migration notice when a legacy strategy is still stored on disk. A damaged or unconfigured `reviewRouting` is reported as unconfigured. Silent for subagents.
6. **`[ignis-swarm][Active Plan]` / `[Active Plan Alert]`** (main interactive sessions only): when `.ignis-swarm/active/manifest.json` is `prepared` or `in_progress`, reports the slice ID, goal archetype, mode, status, short base SHA and the plan's age in days. It tells the agent to ask you whether to resume before acting on it, and gives the `ignis-workspace archive` command to abandon it. An invalid or unreadable manifest prints the `[Active Plan Alert]` variant instead, with the same archive command.
7. **Decision index hint:** if `docs/adr/INDEX.md` or `docs/bdr/INDEX.md` exists, it reminds the agent to read the relevant ADRs/BDRs before planning or changing architecture.
8. **`[ignis-broker Alert]`:** validates `.agents/ignis-broker.json` in-process and reports a local config error (`Local config error detected`). An untrusted or changed config names the `trust` command to run.
9. **`[ignis-broker Notice]`:** the latest fallback, taken from an already-running broker daemon with a 400 ms timeout. It never cold-starts the daemon inside the 5 s budget.
10. **`[ignis-swarm][Update Available]`** *(opt-in, main interactive sessions only)*: runs only when `onboarding.updateAlerts.enabled === true` and `IGNIS_DISABLE_UPDATE_CHECK` is unset/falsy. Uses a bounded 1200 ms `HEAD` redirect check (24-hour cache TTL, 6-hour error backoff) inside the 3500 ms `SessionStart` check budget. Emits **0 tokens** when disabled, up-to-date, snoozed, skipped, non-interactive, or offline; when a newer stable version is available, injects a compact end-of-turn directive instructing the agent to present 4 strictly neutral choices via `ask_question` (**Install now**, **Remind me tomorrow**, **Skip v\<latest\>**, **Disable update alerts**). See [ADR-019](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-019-opt-in-plugin-update-alerts.md).
11. **`[ignis-swarm][Workers]`** *(opt-in, main interactive sessions only)*: emitted when `onboarding.workers.enabled === true`. It names the saved provider, default model and `maxWorkers`, says whether the provider key is set (from the environment or `~/.ignis-broker/.env`, never printed) and names the `worker_board` tool. For a missing key it gives the `ignis-workers.mjs key set <provider>` command for a terminal of your own. See [ADR-058](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-058-worker-providers-behind-one-contract.md).

### `PreToolUse` (`hooks/pre-tool-use.mjs`)
A small dispatcher. It sends `run_command` to the command rules (`hooks/command-rules.mjs`) and `invoke_subagent` or `swarm` to the subagent/swarm review gate (`hooks/subagent-gate.mjs`, loaded lazily only for those tools). Any other tool gets no opinion.

**Command rules.** The list lives in `hooks/command-rules.mjs`:
- **Denied:** `--no-verify` (and `commit -n`) or a `core.hooksPath` override on `commit`, `push`, `merge`, `rebase` and `cherry-pick`; plain force pushes (`--force`, `-f` or a `+refspec`) whose refspec names `main` or `master`; deleting `main`/`master` on a remote; `git reset --hard`; deleting a filesystem root or home directory.
- **Asks the user first (`force_ask`):** other force pushes (a bare `git push --force`, and `--force-with-lease` or `--force-if-includes` to any branch), `git push --mirror`, `git clean` with force, command lines nested or large enough that the parser stops analysing them, `ignis-broker trust` (so an agent cannot accept a repository's local broker config on its own; see [[Resilient MCP Broker|Resilient-MCP-Broker]]), and `ignis-update.mjs install` (so an agent cannot reinstall or overwrite the plugin without explicit user confirmation; non-install subcommands such as `status`, `check`, `snooze`, `skip`, `enable`, and `disable` are allowed).
- **How it reads a command:** through shells and `-c` payloads, pipes, here-documents and usual wrappers such as `sudo`, `env`, `exec`, `eval` and `timeout`. A deletion continued on the next line is denied, except on Linux and macOS when it is the whole command and names only plain relative paths.
- **Limits:** a best-effort scan of the command text, not a sandbox. It cannot see a command assembled at run time or hidden inside a script file, and it may deny a command whose text only mentions a guarded one. See the "Command guard" section of [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).

**Subagent & swarm review gate (`hooks/subagent-gate.mjs`).** Guards `invoke_subagent` and `swarm` (`action: "add"` and `"model"`) for the models of swarm workers and for the Phase 4 review roles (`blind-edge-hunter` / `acceptance-auditor`):
- **A worker needs a model:** `swarm` `add` without `model`, or with `inherit`, is denied in every project where the plugin is enabled; no setting turns this off. A worker named `monitor` is exempt ([ADR-043](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-043-swarm-worker-explicit-model.md)). The denial names the default models.
- **Verifiers and reviewers:** `add` and `model` refuse for them every model that reviews refuse. The name decides: after a leading `@`, a plugin prefix and trailing numbers are dropped, a name that starts with `verifier`, `reviewer`, `auditor`, `rev` or `review`, or ends with `verifier`, `reviewer` or `auditor`, counts. A name that starts with `worker` or `impl` never does.
- **Refused reviewer models:** among Gemini models only Neon and Carbon pass. Hydrogen, Helium, Orchestrator, other Gemini families and the bare aliases `pro` and `flash` are denied for a reviewer. Coding workers may run on any model that they name.
- **`invoke_subagent`:** a reviewer call is denied and pointed at the runner. A call whose subagent type cannot be read is denied while a chain is configured or unconfigured.
- **`swarm` reviewers:** adding one with `fork` is denied, and an explicit `model` is required. `swarm{action: "model", name: "all"}` with a refused model is denied, because it would also move live reviewers.
- **Worker providers:** review steps on a worker provider run inside the runners, never as swarm workers.
- **Leading-`agy` vs `swarm_handoff`:** when the chain starts with an `agy` segment, a `swarm` reviewer whose `model` is in that segment is allowed directly. A chain with no `agy` step allows no `swarm` reviewer. Otherwise every git root needs a fresh role-scoped `swarm_handoff` for its current `HEAD` and the current chain (none `blocked`), and the `model` must be in `allowedSwarmModels` (case-insensitive).
- **Fail closed:** an unreadable `onboarding.json` or an unconfigured chain denies reviewers.
- Suggested commands leave out `--cwd` for an unsafe folder name; the denial then says to run them from the repository folder.
- Details in [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] and [ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md). It does not force a review to happen: a model that never reviews is not stopped.

### `PostToolUse` (`hooks/post-tool-use.mjs`)
Appends one JSON line per `edit_file`, `write_file` or `run_command` call to `<dataDir>/audit/<conversationId>.jsonl` (default `~/.ignis-broker/audit/`).
- Stores timestamp, `stepIdx`, `tool`, `error`, the edited `path` or the command cut to 240 characters, and tags `isTest: true` for recognised test and mutation runners (`cargo test`, `go test`, `npm/pnpm/yarn test`, `vitest`, `jest`, `pytest`, `node --test`, `dotnet test`, `ctest`, `mutants`, `stryker`, `mutmut`).
- The `run_command` text and the `error` field are redacted by pattern (the error is cut to 1,000 characters); a secret in another shape stays in the log. `Path` is stored as it is.
- At 5 MiB the log is renamed to `<conversationId>.1.jsonl` (replacing an older `.1`) and a new log starts.

### `PostInvocation` (`hooks/compaction-watch.mjs`)
A deterministic context-pressure reminder for interactive sessions (subagents, plugin workers and headless review sessions are skipped).
- Counts transcript bytes since the last JSON line of `"type":"CHECKPOINT"`.
- Compares them with `compaction.transcriptThresholdKb` in `onboarding.json` (default **550 KB**).
- Above the threshold it injects a `[ignis-swarm][Compaction Checkpoint]` notice and stays quiet until the transcript grows another **150 KB**.
- The notice tells the agent to pause at the end of the current step or wave, to tell the user to run `/compact` **manually through the slash menu**, and to emit only a copyable payload starting with `Preserve: ...` (active goal, modified files, key decisions, open blockers, exact next step). The `/compact` command itself never goes inside the block: a pasted `/compact` is sent as plain text. Rationale: ADR-006 decision 8.

### `Stop` (`hooks/stop-gate.mjs`)
Runs on normal turn termination of the main session (the turn of a subagent is not judged). It returns `decision: "continue"` with the findings if either check fails, but blocks **at most twice per user turn** (`executionNum` `0` and `1`). On a third or later attempt in the same turn it still runs both checks; if issues remain it writes them to stderr and the turn ends, so the problem is reported but not enforced. In a headless review session the hook does nothing. When git is too slow to give the diff, the turn is not blocked and the reason goes to stderr ([ADR-047](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-047-late-git-lets-the-turn-end.md)). The loop-breaker and its evidence are recorded in [ADR-012](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-012-stop-gate-loop-breaker.md).
1. **Unindexed ADR/BDR:** every `ADR-NNN*.md` in `docs/adr/` and `BDR-NNN*.md` in `docs/bdr/` must be listed in that directory's `INDEX.md` (matched by exact filename or word-bounded ID, so `ADR-0010` never masks `ADR-001`).
2. **Banned diff shortcuts:** added lines in the committed, staged, unstaged and untracked changes since the merge-base with the upstream branch or `origin/HEAD`, else since `HEAD` (excluding `.md`/`.markdown`/`.txt`; no test file is exempt any more) are scanned for `.only(` and `.skip(` (after `it`, `test`, `describe`, `context`, `suite` or `specify`), `#[ignore]`, `t.Skip(`, `@ts-ignore`/`@ts-nocheck`, `eslint-disable`, a bare `nolint`, and new `TODO`/`FIXME`. A diff over 64 MB is reported instead of scanned.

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

So the hook never grants approval. The dispatcher's "no opinion" output is exactly `{"decision":"allow"}`, and it catches its own errors so a crash does not fail the call. When the review gate fails to load or throws, a call that may start or switch a reviewer gets `{"decision":"deny"}` ([ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md)).

---

## 4. Fail-Open or Fail-Closed, per Hook

"Closed" means the hook blocks or holds the action when it cannot decide; "open" means the action proceeds as if the hook had no opinion.

| Hook | Behavior |
| :--- | :--- |
| `PreToolUse` command rules | **Closed** on a match (`deny` or `force_ask`), and `force_ask` for a command too nested or large to analyse. Open for an empty command or any other tool. |
| `PreToolUse` subagent/swarm gate | **Closed** (`deny`) for a swarm worker without a model, refused reviewer and verifier models, un-routed or unauthorized reviewer calls, an unreadable `onboarding.json`, an unconfigured chain, git/state errors, and a gate that fails to load or throws (for calls that may start or switch a reviewer). **Open** for unrelated subagents, and for other workers when the gate itself fails to load. |
| `PreToolUse` dispatcher | Open on an unreadable payload (it prints the no-opinion string). If the process itself crashes, the host fails the call. |
| `PostToolUse`, `Stop`, `SessionStart`, `PostInvocation` | **Open**: on any error they print `{}` and do nothing. `Stop` asks the agent to continue only when its scan finds issues and it has not already blocked twice this turn. |

The asymmetry is deliberate: only the two checks whose job is to stop something can hold an action. The accepted cost is that a broken setting or a broken gate stops reviews until someone repairs it.

---

## 5. Environment Variables Reference

Runtime state defaults to `~/.ignis-broker` with no configuration. These variables override paths or binaries:

| Variable | Default | Used By | Purpose |
| :--- | :--- | :--- | :--- |
| `IGNIS_BROKER_HOME` | `~/.ignis-broker` | broker CLI, hooks | Root for `servers.json`, `.env` and the default data dir |
| `IGNIS_BROKER_DATA` | `$IGNIS_BROKER_HOME` (`ignis-broker --data-dir <dir>` wins) | broker CLI, hooks, runners, update CLI | Daemon lock/info, `onboarding.json`, `update-state.json`, `trusted-local-configs.json`, `audit/`, `spill/`, `blind-review/`, `acceptance-review/`, `review-runs/` |
| `IGNIS_BROKER_CMD` | *(unset: in-process check)* | `hooks/session-start.mjs` | External broker binary for the `SessionStart` status check |
| `IGNIS_MCP_CONFIG_PATH` | `~/.gemini/config/mcp_config.json` | `hooks/session-start.mjs` | MCP config used for the first-run probe |
| `IGNIS_MEMTRACE_CMD` | `memtrace` | `hooks/session-start.mjs`, broker CLI fallback | Binary for the opt-in `memtrace status` check and the broker's `memtrace` CLI fallback |
| `IGNIS_CLAUDE_CMD` | `claude` | `scripts/run-{blind,acceptance,plan}-review.mjs` | Binary for the headless Claude Code reviewer |
| `IGNIS_CODEX_CMD` | `codex` | `scripts/run-{blind,acceptance,plan}-review.mjs` | Binary for the headless Codex CLI reviewer |
| `IGNIS_REVIEW_MAX_DIFF_BYTES` | `20971520` (20 MiB) | `scripts/run-{blind,acceptance}-review.mjs` | Largest diff the runners send to a reviewer |
| `IGNIS_PLAN_REVIEW_MAX_BYTES` | `524288` (512 KiB) | `scripts/run-plan-review.mjs` | Largest plan the plan review reads |
| `DEEPSEEK_API_KEY`, `OPENROUTER_API_KEY`, `OPENCODE_API_KEY`, `COMMANDCODE_API_KEY`, `ANTHROPIC_API_KEY` | *(unset: `.env`)* | broker, `ignis-workers.mjs`, review runners, hooks | Provider keys for workers and review steps; a variable wins over `~/.ignis-broker/.env` |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | broker, `ignis-workers.mjs`, review runners | Another DeepSeek address (`https`, or `http` on your own machine only) |
| `IGNIS_DISABLE_UPDATE_CHECK` | *(unset)* | `hooks/session-start.mjs`, `scripts/ignis-update.mjs` | Set to `1` (or `true`/`yes`) to suppress all update checks regardless of `onboarding.json` |
| `IGNIS_AGY_CMD` | `agy` | `scripts/ignis-update.mjs`, `scripts/run-{blind,acceptance,plan}-review.mjs`, `scripts/broker/onboarding.mjs` | Override the `agy` CLI binary path used during plugin upgrades, model probing, and headless `agy` reviews |
| `IGNIS_PLUGIN_ROOT` | *(derived from script path)* | `scripts/ignis-update.mjs`, `hooks/session-start.mjs` | Override the plugin root directory (primarily for testing) |
| `IGNIS_UPDATE_URL` | `https://github.com/magalz/ignis-swarm/releases/latest` | `scripts/lib/update-check.mjs` | Override the release redirect URL checked for newer versions (primarily for testing) |

`IGNIS_SWARM_WORKER=1` is set by the plugin in the session of a plugin worker, so that the session-start and compaction hooks add no user notices; no guard reads it. The compaction threshold is not an environment variable; it is `compaction.transcriptThresholdKb` in `onboarding.json`.
