# Getting Started and Onboarding

This guide covers installing `ignis-swarm` v1.2.0, completing the interactive `/ignis-onboarding` wizard, the persisted `~/.ignis-broker/onboarding.json` state, and reconfiguring or resetting your setup later. The wizard itself is defined in [`skills/ignis-onboarding/SKILL.md`](https://github.com/magalz/ignis-swarm/blob/main/skills/ignis-onboarding/SKILL.md); this page summarizes it.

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

You should see `ignis-swarm (enabled, 1.2.0)` with **10 skills, 4 agents, 1 rule, 5 hooks and 1 MCP server**. The four agents are `verifier`, `acceptance-auditor`, `doc-auditor` and `blind-edge-hunter`.

---

## 3. First-Run Onboarding (`/ignis-onboarding`)

When you start your **first interactive user session** in a project workspace (a directory containing `.git`, `.ignis-swarm`, `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, or `docs`), `hooks/session-start.mjs` checks `onboarding.json`. While onboarding is not done, it injects a one-time `[ignis-swarm][First-Run Onboarding Required]` notice that tells the agent to load `ignis-onboarding` and names the exact broker CLI path to use.

Onboarding counts as done when `completed` is `true` **or** `skipped` is `true`.

> **Subagent isolation:** subagents and `/swarm` workers never receive the onboarding notice; only main interactive sessions do.

You can also invoke `/ignis-onboarding` at any time to reconfigure.

In the examples below, `<broker>` stands for `node <plugin-root>/scripts/ignis-broker.mjs`.

### Step 1: Environment Probe

```bash
<broker> onboarding --probe [--cwd <repo>]
```

This read-only probe reports (secrets redacted):
- **Discovered MCP servers** from `~/.gemini/config/mcp_config.json`, with `alreadyManaged`, `disabled` and `suggestedPerWorkspace` flags. The broker's own entry is excluded.
- **Local CLI availability** (`claude`, `codex`, `memtrace`).
- **Codex models** from `~/.codex/models_cache.json` and `~/.codex/config.toml`, when Codex is installed.
- **`localBrokerConfig`:** `null` when the repository has no `.agents/ignis-broker.json`; otherwise its path, whether it is trusted, and its redacted servers.

### Trust step (only when a repository-local broker config is untrusted)

A repository can ship `.agents/ignis-broker.json`, and that file can start commands on your machine. The broker therefore ignores it until you trust that exact file:

1. The wizard shows the file path and its redacted servers, and asks whether to trust it.
2. On yes, it runs `<broker> trust --cwd <repo>`, which records the file's SHA-256. The permission hook always asks you to confirm `trust`, even when an agent runs it.
3. On no, nothing changes: the broker keeps using the global config and reports the local one as untrusted.

Editing the file afterwards voids the trust, and `${VAR}` references are never expanded in a local config. Details, limits and the file format: [[Resilient MCP Broker|Resilient-MCP-Broker]], [ADR-007](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-007-local-config-trust.md) and [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).

### Step 2: The Interactive Questions (Q1–Q6 + Conditional Q7–Q8)

Every choice is presented neutrally, with no recommended or default option. Questions come in two batches: **Batch 1 (Q1 to Q6)**, then **Batch 2 (Q7 and/or Q8)** only when Q4 = Yes or Q6 selects a headless plan-review strategy.

| Question | Mode | What it configures |
| :--- | :--- | :--- |
| **Q1: MCP Broker** | Multi-select | Which discovered MCP servers `ignis-broker` manages (all, individual names, or none). Never edits your `mcp_config.json`. |
| **Q2: Opt-In Issue Trackers** | Multi-select | `None`, **Linear**, **ItsAPlan**, and/or **GitHub Issues / other connected MCP**, for Phase 0 discovery and Phase 3 ADR/BDR mirroring. |
| **Q3: Opt-In Memtrace** | Single-select | Enables the `SessionStart` Memtrace health check and, when a `memtrace` MCP server is configured, routes it through the broker. |
| **Q4: Cross-Family Blind Reviewer** | Single-select | Whether to use another model family (Claude Code CLI or Codex CLI) for the Phase 4 blind review. **No** saves `antigravity_gemini_only` and skips Q7. |
| **Q5: Antigravity Plan Tier** | Single-select | Configures `executionModes.paidPlan`: offer Paid-plan execution modes (`/boost`, `/teamwork`), standard modes only (`Solo`, `/swarm`), or decide per session (`null`). |
| **Q6: Opt-In Phase 0 Plan Review** | Single-select | Configures `planReview.strategy` for optional 1-pass pre-proposal review (`disabled`, `native_subagent`, `native_first`, or `headless_always`; default `effort: "medium"`). |
| **Q7: Phase 4 Routing Priority** *(only if Q4 = Yes)* | Single-select | `headless_always` (external CLI first; native only as a fallback) or `antigravity_first` (native first; external CLI when native quota runs out). |
| **Q8: External CLI Backend** *(if Q4 = Yes or Q6 uses headless)* | Single-select | `claude` (Opus; `high` for Phase 4, `medium` for Phase 0) or `codex` (a probed model slug, or the Codex config default). Optionally runs a smoke test. |

The smoke test sends a one-word prompt to the chosen CLI and spends real usage:

```bash
node <plugin-root>/scripts/run-blind-review.mjs --smoke-test --backend claude
```

It exits 0 even when it fails, so read the printed `ok` field. See [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]].

### Step 3: Automatic Registration and Persistence

Based on your answers, the wizard runs the broker CLI to:

1. **Register managed MCPs** with `register-mcp --all` or `register-mcp --servers a,b`, plus `--per-workspace <names>` for servers the probe marks `suggestedPerWorkspace`. Literal `env` and `headers` secrets move to `~/.ignis-broker/.env`. Same-named servers are replaced, so re-registering resets their `--per-workspace` and `--cli-fallback` settings.
2. **Memtrace** (Q3 = Yes): registers an existing `memtrace` server per workspace with `--cli-fallback memtrace=memtrace`, so that when the Memtrace MCP server cannot start the broker answers `find`, `callers`, `callees` and `impact` calls through the local `memtrace` CLI. The CLI cannot create a stdio server; if none was discovered, add Memtrace's MCP server to your client config and re-run onboarding.
3. **Trackers:** `add-http-mcp linear https://mcp.linear.app/mcp --auth-env LINEAR_API_KEY`, or the official Linear Marketplace card, or `add-http-mcp itsaplan <url> --auth-env ITSAPLAN_TOKEN`. The broker sends a static `Authorization: Bearer` header and runs no OAuth flow. Put the token in `~/.ignis-broker/.env` yourself; never paste it into chat.
4. **Persist the answers** to `onboarding.json` (see below).

---

## 4. `onboarding.json` Schema

Default location: `~/.ignis-broker/onboarding.json` (overridable through `IGNIS_BROKER_HOME` or `IGNIS_BROKER_DATA`).

```json
{
  "version": 1,
  "completed": true,
  "skipped": false,
  "completedAt": null,
  "brokerManagedServers": ["context7", "serena"],
  "tracker": { "kind": "itsaplan", "mcpServer": "itsaplan" },
  "trackers": [
    { "kind": "itsaplan", "mcpServer": "itsaplan" },
    { "kind": "linear", "mcpServer": "linear" }
  ],
  "memtrace": { "enabled": true },
  "reviewRouting": {
    "strategy": "headless_always",
    "headlessBackend": "codex",
    "headlessModel": null,
    "effort": "high"
  },
  "planReview": {
    "strategy": "disabled",
    "headlessBackend": null,
    "headlessModel": null,
    "effort": "medium"
  },
  "executionModes": { "paidPlan": null },
  "compaction": { "transcriptThresholdKb": 550 }
}
```

### Key Fields
- `completed` / `skipped`: a save sets `completed: true` unless the input has `skipped: true`; an explicit `completed: false` is kept. `completedAt` is filled in when `null`. `--skip` stores `skipped: true, completed: false`.
- `tracker` / `trackers`: the primary tracker and the full list. `kind` is exactly `none`, `linear`, `itsaplan`, `github` or `other` (lowercase).
- `memtrace.enabled`: when `true`, `SessionStart` runs `memtrace status` (3 s timeout) and `/plan` queries Memtrace for prior slice context.
- `reviewRouting.strategy`: `antigravity_gemini_only`, `antigravity_first` or `headless_always`. `headlessBackend` is `null`, `claude` or `codex`; `headlessModel` is a string or `null`; `effort` is a string. Behavior of each strategy: [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]].
- `planReview`: optional Phase 0 pre-proposal plan review config (`strategy`: `disabled` | `native_subagent` | `native_first` | `headless_always`; `headlessBackend`: `null` | `claude` | `codex`; `headlessModel`: string or `null`; `effort`: `low` | `medium` | `high`, default `medium`). Missing `planReview` in older v1.1.0 `onboarding.json` files defaults safely to `disabled`.
- `executionModes.paidPlan`: `true` (include `/boost` and `/teamwork` in `/plan` mode selection), `false` (`Solo` and `/swarm` only), or `null` (decide per session).
- `compaction.transcriptThresholdKb`: transcript size in KB (default `550`) that `hooks/compaction-watch.mjs` compares against. See [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]].
- Unknown top-level keys are rejected, and each field is type-checked. Invalid JSON reports only a line and column, not the text.

---

## 5. Managing Onboarding via CLI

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
