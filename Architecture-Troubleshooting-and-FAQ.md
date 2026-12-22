# Architecture, Troubleshooting and FAQ

This page describes `ignis-swarm` v1.5.0 (Node 22 or newer).

---

## 1. The 8 Core Engineering Principles (`rules/AGENTS.md`)

`ignis-swarm` enforces 8 concrete engineering principles (cited only when a principle changes a real decision):

1. **`subtract-before-you-add`** — Remove dead weight and redundant layers before adding new code.
2. **`laziness-protocol` (YAGNI)** — Build the smallest change satisfying the requirement; no speculative abstractions.
3. **`prove-it-works`** — Verify the real artifact (tests, runtime output, diff), never *"it compiles"*.
4. **`fix-root-causes`** — Reproduce and trace to the origin before editing.
5. **`test-behavior-not-implementation`** — Assert observable behavior; mock only external boundaries (network, clock, I/O).
6. **`boundary-discipline`** — Validate at boundaries; trust internal types and keep core logic pure.
7. **`attack-the-premise`** — After 2 failed attempts on the same gate, test the shared premise directly before fix #3.
8. **`encode-lessons-in-structure`** — Turn repeated corrections into a lint, test, script, or hook — not prose.

---

## 2. Architecture Decision Records (ADRs)

All foundational decisions live in [`docs/adr/INDEX.md`](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/INDEX.md):

| ID | Decision | Link |
| :--- | :--- | :--- |
| **ADR-001** | Zero-Dependency Node.js ESM Dual-Interface Broker Daemon | [ADR-001](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-001-node-esm-broker-daemon-architecture.md) |
| **ADR-002** | Local-First Config Resolution with Automatic Global Fallback | [ADR-002](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-002-local-first-config-with-global-fallback.md) |
| **ADR-003** | Per-Workspace Process Pooling and Cross-Platform Tree Cleanup | [ADR-003](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-003-per-workspace-pooling-and-cross-platform-cleanup.md) |
| **ADR-004** | Opt-In Onboarding and Deterministic Compaction Checkpoints | [ADR-004](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-004-onboarding-and-compaction-checkpoints.md) |
| **ADR-005** | Cross-Platform Headless Blind Review Runners | [ADR-005](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-005-headless-blind-review-runners.md) |
| **ADR-006** | Enforced Phase 4 Blind Review Routing, 2-Stage Onboarding QOL & Payload-Only Slash Handoffs | [ADR-006](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-006-enforced-phase4-blind-review-routing.md) |
| **ADR-007** | Trust Gate for Repository-Local Broker Configs | [ADR-007](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-007-local-config-trust.md) |
| **ADR-008** | Per-Workspace Review State and Explicit Verdict Contract | [ADR-008](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-008-per-workspace-review-state-and-verdict.md) |
| **ADR-009** | Node.js 22 Minimum and the CI Matrix | [ADR-009](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-009-node-22-minimum.md) |
| **ADR-010** | Ephemeral Self-Ignored Workspace State (.ignis-swarm/) | [ADR-010](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-010-ephemeral-workspace-state.md) |
| **ADR-011** | Adaptive Planning, Phase 0 Plan Review, and Mode Handoffs | [ADR-011](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-011-adaptive-planning-plan-review-and-mode-handoffs.md) |
| **ADR-012** | Stop-Gate Loop-Breaker by Observed Host Payloads and No File-Name Exemption | [ADR-012](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-012-stop-gate-loop-breaker.md) |
| **ADR-013** | Remove Mixed, Deep Review, Completed Status and Handoff Files, with Read-Accept and Write-Refuse | [ADR-013](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-013-removed-planning-surface-read-accept-write-refuse.md) |
| **ADR-014** | Three Plan-Review Strategies and an Inert `--fallback` Flag | [ADR-014](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-014-three-plan-review-strategies.md) |
| **ADR-015** | Atomic Active-Plan Creation with `prepare` | [ADR-015](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-015-atomic-plan-creation-with-prepare.md) |
| **ADR-016** | One Closure Step for Every Execution Mode and Single-Source Launch Payloads | [ADR-016](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-016-one-closure-all-execution-modes.md) |
| **ADR-017** | Project Brief in Native Rules, Deterministic Freshness and a Four-Step Closure | [ADR-017](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-017-project-brief-in-native-rules.md) |
| **ADR-018** | Per-Project Tracker Binding and a Local Backlog | [ADR-018](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-018-per-project-trackers-and-backlog.md) |
| **ADR-019** | Opt-In, Token-Minimal Plugin Update Alerts | [ADR-019](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-019-opt-in-plugin-update-alerts.md) |
| **ADR-020** | DeepSeek ACP Worker Pool, Loopback Gateway Shim, and MCP App Side Panel | [ADR-020](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-020-deepseek-acp-workers-and-mcp-app-panel.md) |
| **ADR-021** | Configurable Review Fallback Chains | [ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md) |
| **ADR-022** | Workspace Lifecycle Transitions and Archive Reason Validation | [ADR-022](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-022-workspace-lifecycle-transitions-and-archive-validation.md) |
| **ADR-023** | Section-Isolated Tolerant Onboarding Load with Fail-Closed Review Routing and Diagnostics | [ADR-023](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-023-section-isolated-onboarding-load-and-diagnostics.md) |
| **ADR-024** | Local Broker Trust Servers Shape Guard and Single-Read Hash-Summary Binding | [ADR-024](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-024-local-broker-trust-shape-guard-and-single-read-binding.md) |
| **ADR-025** | Unified Swarm and Reviewer Mission Control Board | [ADR-025](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-025-unified-swarm-and-reviewer-board.md) |
| **ADR-026** | Reviewer Model Policy: Neon or Carbon Among Gemini Models | [ADR-026](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-026-reviewer-model-policy.md) |
| **ADR-027** | The Phase 4 Gate and Review Settings Fail Closed | [ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md) |
| **ADR-028** | Strict Approval, Loose Rejection in the Review Verdict | [ADR-028](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-028-strict-review-verdict.md) |
| **ADR-029** | Resuming a Hybrid Review Chain | [ADR-029](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-029-resume-hybrid-review-chain.md) |
| **ADR-030** | Headless Reviewers Are Isolated from the Plugin Hooks | [ADR-030](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-030-headless-reviewer-isolation.md) |
| **ADR-031** | Unsafe Paths Are Left Out of Suggested Commands | [ADR-031](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-031-paths-in-suggested-commands.md) |
| **ADR-032** | DeepSeek Models, Thinking and Restored Reasoning | [ADR-032](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-032-deepseek-models-thinking-and-restored-reasoning.md) |
| **ADR-033** | A Tool Call Whose HTTP Answer Is Lost Is Not Repeated | [ADR-033](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-033-lost-http-answer-not-repeated.md) |
| **ADR-034** | The Daemon Lock and a Newer Daemon | [ADR-034](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-034-daemon-lock-and-newer-daemon.md) |
| **ADR-035** | Worker Settings and Cost | [ADR-035](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-035-worker-settings-and-cost.md) |
| **ADR-036** | What a DeepSeek Worker May Read, and Permissions That Cover One Request | [ADR-036](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-036-worker-reads-and-one-time-permissions.md) |
| **ADR-037** | Failed Panel Actions and Finished Review Verdicts | [ADR-037](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-037-failed-panel-actions-and-finished-verdicts.md) |

ADR-017 refines ADR-010 and ADR-016, ADR-018 refines the tracker part of ADR-004, ADR-019 extends ADR-004 and updates the wizard numbering in ADR-018, ADR-020 extends ADR-001, ADR-003, ADR-004, and ADR-009, ADR-021 refines ADR-005, ADR-006, ADR-008, ADR-011, and ADR-014, ADR-022 refines ADR-013 and ADR-015, ADR-023 refines ADR-014 and ADR-021, ADR-024 refines ADR-007, ADR-025 extends ADR-020 and ADR-021, ADR-026 refines ADR-021, ADR-027 refines ADR-005, ADR-006, ADR-019, and ADR-023, ADR-028 refines ADR-008, ADR-029 refines ADR-021 and extends ADR-008, ADR-030 refines ADR-005, ADR-012, and ADR-021, ADR-031 refines ADR-007, ADR-014, and ADR-017, ADR-032 refines ADR-020, ADR-033 refines ADR-002, ADR-034 refines ADR-001, ADR-035 refines ADR-020 and ADR-023, ADR-036 refines ADR-020, and ADR-037 refines ADR-020 and ADR-025; the later ADR wins where they differ.

---

## 3. Troubleshooting Playbook

### Broker MCP bridge timed out or feels stale after updating the plugin
- **Cause:** Antigravity kept an older `mcp-bridge` process in memory from before the plugin update.
- **Fix:** Restart the `ignis-swarm_broker` MCP server (or reload Antigravity). You can also recycle the daemon cleanly from a terminal:
  ```bash
  node <plugin-root>/scripts/ignis-broker.mjs stop
  node <plugin-root>/scripts/ignis-broker.mjs status
  ```

### Windows `ENOENT` when calling a `stdio` MCP server (e.g., npm-installed CLI)
- **Cause:** The command isn't on `PATH` or wasn't resolvable via `PATHEXT`.
- **Fix:** `ignis-broker` automatically resolves `PATHEXT` (`.cmd`/`.bat`/`.exe`) and unwraps Node/npm `.cmd` shims directly to `process.execPath`. Verify the binary is reachable in your shell (`where <cmd>` on Windows or `which <cmd>` on macOS/Linux), or specify its absolute path in `~/.ignis-broker/servers.json`.

### `[ignis-broker Alert] Local config error detected ... Global fallback config is active`
- **Cause:** Your repository's `.agents/ignis-broker.json` is invalid, **untrusted**, or **changed since it was trusted** (the reason is in the parentheses; `status` prints the same text as `local_config_error`).
- **Fix:** For invalid JSON, validate the file with a JSON linter. For an untrusted or changed file, review it, then run `node <plugin-root>/scripts/ignis-broker.mjs trust --cwd <repo>`; `trust --list` shows each recorded file as `trusted`, `changed` or `missing`. The broker uses `~/.ignis-broker/servers.json` meanwhile, so your workflow isn't blocked. See [[Resilient MCP Broker|Resilient-MCP-Broker]].

### A local broker config is trusted but lists no servers
- **Cause:** the file uses the key `mcpServers` instead of `servers`. It parses as zero servers without an error, and `trust` still succeeds.
- **Fix:** use `{"version":1,"servers":{"<name>":{"transport":...}}}` as described in [[Resilient MCP Broker|Resilient-MCP-Broker]], then run `trust` again, because the file changed.

### `Stop` hook blocks turn exit with `Unindexed decision file` or `detected ...`
- **Cause:** Either a new `docs/adr/ADR-NNN-*.md` / `docs/bdr/BDR-NNN-*.md` file was not added to `INDEX.md`, or your staged/unstaged git diff introduced a banned shortcut (`.only(`, `.skip(`, `#[ignore]`, `t.Skip`, `@ts-ignore`, `eslint-disable`, bare `// nolint`, or `TODO`/`FIXME`).
- **Fix:** Add the missing row to `INDEX.md` or remove the shortcut from your diff; the hook clears automatically on the next turn.
- **After two blocks in one turn:** the gate has already blocked twice, so a third or later attempt runs the same checks but does not block again. It writes the remaining issues to stderr and lets the turn end, so a persistent issue is reported but not enforced. See [ADR-012](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-012-stop-gate-loop-breaker.md).

### `PreToolUse` blocked a git command
- **Cause:** the `PreToolUse` command rules (`hooks/command-rules.mjs`) deny `--no-verify` (and `commit -n`), a `core.hooksPath` override, force pushes naming `main`/`master`, deleting them on a remote, `git reset --hard`, and root or home deletion. They ask for your confirmation (`force_ask`) on other force pushes, `git push --mirror`, `git clean -f`, `ignis-broker trust`, `ignis-update.mjs install`, and command lines too nested or large to analyse.
- **Fix:** Run the underlying hook or check instead of bypassing it, use a reversible operation (e.g., `git stash` / `git checkout -- <file>`), or rewrite history on a feature branch, where a force push asks instead of denying. The rules are a best-effort pattern scan, not a sandbox. Full list and limits: [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]].

### A save or `ignis-update disable` is refused with `not saved:`
- **Cause:** a stored review chain is damaged (invalid step, refused model or too many steps), and the save neither replaces that chain nor moves that section to a strategy that needs no chain.
- **Fix:** run `/ignis-onboarding` and choose the chain again. If `onboarding.json` is not valid JSON or not an object, correct the file, or run `ignis-broker onboarding --reset`, which discards every saved choice.

### A client says the daemon `is newer than this client`
- **Cause:** an older client found a running daemon of a newer major version. The daemon is left running ([ADR-034](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-034-daemon-lock-and-newer-daemon.md)).
- **Fix:** restart the session so it loads the installed plugin, or update `ignis-swarm`.

### A DeepSeek worker spawn is refused
- **Cause:** workers are off until you turn them on with `/ignis-onboarding` (Q7), the settings file cannot be loaded, `DEEPSEEK_API_KEY` is missing, the model name is not accepted, or the saved `maxWorkers` are already open.
- **Fix:** follow the message. A worker that waits for a message counts until `worker_stop`. See [[Resilient MCP Broker|Resilient-MCP-Broker]].

### `ignis-update.mjs install` refused with `local_checkout` or `manual_required`
- **Cause:** `local_checkout` triggers when the plugin root is a symlink, contains a `.git` directory/file, or lives outside `~/.gemini/config/plugins/` (so the installer never overwrites a local development clone). `manual_required` triggers when `agy` is not on `PATH`.
- **Fix:** For a local dev clone, update via `git pull` instead of `ignis-update.mjs install`. When `agy` is unavailable on `PATH`, run the printed `manualCommand` (`agy plugin install https://github.com/magalz/ignis-swarm` or your Marketplace command) from a shell where `agy` is installed.

### Native or `/swarm` reviewer (`blind-edge-hunter` / `acceptance-auditor`) denied by `PreToolUse`
- **Cause:** one of these:
  - The model is refused for review. Among Gemini models only Neon and Carbon may review; Hydrogen, Helium, Orchestrator, other Gemini families and the bare aliases `pro` and `flash` are refused ([ADR-026](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-026-reviewer-model-policy.md)).
  - The call is an `invoke_subagent` reviewer call, which must go through the runner.
  - The `swarm` call adds the reviewer with `fork`, or names no model.
  - The chain starts with an external CLI (`claude`/`codex`) and there is no fresh `swarm_handoff` for that role, the current `HEAD` and the current chain that allows the model (or a workspace root is `blocked`).
  - `onboarding.json` cannot be read, the review chain is unconfigured, or the gate itself failed.
- **Fix:** pass an allowed model slug (for example `gemini-4-neon-high` or `claude-opus-5-5-medium`), without `fork`. For external-first chains, run the runner first for each git root: `node <plugin-root>/scripts/run-blind-review.mjs --base <base-sha> --backend auto --execution-context swarm --cwd "<root>" --json` (or `run-acceptance-review.mjs` for acceptance). If the external CLI steps fail and the chain reaches an `agy` segment, the runner records `swarm_handoff` with `allowedSwarmModels` and the gate opens for those slugs. See [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] and [ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md).

### A runner returns `swarmHandoff: true` with a `stateError`, or a resume is refused
- **Cause:** the handoff was not recorded, so the gate will not accept the reviewer. A resume with `--start-index` that skips an external CLI step is accepted only when the stored handoff has the same `HEAD` and chain, is at most 2 hours old, and points at that index ([ADR-029](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-029-resume-hybrid-review-chain.md)).
- **Fix:** run the runner again with `--backend auto` and without `--start-index` or `--model`. After a new commit or a chain change, the chain starts again from the beginning.

### Headless blind review (`claude` or `codex`) failed or hit quota
- **Behavior:** the runner goes on to the next step of the chain. When every step fails, it returns `blocked: true` with a `reason` and the `attempts`. That is not an approval: report `BLOCKED`.
- **Verify auth independently** (this sends a real one-word prompt and spends usage; it exits 0 even when it fails, so read the `ok` field):
  ```bash
  node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend claude
  node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend codex
  ```

### `[ignis-swarm][Project State Alert] git tracks files under .ignis-swarm/; project state is ignored.`
- **Cause:** One or more files under `.ignis-swarm/` (in any letter case) are tracked by git. Because `.ignis-swarm/` holds machine-local tracker bindings and local briefs, `ignis-swarm` refuses to trust or write project state while it is tracked (so a cloned repository cannot redirect trackers or inject state).
- **Fix:** Untrack the folder without deleting local files, and keep `.ignis-swarm/.gitignore` (`*`):
  ```bash
  git rm -r --cached .ignis-swarm
  ```

### `[ignis-swarm][Project State Alert] .ignis-swarm/project.json` or `backlog.json` is invalid or unreadable
- **Cause:** The JSON file failed to parse or validate (or a fingerprinted key file in `project.json` could not be read). The CLI never overwrites a broken `backlog.json`, and `SessionStart` never echoes file contents.
- **Fix:** Inspect the file directly or run `node <plugin-root>/scripts/ignis-project.mjs status` to see the exact validation error, then fix the JSON or re-run `/ignis-project-setup`.

### Want to re-run `/ignis-onboarding` from scratch
- Run `/ignis-onboarding` directly in chat, or reset the state file via CLI:
  ```bash
  node <plugin-root>/scripts/ignis-broker.mjs onboarding --reset
  ```

---

## 4. Frequently Asked Questions (FAQ)

**Q: Why do all 11 `ignis-*` skills appear in the `/` menu even when some are workflow stages?**  
Antigravity exposes every `skills/*/SKILL.md` in the `/` autocomplete menu (with progressive disclosure so they don't bloat context until activated). Ten of the eleven skills work directly when invoked standalone — the only exception is `/ignis-swarm`, where you should always invoke Antigravity's native **`/swarm`** so the native Swarm runtime and message board start.

**Q: Where are issue trackers configured now?**  
Per project, through **`/ignis-project-setup`**, stored in machine-local `.ignis-swarm/project.json` (`trackers` with `kind`, `mcpServer` and `ref`, plus `backlog`). Global onboarding (`/ignis-onboarding`) no longer asks a tracker question. Projects without project setup (`setup: "pending"` or `"skipped"`) still fall back to any legacy global `trackers` stored in `~/.ignis-broker/onboarding.json`.

**Q: What lives in `.ignis-swarm/` vs `.agents/rules/ignis-project.md`?**  
`.ignis-swarm/` is self-ignored and machine-local: `active/` (ephemeral plan state), `project.json` (setup status, key-file fingerprint, trackers, backlog destination), `backlog.json` (local backlog) and `project-brief.md` (when you choose the local brief). The default shared brief lives at `.agents/rules/ignis-project.md`, is committed to the repository, and is loaded natively by Antigravity.

**Q: What does "project state is ignored" mean?**  
Git tracks one or more files under `.ignis-swarm/` (or git failed inside a git repository, leaving tracked state unknown). In that state `trackerSource` is `"refused"`: no project trackers are used, no local brief pointer is shown, and project-state writing commands plus `backlog list` refuse to run. Untrack `.ignis-swarm/` (`git rm -r --cached .ignis-swarm`) to clear it.

**Q: How do I skip or redo project setup?**  
When `/ignis-project-setup` offers setup, choose **Later** to be asked again next session, or **Never** (or run `node <plugin-root>/scripts/ignis-project.mjs skip`) to record `setup: "skipped"` and stop prompts for that repository. To set up or reconfigure at any time later, run `/ignis-project-setup`.

**Q: Will first-run onboarding interrupt my subagents or `/swarm` workers?**  
No. `hooks/session-start.mjs` checks `isInteractiveUserSession(payload)` and suppresses onboarding notices on all subagents and `/swarm` workers.

**Q: Does `ignis-swarm` modify my `~/.gemini/config/mcp_config.json`?**  
Never. `discover-mcp`, `register-mcp`, and `import-mcp` only read `~/.gemini/config/mcp_config.json` and write broker-managed definitions to `~/.ignis-broker/servers.json`. `register-mcp` and `import-mcp` also move literal `env` and header secrets out of that file into `~/.ignis-broker/.env`.

**Q: Does `ignis-swarm` require `npm install` or external packages?**  
No. The entire plugin (hooks, MCP broker, onboarding CLI, blind review runner, and test suite) is 100% zero-dependency Node.js ESM (Node 22 or newer).

**Q: How do I run the plugin's own test suite and strict validation?**  
```bash
agy plugin validate --strict .
node --test --test-timeout=180000 tests/*.test.mjs
```
