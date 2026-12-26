# Commands and Skills Reference

`ignis-swarm` v2.0.0 bundles **11 skills**, **1 always-on rule (`rules/AGENTS.md`)**, **4 custom agents** (`verifier`, `blind-edge-hunter`, `acceptance-auditor`, `doc-auditor`), **5 hooks** and **1 MCP server** (the broker).

In Google Antigravity, every skill in `skills/*/SKILL.md` is loaded via **progressive disclosure** (only its name and description sit in context until activated) and is also directly invocable from the `/` slash-command menu.

---

## 1. Native Antigravity Commands vs. Plugin Skills

The core multi-wave workflow pairs **Antigravity's native commands** with `ignis-swarm`'s skills automatically via `rules/AGENTS.md`:

| Command | Native or Plugin? | Role |
| :--- | :--- | :--- |
| **`/plan <goal>`** | Native Antigravity | Activates Antigravity planning mode and triggers `ignis-plan` (Phase 0). Silently triages the goal into Bootstrap, Build / Change or Investigate (or stops at the Split Gate), picks one of the four execution modes early (`Solo`, `/swarm`, `/boost`, `/teamwork`; the last two need a paid plan), drafts a mode-native plan with the YAGNI gate, frozen contracts, BDD criteria and audit flags (waves for `/swarm`), optionally runs one plan review, and after approval emits a pointer handoff. |
| **`/compact`** | Native Antigravity | Compacts conversation history. You type it yourself through the slash menu, with the `Preserve: ...` payload the agent gave you in the same message; rules, skills, tools, MCPs and artifacts are never removed by `/compact`. An agent cannot run it for you. |
| **`/swarm <instruction>`** | Native Antigravity | Activates Antigravity's native Swarm runtime & message board and triggers `ignis-swarm` (Phases 1–5). |

### Why You Must Use Native `/swarm` (Not `/ignis-swarm` Alone)

If you type **`/ignis-swarm`** directly without invoking native **`/swarm`**, the agent loads the coordinator playbook, **but Antigravity does not activate the native Swarm runtime or unlock the `swarm` tool** (agents are strictly prohibited from starting a swarm unprompted).

**Rule of thumb:**
- To run a multi-agent wave swarm → **always type `/swarm ...`**.
- All other 10 plugin skills work normally when invoked directly with `/ignis-...`.

---

## 2. Complete Skill & Trigger Matrix

| Skill / Command | Triggered Automatically When... | Works Standalone via `/`? | Primary Output |
| :--- | :--- | :--- | :--- |
| **`/ignis-onboarding`** | First interactive session (onboarding neither `completed` nor `skipped`) or user asks to configure global integrations | **Yes** | Updates `~/.ignis-broker/servers.json` & `onboarding.json`; asks to trust a repository-local broker config; offers project setup when pending. The Ignis Workers panel has the same setup (Start setup, Settings tab) |
| **`/ignis-project-setup`** | `SessionStart` shows `[ignis-swarm][Project Setup]`, or user asks to set up or reconfigure the project brief, tracker or backlog | **Yes** | Writes `.agents/rules/ignis-project.md` (shared) or `.ignis-swarm/project-brief.md` (local), plus `.ignis-swarm/project.json` (fingerprint, trackers, backlog) |
| **`/ignis-plan`** | User invokes `/plan` or asks to plan an epic/feature/slice | **Yes** *(runs Phase 0 rules without native `/plan` UI)* | Mode-native approved plan, optional plan-review verdict, `.ignis-swarm/active/` created by `prepare`, and payload-only launch instructions |
| **`/ignis-swarm`** | User invokes native `/swarm` | **No** *(use native `/swarm` instead)* | Wave orchestration, `@verifier` gates, Phase 3 (`@doc-auditor` + brief refresh) & Phase 4–5 closure |
| **`/ignis-broker`** | Agent calls managed MCP servers via `ignis-swarm_broker` | **Yes** | Broker MCP/CLI calls and daemon diagnostics |
| **`/ignis-tdd-bdd`** | Implementing code or tests in a slice or task | **Yes** | Behavioral BDD tests + Red→Green→Refactor implementation |
| **`/ignis-audit-docs`** | Phase 3 (`@doc-auditor`) or recording ADRs/BDRs/playbooks | **Yes** | `docs/adr/ADR-NNN-*.md`, `docs/bdr/BDR-NNN-*.md`, `INDEX.md`, optional per-project tracker sync |
| **`/ignis-review`** | Level 1 `@verifier` or Phase 4 3-lens slice audit (blind review routed per `reviewRouting`) | **Yes** | Proven findings (`file:line` + repro), test integrity check, `PASS \| ISSUES` verdict |
| **`/ignis-bug-fix`** | Standalone bug or regression outside a full slice | **Yes** | Failing repro test → root-cause minimal fix → runtime proof |
| **`/ignis-investigate`** | Parallel read-only codebase investigation or forensics | **Yes** | Ranked evidence report (**Observed** / **Inferred** / **Unknown**) |
| **`/ignis-benchmark`** | Any latency, throughput, memory, or speedup claim | **Yes** | 6-check methodological audit (*Verified* or *Unverified*) |

---

## 3. Workspace State CLI (`scripts/ignis-workspace.mjs`)

`/plan` and `/swarm` keep the active slice in the self-ignored `.ignis-swarm/` folder of the main checkout. The CLI creates and reads that state: `node <plugin-root>/scripts/ignis-workspace.mjs <command> [options]`.

| Command | What it does |
| :--- | :--- |
| `init` | Creates `.ignis-swarm/` (with its self-ignoring `.gitignore`) and prints the root, state dir, branch and base SHA. |
| `write-manifest` | Writes `.ignis-swarm/active/manifest.json` from `--file <path>` or `--stdin`; `--auto-git` fills `baseSha` and `branch`, and `--replace` archives any existing active plan as `superseded` before writing. When the active plan has the same `sliceId`, its `baseSha` and `branch` are kept unless the new manifest sets them. |
| `prepare` | Validates the manifest, plan and optional brief files and creates `.ignis-swarm/active/` atomically: `manifest.json`, `plan.md`, and, when `--briefs-dir` is passed, `briefs/<task-id>.md`. It archives any earlier plan first and, for the same `sliceId`, keeps that plan's `baseSha` and `branch` unless the new manifest sets them. Dot-files, `Thumbs.db` and `desktop.ini` in the briefs folder are ignored. If the last step fails, the earlier plan is put back. |
| `set-status <prepared\|in_progress>` | Updates the active manifest's status. |
| `read-file <rel-path>` | Prints a file from the active plan (for example `plan.md` or a brief). |
| `status` | Prints the active manifest, or `no active plan`. |
| `archive` | Moves the active plan to `.ignis-swarm/archive/<stamp>-<sliceId>`, with an optional `--reason <text>`. It exits 1 when there is no active plan unless `--allow-missing` is passed. |

Every command accepts `--cwd <dir>`, and every command except `read-file` accepts `--json`; `--help` prints the usage. See [ADR-010](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-010-ephemeral-workspace-state.md) and [ADR-015](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-015-atomic-plan-creation-with-prepare.md).

---

## 4. Project Setup & Backlog CLI (`scripts/ignis-project.mjs`)

Manages the project brief (`.agents/rules/ignis-project.md` or `.ignis-swarm/project-brief.md`), per-project setup and trackers (`.ignis-swarm/project.json`), key-file freshness fingerprints, and the local backlog (`.ignis-swarm/backlog.json`): `node <plugin-root>/scripts/ignis-project.mjs <command> [options]`.

| Command | What it does |
| :--- | :--- |
| `detect` | Inspects the repository: `git`, `empty`, `languages`, `packageManagers`, `keyFiles`, `ciFiles`, `packageScripts` and `remote`. |
| `status` | Reports `root`, `setup`, `brief` (`location`, `path`, `exists`, `tracked`), `stale` fingerprint diff, resolved `trackers`, `trackerSource` (`project`, `global`, `none` or `refused`), and `backlog` (`destination`, `tracker`, `open`). |
| `write-brief --file <path> --location shared\|local` | Validates the brief (max 8 KB, frontmatter, YAML-safe values, secret-pattern guard), writes it atomically, computes the key-file fingerprint, and marks `setup: "done"`. |
| `mark-fresh` | Recomputes the SHA-256 fingerprint of key files in `.ignis-swarm/project.json` without changing the brief text. |
| `save (--file <path> \| --stdin)` | Merges `setup`, `brief`, `trackers` and `backlog` into `.ignis-swarm/project.json` (max 64 KB; rejects `version`, `updatedAt`, `fingerprint` and unknown keys). |
| `skip` | Records `setup: "skipped"` in `.ignis-swarm/project.json` so `SessionStart` stops offering setup for this repository. |
| `backlog add --title <text> --source plan\|review\|swarm\|user [--notes-file <path>]` | Appends a new item (`B-<n>`) to `.ignis-swarm/backlog.json` (coordinator-only from the main checkout). |
| `backlog list [--status open\|done\|dropped\|moved\|all]` | Lists local backlog items (defaults to `open`). |
| `backlog close <id> --reason done\|dropped\|moved [--ref <text>]` | Closes an item (`--ref` is required when `--reason` is `moved`). |

Every command accepts `--cwd <dir>` and `--json`; `--help` prints usage. Every writing command (`write-brief`, `mark-fresh`, `save`, `skip`, `backlog add`, `backlog close`) plus `backlog list` refuses to run when git tracks any file under `.ignis-swarm/` or git fails. See [[Getting Started and Onboarding|Getting-Started-and-Onboarding]], [ADR-017](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-017-project-brief-in-native-rules.md) and [ADR-018](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-018-per-project-trackers-and-backlog.md).

---

## 5. Update Alerts CLI (`scripts/ignis-update.mjs`)

Manages opt-in update alerts (`onboarding.json` `updateAlerts.enabled`), ephemeral cache/snooze/skip state (`~/.ignis-broker/update-state.json`, mode `0600`, symlink-refused), and safe upgrades: `node <plugin-root>/scripts/ignis-update.mjs <command> [options]`.

| Command | What it does |
| :--- | :--- |
| `status` | Prints installed version, `alertsEnabled`, `latestVersion`, `updateAvailable`, `snoozeUntil`, `skippedVersions`, and release URL without making network requests. |
| `check` | Runs a rate-limit-free `HEAD` redirect check against GitHub Releases (respects `IGNIS_DISABLE_UPDATE_CHECK=1`), persists cache state, and prints status. |
| `snooze [--hours <1..720>]` | Snoozes update prompts for 24 hours by default (or `<1..720>` hours). |
| `skip <version>` | Permanently skips a specific stable semver (`X.Y.Z`) and clears any active snooze (50-entry FIFO cap). |
| `enable` | Sets `updateAlerts.enabled: true` in `onboarding.json` and clears any active snooze. |
| `disable` | Sets `updateAlerts.enabled: false` in `onboarding.json` (succeeds even if `update-state.json` is corrupt; refused with `not saved:` while a stored review chain is damaged). |
| `install` | Refuses local dev checkouts/symlinks, detects Antigravity Marketplace installs via `agy plugin list --json` (`ignis-swarm@<source>` for validated safe slugs, GitHub fallback), stops the local `ignis-broker` daemon, runs `agy plugin install` from `os.tmpdir()`, verifies `plugin.json`, and updates state. It reports `unchanged`, with the reason, when the version stayed the same, and exits 1 when a newer version is known and was not installed. Guarded by `PreToolUse` (`force_ask`). |

Every command accepts `--json` and `--help`. See [[Getting Started and Onboarding|Getting-Started-and-Onboarding]] and [ADR-019](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-019-opt-in-plugin-update-alerts.md).

---

## 6. Workers CLI (`scripts/ignis-workers.mjs`)

Optional plugin workers run on your own provider key: `deepseek`, `openrouter`, `opencode`, `commandcode` or `anthropic` (OpenRouter, OpenCode and Anthropic are not tested with a real account). Run `node "<plugin-root>/scripts/ignis-workers.mjs" <command>`.

| Command | What it does |
| :--- | :--- |
| `key set <provider>` | Asks for the key, without showing it. Only in a terminal of your own. |
| `key status [<provider>] [--check]` / `key remove <provider>` | Says whether a key is set, or removes it from `~/.ignis-broker/.env`. |
| `models [--provider <provider>]` | Lists the models with their effort levels and prices. |
| `spawn --id <id> --task <text> [--provider <p>] [--model <m>] [--effort <level>]` | Starts a worker. Workers must be turned on first. |
| `status`, `send`, `cancel`, `diff`, `stop` | Follow, message and end workers. |
| `gateway` | A standalone gateway, for DeepSeek only. |

`--help` prints every option. See [[Resilient MCP Broker|Resilient-MCP-Broker]] and [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).

---

## 7. Standalone Playbook Examples

### Standalone Bug Fix (`/ignis-bug-fix`)

Use when a bug doesn't warrant a full multi-wave `/plan` + `/swarm`:

```text
/ignis-bug-fix Token refresh silently drops the `scope` claim when two requests refresh concurrently.
```

What happens:
1. Targeted symbol search + `docs/{adr,bdr}/INDEX.md` check.
2. Writes a **failing automated reproduction test first (Red)** and runs it before touching production code.
3. Traces to root cause (`fix-root-causes`). If 2 fixes sharing an assumption fail, invokes **`attack-the-premise`** before attempt #3.
4. Applies the smallest YAGNI fix (zero narrative inline comments) and proves it passes in runtime.

### Read-Only Investigation (`/ignis-investigate`)

Use for architectural deep dives or incident forensics without risking accidental edits:

```text
/ignis-investigate Trace every place where session cookies are issued, rotated, or invalidated across the API gateway and auth service.
```

What happens:
- Strictly **read-only** (can fan out parallel read-only tracks if inside `/swarm`).
- Every claim cites `file:line`, command output, or git/ADR evidence.
- Separates statements explicitly into **Observed**, **Inferred**, and **Unknown**.

### Performance Audit (`/ignis-benchmark`)

Use before trusting or publishing any performance number (*"Explain the Number"*):

```text
/ignis-benchmark Audit our new JSON parser benchmark claiming a 3.4x speedup over main.
```

Checks all 6 gates:
1. True limiter (CPU, memory/alloc, I/O, lock contention, or harness overhead)
2. Right work measured (no dead-code elimination, warm-cache artifacts, or cold-start bias)
3. Controlled baseline (same machine, base commit, dataset, release build mode)
4. Repeat runs & distribution (median + p95/variance, not a single lucky run)
5. Correctness & zero silent errors/dropped work
6. End-to-end relevance to the real user/system metric

### Direct Diff Audit (`/ignis-review`)

Audit your current branch diff outside a swarm:

```text
/ignis-review Run a Level 2 final audit against main before I open a PR.
```

### Direct TDD Implementation (`/ignis-tdd-bdd`)

Enforce strict Red → Green → Refactor on a single self-contained task:

```text
/ignis-tdd-bdd Add exponential backoff with jitter to the webhook delivery client.
```

### Direct Decision Recording (`/ignis-audit-docs`)

Record a technical or business decision cleanly:

```text
/ignis-audit-docs Record an ADR explaining why we moved rate limiting from in-memory maps to Redis sliding windows.
```
