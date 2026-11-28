# TDD/BDD and Audit Documentation

`ignis-swarm` separates **what** the code does (expressed in clean, self-documenting code and behavioral tests) from **why** a decision was made (recorded in auditable ADR/BDR files).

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

> **Deterministic enforcement:** `hooks/stop-gate.mjs` scans `docs/adr/` and `docs/bdr/` at turn end and blocks completion if any `ADR-NNN` or `BDR-NNN` file is not indexed in its corresponding `INDEX.md`.

---

## 4. Opt-In Issue Tracker Profiles

Issue-tracker syncing is **strictly opt-in**. `onboarding.json` holds a `trackers` list of `{ kind, mcpServer }` entries (`kind`: `none`, `linear`, `itsaplan`, `github` or `other`; `tracker` is a legacy single-entry field). When the list is empty (the default), no tracker call is made and everything stays in the repository. When it has entries, Phase 0 (`/plan`) and Phase 3 (`@doc-auditor`) apply each action to **every** entry, using that entry's column:

| Action | none *(default)* | `linear` | `itsaplan` | `github` |
| :--- | :--- | :--- | :--- | :--- |
| **Fetch epic / issues** | Local plan and `INDEX.md` only | `list_issues` / `get_issue` / `get_project` | `list_projects` / `get_project` / `list_issues` / `search_issues` / `get_issue` / `get_issue_by_number` | `list_issues` / `get_issue` (or `gh issue view`) |
| **Create / update tasks** | Local plan and `/swarm` board | `create_issue` / `update_issue` | `create_issue` / `update_issue` / `move_issue` | `create_issue` / `update_issue` |
| **Create ADR / BDR** | Repo file + `INDEX.md` | Repo file + `INDEX.md` (+ optional `create_document`) | Repo file + `INDEX.md` (+ optional `create_document`) | Repo file + `INDEX.md` (repo is source of truth) |
| **Link doc to issue** | Cross-reference in `INDEX.md` | `update_issue` / `create_attachment` | `link_document_issue` / `link_issues` | Reference repo path or commit URL in the issue |
| **Decision audit comment** | Board report + `INDEX.md` | `create_comment` | `add_comment` | `add_issue_comment` |

For `other`, use the tools of that entry's `mcpServer` that match each action, and skip an action that has none. The authoritative table is [`skills/ignis-audit-docs/references/tracker-profiles.md`](https://github.com/magalz/ignis-swarm/blob/main/skills/ignis-audit-docs/references/tracker-profiles.md).

Prefer routing tracker calls through `ignis-broker` when the server is registered ([[Resilient MCP Broker|Resilient-MCP-Broker]]).

**Non-blocking rule:** Phase 3 (`@doc-auditor`) never blocks on a tracker outage. Commit the local repo ADR/BDR and `INDEX.md` first, and report any skipped tracker sync on the board.
