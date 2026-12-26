# TDD/BDD and Audit Documentation

`ignis-swarm` v2.0.0 separates **what** the code does (expressed in clean, self-documenting code and behavioral tests) from **why** a decision was made (recorded in auditable ADR/BDR files).

---

## 1. Outer-Loop BDD + Inner-Loop TDD (`ignis-tdd-bdd`)

### Outer Loop — BDD (Behavior First)
Before writing production code, translate every `Given / When / Then` criterion from the task brief into executable behavioral tests:
- Assert **observable outcomes** — return values, state transitions, persisted records, HTTP/CLI responses, or emitted events.
- Never assert internal helper call counts or private implementation details.
- Cover happy paths, boundary values, invalid inputs, and failure/error paths specified in the brief.

### Inner Loop — TDD (`Red → Green → Refactor`)
1. **Red:** Write the failing behavioral test first and execute it. Record the failing output as proof that the test actually catches missing behavior.
2. **Green:** Write the **smallest YAGNI implementation** that turns the test green. Validate inputs at boundaries (`boundary-discipline`) and keep core logic pure.
3. **Refactor:** Remove duplication and collapse unnecessary wrappers while keeping all tests green.

### Anti-Goodhart & Anti-Over-Mocking Rules
- **No coverage gaming:** Never write tautological tests (testing trivial getters/setters, constant assertions, or `expect(x).toBeDefined()` alone) to inflate line coverage.
- **Mock boundaries only:** Mock external I/O, network calls, system clocks, or third-party APIs. Do **not** mock sibling domain units or internal collaborators you just wrote.
- **Factual coverage reporting:** Run the project's coverage command when available and report the exact observed percentage on the board — the human operator owns quality thresholds.

### Incremental Mutation Testing (On-Demand / Critical Slices)
During hardening passes or Phase 4 Critical Mode (auth, concurrency, persistence, billing), run diff-scoped mutation testing to prove tests kill real logic faults:

| Language / Ecosystem | Diff-Scoped Command |
| :--- | :--- |
| **Rust** | `cargo mutants --in-diff <(git diff main...HEAD)` (or `--file <path>`) |
| **Go** | `gremlins unleash --diff main` |
| **TypeScript / JavaScript** | `npx stryker run --incremental` (or `--mutate <changed-files>`) |
| **Python** | `mutmut run --paths-to-mutate <changed-files>` |

Any surviving mutant in core domain logic is treated as a proven test gap.

---

## 2. Zero Narrative Inline Comments Policy

- **Prohibited:** Narrative inline comments explaining *what* a block does or *why* a workaround exists (`// check if user is admin`, `// retry because API flakes`).
- **Allowed:** Idiomatic public API docstrings (`///` in Rust, Go doc comments, JSDoc) when documenting exported interfaces.
- **Where "why" lives:** Any non-obvious technical constraint or business rule is recorded in an **ADR** or **BDR** (1 file per decision) and referenced in `INDEX.md`.

---

## 3. Auditable Decision Trails (`ignis-audit-docs`)

**Rule:** Never dump multiple decisions into one monolithic markdown file. Always create **1 file per decision** and maintain a lean **`INDEX.md`** table for fast progressive lookup.

### Directory Layout

```text
docs/
├── adr/
│   ├── INDEX.md
│   ├── ADR-001-node-esm-broker-daemon-architecture.md
│   └── ADR-002-local-first-config-with-global-fallback.md
├── bdr/
│   ├── INDEX.md
│   └── BDR-001-trial-grace-period-policy.md
└── playbooks/
    └── broker-incident-recovery.md
```

- **ADRs (`docs/adr/ADR-NNN-kebab-slug.md`):** Technical architecture, library, data-model, protocol, or concurrency choices.
- **BDRs (`docs/bdr/BDR-NNN-kebab-slug.md`):** Business rules, domain invariants, pricing/compliance policies — **must cite the exact BDD test file proving the rule**.
- **Playbooks (`docs/playbooks/<kebab-slug>.md`):** Operational, deployment, or recovery procedures.
- **Lifecycle status values in `INDEX.md`:** `Accepted`, `Superseded-by:<NEW-ID>`, `Refuted`, `Deprecated`, or `Stale`.

> **Deterministic enforcement:** `hooks/stop-gate.mjs` scans `docs/adr/` and `docs/bdr/` at turn end and blocks completion, at most twice per user turn, if any `ADR-NNN` or `BDR-NNN` file is not indexed in its corresponding `INDEX.md`.

---

## 4. Opt-In Per-Project Tracker Profiles and Backlog

Issue-tracker syncing is **strictly opt-in** and configured **per project** via `/ignis-project-setup` (stored in machine-local `.ignis-swarm/project.json`, never in a committed file; see [ADR-018](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-018-per-project-trackers-and-backlog.md)). Skills read the project's trackers from:

```bash
node "<plugin-root>/scripts/ignis-project.mjs" status --json --cwd "<repo root>"
```

- `trackers` is a list of `{ kind, mcpServer, ref }` entries (`kind`: `github`, `gitlab`, `linear`, `itsaplan` or `other`; `ref` is GitHub `owner/repo`, GitLab `group/project`, the Linear team key, or ItsAPlan `team.KEY`; `mcpServer` is `null` for CLI-backed `gh` or `glab`).
- `trackerSource` is `project`, `global`, `none` or `refused`:
  - A project with `setup: "pending"` or `"skipped"` keeps using any legacy global trackers from `onboarding.json` (`trackerSource: "global"`, with `ref: null`; omit `-R` and name the current repo in the confirmation).
  - A project with `setup: "done"` uses only its own `trackers` list (even when empty).
  - If git tracks any file under `.ignis-swarm/` (in any letter case), or git fails inside a git repository, `trackerSource` is `"refused"`: no tracker is used and the agent tells the user.
- When `trackers` is empty (the default), no tracker call is made and plans, ADRs, BDRs and playbooks stay strictly in the repository. When it has entries, Phase 0 (`/plan`) and Phase 3 (`@doc-auditor`) apply each action to **every** entry, using that entry's column. `@doc-auditor` cannot run commands: the Coordinator puts `trackers` and `trackerSource` in its brief (without them it uses no tracker and says so), and posts the entries with `mcpServer: null` from the text it reports:

| Action | none *(empty `trackers`)* | `linear` (`https://mcp.linear.app/mcp`) | `itsaplan` (Streamable HTTP MCP) | `github` (MCP or `gh` CLI) | `gitlab` (`glab` CLI or GitLab MCP) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fetch epic / issues** | Local plan and `INDEX.md` only | `list_issues` / `get_issue` / `get_project` for `ref` | `list_projects` / `get_project` / `list_issues` / `search_issues` / `get_issue` / `get_issue_by_number` for `ref` | `list_issues` / `search_issues` / `issue_read`, or `gh issue list -R <ref>` / `gh issue view <n> -R <ref>` | `list_issues` / `get_issue`, or `glab issue list -R <ref>` / `glab issue view <n> -R <ref>` |
| **Create / update tasks** | Local plan and `/swarm` board | `save_issue` for `ref` (without `id` it creates, with `id` it updates) | `create_issue` / `update_issue` / `move_issue` for `ref` | `issue_write` (`method` `create` or `update`), or `gh issue create -R <ref> --title <t> --body-file <f>` | `create_issue` / `update_issue`, or `glab issue create -R <ref> -t <t> --description-file <f>` |
| **Create ADR / BDR** | Repo file + `INDEX.md` | Repo file + `INDEX.md` (+ optional `create_document`) | Repo file + `INDEX.md` (+ optional `create_document`) | Repo file + `INDEX.md` (repo is source of truth) | Repo file + `INDEX.md` (repo is source of truth) |
| **Link doc to issue** | Cross-reference in `INDEX.md` | `save_issue` / `create_attachment` for `ref` | `link_document_issue` / `link_issues` for `ref` | Reference repo path / commit URL (`gh issue comment <n> -R <ref> --body-file <f>`) | Reference repo path / commit URL (`glab issue note <n> -R <ref> -m <text>`) |
| **Decision audit comment** | Board report + `INDEX.md` | `save_comment` for `ref` | `add_comment` for `ref` | `add_issue_comment`, or `gh issue comment <n> -R <ref> --body-file <f>` | `add_issue_comment`, or `glab issue note <n> -R <ref> -m <text>` |
| **Add a backlog item** | `ignis-project.mjs backlog add ... --source <s>` | Create issue after batch confirmation for `ref` | Create issue after batch confirmation for `ref` | Create issue after batch confirmation (`gh issue create -R <ref> --title <t> --body-file <f>`) | Create issue after batch confirmation (`glab issue create -R <ref> -t <t> --description-file <f>`) |

### Backlog Rules
- **Destination:** for **Add a backlog item**, use the `none` column when `backlog.destination` is `local` (`.ignis-swarm/backlog.json`), and only the column of `backlog.tracker` (`trackers[0]`) when it is `tracker`.
- **Single-batch confirmation:** never create issues in an external tracker without user confirmation — propose them as **one batch that names the tracker kind and `ref`**, and create them only after confirmation.
- **Local fallback:** when creating a backlog issue in an external tracker fails, add the item to `.ignis-swarm/backlog.json` with `backlog add` and tell the user.
- **Coordinator-only writes:** only the Coordinator writes the backlog, from the main checkout (`--source plan` for Split/YAGNI cuts, `--source swarm` for worker follow-ups, `--source review` once for unfixed Phase 4 findings, `--source user` for user items). `/swarm` workers report follow-ups on the board and never write `.ignis-swarm/backlog.json` themselves, because a linked worktree's `.ignis-swarm/` is deleted with the worktree.

Tool names change between versions of these servers. When the connected server lists other names, use its tool for the same action.

For `other`, use the tools of that entry's `mcpServer` that match each action, and skip an action that has none. The authoritative table is [`skills/ignis-audit-docs/references/tracker-profiles.md`](https://github.com/magalz/ignis-swarm/blob/main/skills/ignis-audit-docs/references/tracker-profiles.md).

Prefer routing tracker calls through `ignis-broker` when the server is registered ([[Resilient MCP Broker|Resilient-MCP-Broker]]).

**Non-blocking rule:** Phase 3 (`@doc-auditor`) never blocks on a tracker outage. Commit the local repo ADR/BDR and `INDEX.md` first, and report any skipped tracker sync on the board.
