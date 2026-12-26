# Resilient MCP Broker (`ignis-swarm_broker`)

The bundled **`ignis-broker`** (`scripts/ignis-broker.mjs`, v2.0.0) is a zero-dependency Node.js ESM MCP broker daemon that keeps context overhead minimal and prevents mid-session MCP server crashes or disconnects from breaking long `/swarm` workflows.

---

## 1. Architecture

```mermaid
flowchart LR
    AGY["Antigravity Agent\n(4 Compact Meta-Tools)"] -->|"stdio JSON-RPC"| BR["mcp-bridge\n(scripts/ignis-broker.mjs mcp-bridge)"]
    CLI["Shell / Subagent CLI\n(scripts/ignis-broker.mjs)"] -->|"HTTP + Bearer Token"| DM
    BR -->|"127.0.0.1 ephemeral port\nBearer Token (timingSafeEqual)"| DM["Detached ignis-broker Daemon\n(Lazy Auto-Start · Version-Safe)"]
    DM -->|"Pooled stdio\n(per-workspace or shared)"| S1["Local stdio MCPs\n(e.g., memtrace, firecrawl)"]
    DM -->|"Streamable HTTP / SSE"| S2["Remote HTTP MCPs\n(e.g., Linear, ItsAPlan)"]
```

Key design properties (see [ADR-001](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-001-node-esm-broker-daemon-architecture.md), [ADR-002](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-002-local-first-config-with-global-fallback.md), [ADR-003](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-003-per-workspace-pooling-and-cross-platform-cleanup.md), [ADR-007](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-007-local-config-trust.md), [ADR-009](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-009-node-22-minimum.md)):
- **Zero external dependencies:** pure Node.js ESM, **Node 22 or newer**.
- **Localhost only:** the daemon binds to `127.0.0.1` on an ephemeral port, checks a per-run random Bearer token with `crypto.timingSafeEqual`, and caps request bodies at 16 MiB.
- **Lazy auto-start and version-safe reuse:** any bridge or CLI call starts the detached daemon (even `status`). Older in-memory bridges reuse newer same-major daemons instead of killing them on plugin upgrades. A daemon of a newer major version that answers is left running, and the older client gets an error that names both versions. A lock file keeps concurrent starts and stops apart ([ADR-034](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-034-daemon-lock-and-newer-daemon.md)).
- **Concurrent cold-start deduplication:** parallel calls to an idle backend share one in-flight connection, and live config edits invalidate pools through `configDigest`.
- **Windows `.cmd`/`.bat` support:** npm/Node `.cmd` shims are unwrapped to `process.execPath` with `shell: false`; other `.cmd`/`.bat` calls reject CR, LF, NUL and double quotes.
- **Process-tree cleanup:** orphaned backend trees are reaped on eviction or daemon shutdown.
- **Also hosts the plugin workers:** the same daemon runs the worker pool, its local gateway and the settings of the panel (section 6).
- **Safe stop and replace:** the daemon is started with `--data-dir <dir>`. `stop` and a version replacement first ask the daemon to shut down, and hard-kill it only if its command line shows the same data dir, so a reused pid of another daemon is never killed. A daemon started by an older version has no `--data-dir`: if it ignores the shutdown request, stop it by hand once.

---

## 2. Dual Interface: 4 MCP Meta-Tools + CLI

### Path A: MCP Gateway (`ignis-swarm_broker`)

Instead of injecting dozens of external MCP tool schemas into every turn, `ignis-swarm_broker` exposes **4 compact meta-tools**:

| Meta-Tool | Parameters | Purpose |
| :--- | :--- | :--- |
| **`broker_list`** | `{ server?, filter?, cwd? }` | Omit `server` to list managed servers; pass `server` to list compact tool summaries (optional substring `filter`). |
| **`broker_describe`** | `{ server, tool, cwd? }` | Fetch the full JSON input schema for one tool on demand. |
| **`broker_call`** | `{ server, tool, arguments?, cwd?, full? }` | Execute a tool through the resilient supervisor (auto-reconnect, local-to-global failover, spill-to-file truncation). |
| **`broker_status`** | `{ cwd? }` | Daemon version, PID, port, uptime, active workspace pools, local config errors and recent fallbacks. |

> **Always pass `cwd`** when calling workspace-scoped (`perWorkspace: true`) servers through MCP, so the broker resolves `<repo>/.agents/ignis-broker.json` and anchors the right git root.

### Path B: Cross-Platform CLI (`scripts/ignis-broker.mjs`)

Useful for shell-only subagents, troubleshooting and administration. **15 commands**: `trust`, `list`, `describe`, `call`, `status`, `restart`, `stop`, `daemon`, `mcp-bridge`, `import-mcp`, `discover-mcp`, `register-mcp`, `add-http-mcp`, `unregister-mcp`, `onboarding`. `ignis-broker --version` prints `ignis-broker 2.0.0`. `daemon` and `mcp-bridge` are internal entrypoints that the plugin starts for you.

In the examples below `<broker>` stands for `node <plugin-root>/scripts/ignis-broker.mjs`.

```bash
# Runtime
<broker> status                     # starts the daemon if needed; add --json for JSON
<broker> list                       # managed servers, no backend is started
<broker> list <server>              # tool summaries (starts that backend)
<broker> describe <server> <tool>   # full input schema
<broker> call <server> <tool> --args '{"text":"hi"}'
echo '{"text":"hi"}' | <broker> call <server> <tool> --stdin
<broker> restart [<server>]         # restarts MCP servers the broker holds; prints: evicted N pooled backend(s).
<broker> stop                       # ends the broker process; prints: ignis-broker daemon stopped.

# Discovery and registration (your ~/.gemini/config/mcp_config.json is never modified)
<broker> discover-mcp --from <mcp_config.json>
<broker> import-mcp --from <mcp_config.json> --dry-run
<broker> import-mcp --from <mcp_config.json>
<broker> register-mcp --all --from <mcp_config.json> --per-workspace serena,memtrace --cli-fallback memtrace=memtrace
<broker> register-mcp --servers memtrace --per-workspace memtrace --cli-fallback memtrace=memtrace --from <mcp_config.json>
<broker> add-http-mcp <name> <https-url> --auth-env <ENV_VAR>
<broker> unregister-mcp <name>
```

Notes on the commands (a failing command exits `1` with an `error:` line, for example `register-mcp` with no flags, an unknown command, or `list <server>` when the backend cannot start):
- **`restart` and `stop` differ.** `restart` stops the pooled MCP servers the broker holds, busy ones at once; the daemon stays up and the next use starts them again. It does not touch plugin workers. `stop` ends the broker process and fails, naming its pid, if it survives; the next use starts it again. A stop also ends the plugin workers and their gateway: the broker forgets them, and their worktrees stay on disk. The daemon also exits after `idleTimeoutSecs` without traffic, but not while a worker is starting, working or waiting for a message.
- **`import-mcp` merges.** It reads the `mcpServers` object of an Antigravity MCP config and writes each server into `servers.json`. Servers already in `servers.json` that the source does not mention are kept; a server with the same name is replaced by the imported entry (imported servers start with `perWorkspace: false`, so run `register-mcp --per-workspace` afterwards, or register instead of importing). The broker's own entry is skipped. `--dry-run` prints the result with every `env` and header value as `***REDACTED***`.
- **`register-mcp`** takes `--all` or `--servers a,b`, plus `--per-workspace a,b` (pool one backend per workspace) and `--cli-fallback name=command` (stored as `cliFallback` on that server's entry). Only the value `memtrace` has an effect: when every backend for that server fails with a startup, transport, config or timeout error, the broker runs the local `memtrace` CLI (override with `IGNIS_MEMTRACE_CMD`) for the `find`, `callers`, `callees` and `impact` tools (aliases such as `find_symbol` and `get_impact` map to them) and returns that output, recorded as a `cli_fallback` event. Other tools get the original error. Same-named servers are replaced, so re-registering resets `--per-workspace` and `--cli-fallback`: pass them again.
- **`add-http-mcp ... --auth-env VAR`** only writes a `${VAR}` header reference and stores no value. Put the token in `~/.ignis-broker/.env` or the environment. `--header-name` changes the header (default `Authorization`).
- **`call` arguments** come from `--args '<json>'`, `--args-file <file>` or `--stdin`; `--max-bytes <n>` and `--full` control truncation. Without one of them the tool receives no arguments.

### Onboarding state from the CLI

```bash
<broker> onboarding --get
<broker> onboarding --probe --from <mcp_config.json> --cwd <repo>
<broker> onboarding --save-file <answers.json>
<broker> onboarding --skip
<broker> onboarding --reset
```

`--save-file <path>` (or `--stdin`) is the preferred way to save: it avoids shell quoting. `--save '<json>'` still works but breaks on quoting in some shells. `--save-file` on a missing file exits `1` with `error: cannot read ...`. Saving sets `completed: true` and fills `completedAt`; `--skip` records `skipped: true` with `completed: false` and counts as done. See [[Getting Started and Onboarding|Getting-Started-and-Onboarding]].

---

## 3. Repository-Local Configs and Trust

A `.agents/ignis-broker.json` can start processes, so a cloned repository's config is **untrusted by default**. Full design: [ADR-007](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-007-local-config-trust.md); limits: the "Repository-local broker configs" section of [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).

```bash
<broker> trust --cwd <repo>            # review the printed servers, then trust the exact bytes
<broker> trust --list                  # each entry is trusted, changed or missing
<broker> trust --cwd <repo> --json
<broker> trust --cwd <repo> --revoke
```

- The config is found only inside a git repository (walking up from `cwd` to `.git`) and is **ignored entirely** (servers and `defaults`) until trusted.
- Trust is the SHA-256 of the file's exact bytes, kept per real path in `<dataDir>/trusted-local-configs.json`. **Any edit voids it**: run `trust` again.
- `${VAR}` is **never expanded** in a local config, so a repository cannot make the broker read your `.env`. Secrets belong in the global `servers.json`.
- A symlinked config, or one that resolves outside its own `.agents` folder, is refused.
- **Limits:** the hash covers the file only, not the scripts a trusted command runs; a hard link cannot be detected. Trust means "I accept what this file starts", so read the commands first.
- An agent that runs `trust` always triggers a confirmation prompt (`force_ask`), but that is a best-effort pattern match, not a sandbox ([[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]]).

A minimal local config (the same shape as `servers.json`):

```json
{
  "version": 1,
  "servers": {
    "localdocs": { "transport": "stdio", "command": "node", "args": ["server.mjs"] }
  }
}
```

Use the key `servers`, not `mcpServers`: a file with the wrong key parses as zero servers, and `trust` still records its hash without listing anything. Check that `trust` prints the servers you expect.

---

## 4. Configuration Precedence & Automatic Global Fallback

1. **Local override (checked first, only when trusted):** `<repo-root>/.agents/ignis-broker.json`.
2. **Global defaults (fallback):** `~/.ignis-broker/servers.json` (mode `0700` folder, `0600` files on POSIX; on Windows the folder relies on your user profile's permissions).
3. **Failover:** a trusted local override with invalid JSON, or a local backend that fails to connect or run, falls back to the global server definition and surfaces `_meta.fallbackFrom = "local"` and `_meta.localError` (also shown by `status` and `SessionStart`). `"enabled": false` locally disables that server for the repo without falling back. An untrusted or changed local config shows up in `status` as `local_config_error: untrusted local config ...` with the `trust` command to run.

### Example `~/.ignis-broker/servers.json`

```json
{
  "version": 1,
  "defaults": {
    "requestTimeoutMs": 120000,
    "startupTimeoutMs": 30000,
    "idleTimeoutSecs": 900,
    "maxWorkspaceInstances": 4,
    "maxOutputBytes": 16384,
    "maxOutputLines": 200,
    "spillTtlHours": 24,
    "retryOnTransportError": true
  },
  "servers": {
    "itsaplan": {
      "transport": "http",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${ITSAPLAN_TOKEN}"
      },
      "perWorkspace": false,
      "enabled": true
    },
    "memtrace": {
      "transport": "stdio",
      "command": "memtrace",
      "args": ["mcp"],
      "perWorkspace": true,
      "enabled": true
    }
  }
}
```

### Default Tuning Keys

| Key | Default | Description |
| :--- | :--- | :--- |
| `requestTimeoutMs` | `120000` (2m) | Per-tool-call timeout in milliseconds |
| `startupTimeoutMs` | `30000` (30s) | Backend handshake startup timeout |
| `idleTimeoutSecs` | `900` (15m) | Idle backend eviction timeout |
| `maxWorkspaceInstances` | `4` | Max pooled instances per `perWorkspace: true` server (LRU evicted) |
| `maxOutputBytes` | `16384` (16 KB) | Threshold before spilling large tool output to a file |
| `maxOutputLines` | `200` | Line threshold before spilling large tool output to a file |
| `spillTtlHours` | `24` | Retention window for spill files under `~/.ignis-broker/spill/` |
| `retryOnTransportError` | `true` | Reconnect and retry once on transport crash/EOF |

A `tools/call` over HTTP whose answer breaks off, or is not a JSON-RPC answer, ends with a `protocol` error. It is not repeated and not sent to the global server or the command-line fallback, because the server may have run the tool. A `tools/call` that times out is not repeated either ([ADR-033](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-033-lost-http-answer-not-repeated.md)).

---

## 5. Secrets, Error Masking & Spill-to-File Truncation

- **Secrets move to `.env`.** `import-mcp` and `register-mcp` put literal `env` and header values into `~/.ignis-broker/.env` as `IGNIS_<SERVER>_<KEY>` and leave a `${VAR}` reference in `servers.json` (for example a Context7 key becomes `IGNIS_CONTEXT7_CONTEXT7_API_KEY`). A value with CR or LF is rejected. A server you write into `servers.json` by hand keeps whatever you typed.
- **Expansion is global-only.** `${VAR}` is expanded from `.env` first, then the process environment, in the global `servers.json` only.
- **Error masking.** Errors the broker returns (stdio, HTTP, MCP and fallback errors, and what `status` shows) mask expanded `${VAR}` values, header values, URL credentials and query values, and stdio `env` values of 4 or more characters as `***`. Shorter values are not masked, and a secret an upstream server echoes in an unknown shape is not either. Printed configs are redacted differently: `import-mcp --dry-run`, `trust` and `onboarding --probe` show every `env` and header value as `***REDACTED***`, whatever its length, and the URL without credentials, query or fragment. Details: SECURITY.md, "Secrets".
- **Spill-to-file truncation.** When a tool output exceeds `maxOutputBytes` or `maxOutputLines` (unless `full: true`), the broker writes the full response to `~/.ignis-broker/spill/` and returns a compact preview plus `_meta: { truncated: true, spillPath: "..." }`, so agents can read targeted line ranges without flooding their context.

---

## 6. Unified Swarm & Reviewer Mission Control (`ui://ignis-swarm/workers.html`)

In addition to the 4 broker meta-tools, `ignis-swarm_broker` serves a zero-dependency MCP App side panel at **`ui://ignis-swarm/workers.html`** (the **Ignis Workers** panel), with three tabs:

- **Workers:** the list of native workers, plugin workers and reviewers, with their live events, swarm board and diff, and the controls of a worker.
- **Swarm:** the same team in the style of Antigravity's swarm page. **Board** has the posts of everyone in order of time, with a search and filters. **Members** shows who works on what; open one to read its posts, send a note, cancel or stop. A native worker is read-only: a note to it goes to your chat, and the coordinator passes it on. **Graph** shows who wrote to whom and can play the posts back. The posts of plugin workers are kept only while the broker runs, the last 40 of each ([ADR-063](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-063-swarm-tab-and-feed.md)).
- **Settings:** provider keys, workers, review steps, MCP servers and the small settings, plus the guided setup. See [[Getting Started and Onboarding|Getting-Started-and-Onboarding]] and [ADR-061](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-061-panel-settings-and-sealed-keys.md).

The panel is backed by 7 worker tools (`worker_board`, `worker_spawn`, `worker_send`, `worker_cancel`, `worker_status`, `worker_apply_diff`, `worker_stop`) plus 3 app-only tools (`worker_ui_snapshot`, `worker_ui_action`, `worker_ui_settings`). `worker_cancel` ends a running turn and fails when none is running; `worker_stop` ends the worker, and with `removeWorktree: true` removes its worktree. Full design: [ADR-020](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-020-deepseek-acp-workers-and-mcp-app-panel.md) and [ADR-025](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-025-unified-swarm-and-reviewer-board.md).

### Three Unified Sources (`BoardAggregator`, `version: 1`)

| Source | Prefix / ID | Controls | Cost Accounting |
| :--- | :--- | :--- | :--- |
| **Native `/swarm` workers** (`scripts/workers/native-swarm.mjs`) | `native:<swarmId>:<member>` | **Read-only** (roster, plan threads, board messages, tail `transcript.jsonl` tokens, cached `share`/`branch` worktree diffs) | `estimatedCostUsd: null` (never billed as USD) |
| **Plugin workers** (`scripts/workers/pool.mjs`) | `<workerId>` | **Full control** (`spawn`, `send`, `cancel`, `stop`, `apply_diff`, live ACP events, worktree diffs) | `Est. USD` when the model's price is known |
| **Level 2 Reviewers** (`scripts/workers/review-runs.mjs`) | `reviewer:<runId>` | **Live streaming + Cooperative `cancel`** across `claude`, `codex`, `agy` and worker provider steps | `Est. USD` for provider steps only |

- **Works without plugin workers:** calling `worker_board` (done automatically at `/swarm` Phase 1) opens the panel even when workers are off or no provider key is set, showing native `/swarm` workers and Level 2 reviewers.
- **Security boundaries:** strict `brainDir` `fs.realpathSync` containment for host swarm metadata/transcripts; `share`/`branch`-only git worktree validation with `fs.realpathSync.native` canonicalization; secret redaction across snapshots, diffs, and review streams; zero `innerHTML` and zero external URLs in the panel and its scripts; fixed `ui/message` coordinator notifications (a note from the Swarm tab also carries the text you typed).
- **Failed actions are shown** ([ADR-037](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-037-failed-panel-actions-and-finished-verdicts.md)): a banner names the action and the worker. An action that gets no answer in time may still have run. Typed text is cleared only after a send that worked. A cancel that arrives after a review finished ends with a conflict and keeps the verdict; a narrow race remains.

### Plugin Workers (Opt-In)

- **Off until turned on:** turn workers on in the Settings tab or with `/ignis-onboarding` (Q7), and save a key for the provider. Without that a spawn is refused ([ADR-035](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-035-worker-settings-and-cost.md)).
- **Saved settings are read at each spawn:** the saved provider, model and `sandbox` apply when the spawn names none (the saved model only when the spawn names no other provider), and the saved effort goes with the saved model. The saved `maxWorkers` always applies, and a worker that waits for a message counts until `worker_stop`. A changed key in `~/.ignis-broker/.env` is used from the next spawn. A key in the environment of the daemon wins over that file, and changing it needs a daemon restart (`stop`).
- **Choosing the model:** without `provider`, `deepseek-flash` and `deepseek-v4-pro` run on DeepSeek, and every other model on the provider saved in onboarding. No provider is searched for a model. `effort` must be one of the model's levels.
- **Prices** are estimates from published token rates, not a bill. A worker's cost is the sum of its requests, including cache writes. A model without a known price shows `no estimate`, and an incomplete total reads `at least $...`. Only DeepSeek has a double rate in peak hours (01-04 and 06-10 UTC, Monday to Friday).
- **Permissions** ([ADR-036](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-036-worker-reads-and-one-time-permissions.md), [ADR-059](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-059-no-command-leaves-the-sandbox.md)): outside `permissionMode: "full"`, a read, search or write that names a path outside the worker's workspace is refused, as are network requests; a command is allowed only with the sandbox on, and one that asks to leave the sandbox is refused. An approval covers one request. A refusal can end the turn; when there is no other answer, the result says what was refused, and the next `worker_send` continues.
- **Windows:** the shell commands of a sandboxed worker cannot write in the worktree; its file edit tools can. The worker is told so in its first message.
- **What the checks do not cover:** they see only the permission requests that `agy` sends. It sends none for your temp folder, and in tests with `agy` 1.6.2 on Windows none for reads inside the workspace. Search patterns are not inspected, and what an approved command does is not confined. `permissionMode: "full"` approves everything, and is rejected with `isolation: "shared"`. Keep `sandbox: true` and `isolation: "worktree"`.
- **Redaction limits:** worker events, answers and posts mask the provider keys used since the broker started and the gateway tokens, not other values of `.env`. A secret split by the end of a turn can still show its last part.

### Providers and Gateway

Workers run unmodified `agy acp` against a gateway on `127.0.0.1`, with their own random token; your provider key stays in the broker. A review step on a provider has its own gateway in the runner. Claude models (on Command Code and Anthropic) use Anthropic's message format, which the gateway translates. See [ADR-058](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-058-worker-providers-behind-one-contract.md) and [ADR-060](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-060-claude-format-and-reviewers-on-the-users-keys.md).

| Provider | What you need | Tested with a real account |
| :--- | :--- | :--- |
| DeepSeek (`deepseek`) | A key and balance. Models: `deepseek-flash` (default) and `deepseek-v4-pro` | Yes |
| Command Code (`commandcode`) | A key and a plan with API access; a model above your plan is refused | Yes |
| OpenRouter (`openrouter`) | A key and credit. Only models that can use tools are listed | No |
| OpenCode (`opencode`) | A key and balance. Only models that can use tools are listed; its free models are not offered | No |
| Anthropic (`anthropic`) | A key and credit. Models show `no estimate` | No |

### CLI `scripts/ignis-workers.mjs`

Run it from any terminal as `node "<plugin-root>/scripts/ignis-workers.mjs" <command>`; `--help` prints the usage.

```text
gateway [--port 0] [--dry-run] [--json]      # DeepSeek only
status  [--id <id>] [--diff] [--json]
spawn   --id <id> --task <text> [--provider <provider>] [--model <model>] [--effort <level>] [--cwd <dir>] [--isolation worktree|shared] [--permission-mode accept-edits|sandbox|full] [--no-sandbox] [--wait] [--json]
send    --id <id> --message <text> [--wait] [--json]
cancel  --id <id> [--json]
diff    --id <id> [--mode diff|check|apply] [--json]
stop    --id <id> [--remove-worktree] [--json]
key     set <provider>
key     status [<provider>] [--check] [--json]
key     remove <provider>
models  [--provider <provider>] [--json]
```

`key set` asks for the key and works only in a terminal of your own. The check of a key for OpenCode and Command Code sends one very small chat request, which the provider may bill.

- Full list of limits: [SECURITY.md](https://github.com/magalz/ignis-swarm/blob/main/SECURITY.md).
