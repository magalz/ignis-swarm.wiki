# Getting Started and Onboarding

This guide covers installing `ignis-swarm` v2.0.0, completing the setup in the Ignis Workers panel or with the `/ignis-onboarding` wizard, running `/ignis-project-setup` for a repository, the persisted `~/.ignis-broker/onboarding.json` state, and reconfiguring or resetting your setup later. The wizards are defined in [`skills/ignis-onboarding/SKILL.md`](https://github.com/magalz/ignis-swarm/blob/main/skills/ignis-onboarding/SKILL.md) and [`skills/ignis-project-setup/SKILL.md`](https://github.com/magalz/ignis-swarm/blob/main/skills/ignis-project-setup/SKILL.md); this page summarizes both.

---

## 1. Prerequisites

- **Google Antigravity** (App or `agy` CLI)
- **Node.js 22 or newer** on `PATH` (used by all lifecycle hooks, the bundled MCP broker and the headless blind review runner; zero npm dependencies). See [ADR-009](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-009-node-22-minimum.md).
- **Git** (used by `stop-gate.mjs`, `run-blind-review.mjs` and repo-root discovery)

---

## 2. Installing `ignis-swarm`

### From GitHub

```bash
agy plugin install https://github.com/magalz/ignis-swarm
```

### From a Local Clone (for development or customization)

```bash
git clone https://github.com/magalz/ignis-swarm.git
cd ignis-swarm
agy plugin validate --strict .
agy plugin install .
```

### Verify Installed Components

```bash
agy plugin list
```

You should see `ignis-swarm (enabled, 2.0.0)` with **11 skills, 4 agents, 1 rule, 5 hooks and 1 MCP server**. The four agents are `verifier`, `acceptance-auditor`, `doc-auditor` and `blind-edge-hunter`.

### Updating & Opt-In Update Alerts

Update checks are **off by default** (no network request and zero prompt tokens unless enabled). Enable them during `/ignis-onboarding` (Q6) or via `scripts/ignis-update.mjs`:

```bash
node <plugin-root>/scripts/ignis-update.mjs enable
node <plugin-root>/scripts/ignis-update.mjs check
node <plugin-root>/scripts/ignis-update.mjs install
```

When enabled, `SessionStart` performs a bounded `HEAD` redirect check against GitHub Releases at most once every 24 hours (6-hour backoff on network failures). When a newer stable release is available, the agent presents 4 strictly neutral choices at the end of its turn (**Install now**, **Remind me tomorrow**, **Skip this version**, or **Disable update alerts**). `install` stops the local `ignis-broker` daemon first, detects Antigravity Marketplace installs via `agy plugin list --json` (`ignis-swarm@<source>` for validated safe slugs, falling back to GitHub), refuses to overwrite local git checkouts or symlinks, and requires explicit confirmation via `PreToolUse`. Set `IGNIS_DISABLE_UPDATE_CHECK=1` to suppress all checks regardless of saved config. Design details: [ADR-019](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-019-opt-in-plugin-update-alerts.md).

---

## 3. First-Run Onboarding (`/ignis-onboarding`)

When you start your **first interactive user session** in a project workspace (a directory containing `.git`, `.ignis-swarm`, `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, or `docs`), `hooks/session-start.mjs` checks `onboarding.json`. While onboarding is not done, it injects a one-time `[ignis-swarm][First-Run Onboarding Required]` notice that tells the agent to load `ignis-onboarding` and names the exact broker CLI path to use.

Onboarding counts as done when `completed` is `true` **or** `skipped` is `true`.

> **Subagent isolation:** subagents and `/swarm` workers never receive the onboarding notice; only main interactive sessions do.

You can also invoke `/ignis-onboarding` at any time to reconfigure.

The same setup is in the Ignis Workers panel. Both write the same files, so you can use either one.

### Setup in the panel

Ask the agent to open the Ignis Workers panel (it calls `worker_board`). Until the setup is done or skipped, the panel offers **Start setup**. It asks one question per screen: MCP servers, Memtrace, provider workers (with provider, key, model and effort), code review, plan review, `/boost` and `/teamwork`, update alerts, then a summary. Keys and MCP servers are saved at once; everything else is saved at the end.

The **Settings** tab changes the same settings later, in these sections: **Provider keys** (add, replace, remove), **Workers** (on or off, provider, model, effort, how many at once, sandbox), **Code review** and **Plan review** (the steps), **MCP servers** (add them to the broker) and **More** (Memtrace, update alerts, `/boost` and `/teamwork`, the transcript size of the compaction notice). Changes are saved with **Save**; keys and MCP servers are saved at once.

A key is typed in the panel or in a terminal of your own, never in the chat. The panel seals it before it leaves the page ([ADR-061](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-061-panel-settings-and-sealed-keys.md)). A key set in the environment is changed where it is set. The panel does not offer to trust a repository's broker config, does not set up a project and runs no smoke test.

In the examples below, `<broker>` stands for `node <plugin-root>/scripts/ignis-broker.mjs`.

### Step 1: Environment Probe

```bash
<broker> onboarding --probe [--cwd <repo>]
```

This read-only probe reports (secrets redacted):
- **Discovered MCP servers** from `~/.gemini/config/mcp_config.json`, with `alreadyManaged`, `disabled` and `suggestedPerWorkspace` flags. The broker's own entry is excluded.
- **Local CLI availability** (`claude`, `codex`, `agy`, `memtrace`).
- **Antigravity (`agy`) models** (`agy.claudeModels`, `agy.geminiNeonModels` and `agy.geminiCarbonModels`; refused reviewer models are left out; `agy.geminiHeliumModels` for workers). `agy.error` says why the list could not be read, `agy.reviewNotice` says that the account lists no Gemini reviewer, so the review needs a Claude or Codex step, and `agy.workerNotice` says that it lists no Helium model for coding workers.
- **Claude Code and Codex models**, read from the files those programs keep.
- **Which worker providers have a key** (`workers.keys`).
- **`localBrokerConfig`:** `null` when the repository has no `.agents/ignis-broker.json`; otherwise its path, whether it is trusted, and its redacted servers.

The wizard then runs `onboarding --get` and shows any `warnings` about damaged stored settings. When `onboarding.json` cannot be loaded (invalid JSON, not an object, or an invalid value such as `tracker.kind`), the wizard shows the error and asks whether you correct the file yourself or run `onboarding --reset`, which discards every saved choice. The Settings tab of the panel shows the same error and the reset command.

### Trust step (only when a repository-local broker config is untrusted)

A repository can ship `.agents/ignis-broker.json`, and that file can start commands on your machine. The broker therefore ignores it until you trust that exact file:

1. The wizard shows the file path and its redacted servers, and asks whether to trust it.
2. On yes, it runs `<broker> trust --cwd <repo>`, which records the file's SHA-256. The permission hook always asks you to confirm `trust`, even when an agent runs it.
3. On no, nothing changes: the broker keeps using the global config and reports the local one as untrusted.

Editing the file afterwards voids the trust, and `${VAR}` references are never expanded in a local config. Details, limits and the file format: [[Resilient MCP Broker|Resilient-MCP-Broker]], [ADR-007](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-007-local-config-trust.md) and [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).

### Step 2: The Interactive Questions (Q1 to Q7, plus Q8–Q9)

Every choice is presented neutrally, with no recommended or default option. Questions come in two batches: **Q1 to Q7**, then **Q8 and Q9 only when Q3 or Q5 needs `agy` model selection, custom steps (also on a worker provider), or an external CLI**. There is no issue-tracker question here: tracker binding and registration (Linear, ItsAPlan, GitHub, GitLab) moved to `/ignis-project-setup` in v1.4.0.

| Question | Mode | What it configures |
| :--- | :--- | :--- |
| **Q1: MCP Broker** | Multi-select | Which discovered MCP servers `ignis-broker` manages (all, individual names, or none). Never edits your `mcp_config.json`. |
| **Q2: Opt-In Memtrace** | Single-select | Enables the `SessionStart` Memtrace health check and, when a `memtrace` MCP server is configured, routes it through the broker. |
| **Q3: Phase 4 Reviewer Fallback Chain** | Single-select | Ordered 1–5 step fallback chain (`reviewRouting.strategy: "chain"`, `fallbackChain`) for `run-blind-review.mjs` and `run-acceptance-review.mjs`: presets (`External CLI -> Internal Quota Claude -> Gemini Neon High`, `Internal Quota Claude -> Gemini Neon High`, `External CLI -> Gemini Neon High`, `Gemini Neon High only`) or a custom 1–5 step chain (`claude`, `codex`, `agy` or a worker provider). Among Gemini models only Neon and Carbon may review; a Carbon choice comes with a cost notice. |
| **Q4: Antigravity Plan Tier** | Single-select | `executionModes.paidPlan`. **Yes** → `true`: `/plan` includes `/boost` and `/teamwork` whenever they fit. **No** → `false`: `/plan` keeps them in the tradeoff table marked "not available on your plan" and never recommends them. **Not sure / skip** → `null`: `/plan` tags them `(Paid plan)`, says the tier is not recorded, and offers to record it. |
| **Q5: Phase 0 Plan Review** | Single-select | `planReview.strategy`: `disabled`, `native_subagent` (fresh-context Antigravity plan reviewer), or `chain` (reuse Phase 4 chain, pick a preset, or build a custom 1–5 step chain; default `effort: "medium"`). Among Gemini models only Neon and Carbon may review. |
| **Q6: Opt-In Update Alerts** | Single-select | `updateAlerts.enabled`. **Yes** → `true`: `SessionStart` checks for newer stable releases at most once every 24 hours via a bounded `HEAD` redirect check. **No** → `false` (default): zero network requests and zero prompt tokens. |
| **Q7: Opt-In Provider Workers** | Single-select | `workers.enabled`. **No** (default) uses Antigravity native workers only and keeps a saved provider and model. **Yes** then asks for the provider, shows the `key set` command when there is no key, and asks for the model and effort. No worker can be spawned until this is on. See [Provider Keys, Workers and Reviewers](#provider-keys-workers-and-reviewers). |
| **Q8: Internal Quota (`agy`) Models & Custom Chain Steps** *(only if Q3 or Q5 needs `agy` selection or a custom chain)* | Single-select | Selects probed `agy.claudeModels` / `agy.geminiNeonModels` / `agy.geminiCarbonModels` slugs (e.g. `claude-opus-5-5-medium`, `gemini-4-neon-high`) or confirms 1–5 custom chain steps (`claude`, `codex`, `agy` or a worker provider with a key). |
| **Q9: External CLI Backend** *(whenever Q3 or Q5 includes an external CLI step)* | Single-select | `claude` (Claude Code CLI, Opus; `effort: "medium"` unless overridden) or `codex` (a probed Sol model slug, or the Codex config default; `effort` is `null` or a level). Optionally runs a smoke test. |

The smoke test sends a one-word prompt to any configured step and spends real usage. `agy` needs `--model <slug>`; a worker provider needs `--model <id>`, and `--effort <level>` when the model has levels:

```bash
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend <claude|codex|agy|provider> [--model <model>] [--effort <level>]
```

It exits 0 even when it fails, so read the printed `ok` field. See [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]].

### Step 3: Automatic Registration, Persistence and Project Setup Offer

Based on your answers, the wizard runs the broker CLI to:

1. **Register managed MCPs** with `register-mcp --all` or `register-mcp --servers a,b`, plus `--per-workspace <names>` for servers the probe marks `suggestedPerWorkspace`. Literal `env` and `headers` secrets move to `~/.ignis-broker/.env`. Same-named servers are replaced, so re-registering resets their `--per-workspace` and `--cli-fallback` settings.
2. **Memtrace** (Q2 = Yes): registers an existing `memtrace` server per workspace with `--cli-fallback memtrace=memtrace`, so that when the Memtrace MCP server cannot start the broker answers `find`, `callers`, `callees` and `impact` calls through the local `memtrace` CLI. The CLI cannot create a stdio server; if none was discovered, add Memtrace's MCP server to your client config and re-run onboarding.
3. **Persist the answers** to `onboarding.json` (see section 5 below). The save output can carry `notices` (for example the Carbon cost notice, or a provider step that could not be checked). A save that refuses a step saves nothing. A save refused with `not saved:` names a damaged stored chain; the wizard asks you to choose that chain again.
4. **Offer project setup:** when the current folder is a project and `ignis-project.mjs status --json` reports `setup: "pending"`, the wizard loads `ignis-project-setup` so you can choose now, later or never for this repository.

---

## Provider Keys, Workers and Reviewers

Plugin workers and review steps can run on **DeepSeek**, **OpenRouter**, **OpenCode**, **Command Code** or **Anthropic** (`deepseek`, `openrouter`, `opencode`, `commandcode`, `anthropic`) with your own key. The provider bills it. OpenRouter, OpenCode and Anthropic were not tested with a real account: see [[Resilient MCP Broker|Resilient-MCP-Broker]] for what each needs.

Save a key in the Settings tab, or in a terminal of your own. `<plugin-root>` is the plugin folder, normally `~/.gemini/config/plugins/ignis-swarm`:

```bash
node "<plugin-root>/scripts/ignis-workers.mjs" key set <provider>      # asks for the key, never as an argument
node "<plugin-root>/scripts/ignis-workers.mjs" key status --check
node "<plugin-root>/scripts/ignis-workers.mjs" key remove <provider>
node "<plugin-root>/scripts/ignis-workers.mjs" models [--provider <provider>]
```

The key is saved in `~/.ignis-broker/.env`. A variable of the environment with the same name (`DEEPSEEK_API_KEY`, `OPENROUTER_API_KEY`, `OPENCODE_API_KEY`, `COMMANDCODE_API_KEY`, `ANTHROPIC_API_KEY`) wins over the file.

**Review steps on a provider key.** A step `{ "provider": "commandcode", "model": "deepseek/deepseek-v4.1-flash", "effort": "max" }` in `reviewRouting.fallbackChain` or `planReview.fallbackChain` runs that model, also when workers are off. A save checks the model and effort against the provider's list; when it cannot (no key, no network), it saves with a notice. When the step fails, the chain goes on to its next step. See [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] and [ADR-060](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-060-claude-format-and-reviewers-on-the-users-keys.md).

**Effort of a Codex step.** `low`, `medium`, `high`, `xhigh`, `max` or `null`. `null` is the default and leaves the effort to your Codex settings ([ADR-062](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-062-codex-effort.md)).

---

## 4. Project Setup (`/ignis-project-setup`)

After global onboarding is completed or skipped, the first interactive session in a project shows a `[ignis-swarm][Project Setup]` notice offering **`ignis-project-setup`**. You can also invoke `/ignis-project-setup` at any time to reconfigure. Design details: [ADR-017](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-017-project-brief-in-native-rules.md) and [ADR-018](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-018-per-project-trackers-and-backlog.md).

### What `ignis-project-setup` Does

1. **Status:** runs `ignis-project.mjs status --json --cwd "<root>"`.
   - If `trackerSource` is `"refused"` (git tracks files under `.ignis-swarm/` or git failed), it stops without writing anything.
   - If `setup` is already `"done"` or `"skipped"`, it stops unless you asked to reconfigure. On reconfigure with an existing brief, it jumps to the questions with the current values and rewrites the brief only if the text or location changed; when no brief exists (for example after an earlier skip), it runs detection from step 3.
   - **Short path:** if `setup` is `"pending"` and a teammate already committed `.agents/rules/ignis-project.md` (`brief.exists` and `brief.tracked` are both `true`), it skips detection and drafting, asks only the tracker and backlog choice, connects the tracker if needed, saves `project.json`, and runs `mark-fresh` without rewriting the committed brief.
2. **Offer:** asks **now**, **later** (change nothing; offer comes back next session) or **never** (`ignis-project.mjs skip`, stops prompts for this repository).
3. **Detect:** runs `ignis-project.mjs detect --json --cwd "<root>"` to inspect languages (from `git ls-files`), package managers (from lockfiles), key files, CI files, `package.json` script names, the `origin` remote host/kind, whether `.git` is present, and whether the repository is empty.
4. **Bounded investigation:** reads the README and the detected key files, CI files and package scripts (about a dozen reads at most; no walking the source tree; skipped when `empty` is `true`). When Memtrace is enabled and indexed, its codebase briefing may replace reads. It never writes a generated codebase summary.
5. **Draft:** fills the brief template (`Purpose`, `Commands`, `Layout`, `Conventions`, `Constraints`, `Delivery`), dropping empty sections. The brief holds only facts an agent cannot cheaply discover, verified from step 4 or confirmed by you, stays under **8 KB**, starts with YAML frontmatter containing only `trigger: always_on` and a YAML-safe non-empty `description`, and is checked against secret patterns (private-key/certificate headers, AWS, GitHub, GitLab, Slack and OpenAI-style keys). Never copy values from `.env` or config files; name variables only.
6. **Questions:** asks at most **four open questions** (purpose; conventions no tool enforces; fragile or do-not-touch areas; delivery — skipping any already answered) plus **two choices**:
   - **Choice 1 — Brief location:** `shared` (default) or `local` (offered only when `detect` reports `git: true`).
   - **Choice 2 — Tracker and backlog destination:** local backlog, GitHub, GitLab, Linear, ItsAPlan, or another MCP server, suggested from `detect.remote.kind`, `gh`/`glab` availability, and `onboarding --probe`.
7. **Connect a tracker** (when needed):
   - **Linear:** either installs via the official Marketplace card (`antigravity-plugins-partners/plugin/linear`) or registers in the broker with `add-http-mcp linear https://mcp.linear.app/mcp --auth-env LINEAR_API_KEY`.
   - **ItsAPlan:** if not already in `mcp_config.json`, asks only for the Streamable HTTP URL and runs `add-http-mcp itsaplan <url> --auth-env ITSAPLAN_TOKEN`.
   - **GitHub / GitLab via `gh` or `glab`:** no broker registration (`mcpServer: null`).
   - **Another MCP server:** uses its name from `onboarding --probe` as `mcpServer`.
   - The broker sends a static `Authorization: Bearer` header and runs no OAuth flow; add `NAME="value"` to `~/.ignis-broker/.env` yourself and never paste tokens into chat.
8. **Write & commit offer:** validates and writes the brief via `write-brief`, saves the tracker/backlog choices via `save`, and for the `shared` location offers to commit `.agents/rules/ignis-project.md` (committed only on your yes, because `/swarm` workers and blind reviews only see a committed brief).

### Where the Brief Lives and Why

- **Shared (default) — `.agents/rules/ignis-project.md`:** committed with the repository, with `trigger: always_on`. Antigravity loads `.agents/rules/*.md` natively in the App, CLI and IDE, so the plugin never injects brief text through a hook (ADR-010 §4). Once committed, `/swarm` worktrees inherit it automatically and changes are reviewed in pull requests.
- **Local — `.ignis-swarm/project-brief.md`:** machine-local and git-ignored, for a repository you do not want to commit to. Only offered inside a git repository: `SessionStart` prints a fixed pointer (`Read .ignis-swarm/project-brief.md before planning or editing.`) only when `.git` exists and git confirms that nothing under `.ignis-swarm/` is tracked. `/swarm` worktrees do not inherit `.ignis-swarm/`, so the coordinator copies needed brief facts into worker briefs.

### How Freshness Works

`write-brief` and `mark-fresh` record SHA-256 hashes of the repository's key files (manifests, lockfiles, CI files and tool-version files, up to 3 path segments, symlink/junction-checked) in `.ignis-swarm/project.json` under `fingerprint.files`. At `SessionStart`, the hook compares those hashes using plain file reads (no subprocess) and, when `changed + added + removed > 0`, prints only the count and the `status --json` command. At closure, every execution mode checks `status --json` and either edits a copy of the brief and saves it with `write-brief` (if the slice changed what the brief states) or runs `mark-fresh` (if the fingerprint is stale). `/swarm` runs this refresh at the end of Phase 3, before Phase 4 review.

### Per-Project Trackers and the Backlog

Trackers and the backlog destination live in machine-local `.ignis-swarm/project.json`, never in a committed file:
- If git tracks any file under `.ignis-swarm/` (in any letter case), or git fails inside a git repository, `trackerSource` is `"refused"`: trackers are disabled, no local brief pointer is shown, and all state-writing commands plus `backlog list` refuse to run.
- A project with `setup: "pending"` or `"skipped"` keeps using any legacy global trackers from `onboarding.json` (`trackerSource: "global"`). A project with `setup: "done"` uses only its own `trackers` list (even when empty).
- Deferred work goes to either the local `.ignis-swarm/backlog.json` (`backlog: "local"`, default) or the project's first tracker (`backlog: "tracker"`).
- External backlog issues are created only after you confirm **one batch that names the tracker kind and `ref`** (because issues may be public). When an external tracker call fails, the item falls back to `.ignis-swarm/backlog.json` and the agent reports it.

### Project CLI (`scripts/ignis-project.mjs`)

In the examples below, `<project>` stands for `node <plugin-root>/scripts/ignis-project.mjs`. All commands accept `--cwd <dir>` and `--json`.

```bash
<project> status --json
<project> detect --json
<project> write-brief --file <tmp.md> --location shared
<project> save --file <choices.json>
<project> mark-fresh
<project> skip
<project> backlog add --title "Follow up on parser edge case" --source plan
<project> backlog list --status open
<project> backlog close B-1 --reason moved --ref "#42"
```

Example `status --json` output:

```json
{
  "root": "/path/to/repo",
  "setup": "done",
  "brief": {
    "location": "shared",
    "path": ".agents/rules/ignis-project.md",
    "exists": true,
    "tracked": true
  },
  "stale": { "changed": 0, "added": 0, "removed": 0, "files": [] },
  "trackers": [
    { "kind": "github", "mcpServer": null, "ref": "owner/repo" }
  ],
  "trackerSource": "project",
  "backlog": {
    "destination": "tracker",
    "tracker": { "kind": "github", "mcpServer": null, "ref": "owner/repo" },
    "open": 0
  }
}
```

---

## 5. `onboarding.json` Schema

Default location: `~/.ignis-broker/onboarding.json` (overridable through `IGNIS_BROKER_HOME` or `IGNIS_BROKER_DATA`).

```json
{
  "version": 1,
  "completed": true,
  "skipped": false,
  "completedAt": null,
  "brokerManagedServers": ["context7", "serena"],
  "memtrace": { "enabled": true },
  "reviewRouting": {
    "strategy": "chain",
    "fallbackChain": [
      { "provider": "codex", "model": null, "effort": null },
      { "provider": "agy", "model": "claude-opus-5-5-medium", "effort": null },
      { "provider": "agy", "model": "gemini-4-neon-high", "effort": null }
    ],
    "headlessBackend": null,
    "headlessModel": null,
    "effort": "medium"
  },
  "compaction": { "transcriptThresholdKb": 550 },
  "planReview": {
    "strategy": "disabled",
    "fallbackChain": null,
    "headlessBackend": null,
    "headlessModel": null,
    "effort": "medium"
  },
  "executionModes": { "paidPlan": null },
  "updateAlerts": { "enabled": false },
  "workers": {
    "enabled": false,
    "provider": "deepseek",
    "defaultModel": "deepseek-flash",
    "maxWorkers": 4,
    "sandbox": true
  }
}
```

### Key Fields
- `completed` / `skipped`: a save sets `completed: true` unless the input has `skipped: true`; an explicit `completed: false` is kept. `completedAt` is filled in when `null`. `--skip` stores `skipped: true, completed: false`.
- `tracker` / `trackers` *(legacy global fallback)*: the wizard no longer writes these fields, and a save without them preserves any stored global list (`onboarding --get` still prints them). Projects with `setup: "pending"` or `"skipped"` keep using the stored global list (`kind`: `none`, `linear`, `itsaplan`, `github` or `other`). Configure per-project trackers with `/ignis-project-setup` instead.
- `memtrace.enabled`: when `true`, `SessionStart` runs `memtrace status` (3 s timeout) and `/plan` queries Memtrace for prior slice context.
- `reviewRouting`: `strategy: "chain"` with `fallbackChain` (1–5 ordered steps `{ provider, model, effort }` across `claude`, `codex`, `agy` and the five worker providers; `agy` takes no `effort`, and a provider step needs a model id and, when the model has levels, an effort; default is `[{ provider: "agy", model: "gemini-4-neon-high", effort: null }]`). Legacy v1.x strategies (`antigravity_gemini_only`, `antigravity_first`, `headless_always`) remain readable on `version: 1` and translate deterministically to chains that include `agy/gemini-4-neon-high`. Among Gemini models only Neon and Carbon are accepted; Hydrogen, Helium, Orchestrator and the bare aliases `pro` and `flash` are refused. A damaged stored chain (or a `reviewRouting` that is not an object) leaves the review unconfigured ([ADR-027](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-027-phase4-gate-fails-closed.md)). See [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] and [ADR-021](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-021-configurable-review-fallback-chains.md).
- `planReview`: `strategy` is `disabled`, `native_subagent`, `chain` (with `fallbackChain`), or legacy `headless_always`; `disabled` and `native_subagent` take strict precedence over any stored `fallbackChain`. `effort` is `low`, `medium`, `high`, `xhigh` or `max` (default `medium`). See [[Five-Phase Swarm Workflow|Five-Phase-Swarm-Workflow]].
- `executionModes.paidPlan`: `true`, `false` or `null`; tells `/plan` whether `/boost` and `/teamwork` are available on your plan (see Q4 above).
- `workers`: `enabled` (default `false`), `provider` (`deepseek` by default, or `openrouter`, `opencode`, `commandcode`, `anthropic`), `defaultModel` (a model id of that provider; default `deepseek-flash`), `defaultEffort` (optional, one of the model's levels; absent means the model's default), `maxWorkers` (1 to 8, default 4) and `sandbox` (default `true`). A save that changes `provider` needs `defaultModel` too; a save that changes the model without an effort drops the old effort. The settings are read at each spawn, so a change needs no restart.
- `updateAlerts.enabled`: boolean (default `false`); single source of truth for opt-in `SessionStart` update alerts (ephemeral cache, snooze, and skipped versions live separately in `~/.ignis-broker/update-state.json`).
- `compaction.transcriptThresholdKb`: transcript size in KB (default `550`) that `hooks/compaction-watch.mjs` compares against. See [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]].
- Unknown top-level keys are rejected, as are unknown nested keys inside `reviewRouting`, `planReview`, `executionModes`, `updateAlerts` and `workers`; each field is type-checked. Invalid JSON reports only a line and column, not the text. When the stored file is the broken one, the error also names the way out (correct the file or `onboarding --reset`).

---

## 6. Managing Onboarding via CLI

```bash
# Inspect the saved onboarding state
<broker> onboarding --get

# Probe the environment without changing state
<broker> onboarding --probe --cwd <repo>

# Save from a file (preferred), or pipe the JSON on standard input
<broker> onboarding --save-file <path-to-json>
<broker> onboarding --stdin

# Save inline (merges a partial update, and marks onboarding completed unless you pass "completed": false)
<broker> onboarding --save '{"compaction":{"transcriptThresholdKb":450}}'

# Mark onboarding skipped (counts as done; stops first-run prompts)
<broker> onboarding --skip

# Reset so the wizard runs again on the next session
<broker> onboarding --reset
```

Use only one of `--save`, `--save-file` and `--stdin` per call. Prefer `--save-file` or `--stdin` over `--save` on Windows PowerShell 5.1, which strips the inner double quotes of a native-command argument and breaks the JSON. A missing `--save-file` path exits 1.
