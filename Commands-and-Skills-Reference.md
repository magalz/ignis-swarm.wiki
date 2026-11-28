# Commands and Skills Reference

`ignis-swarm` v1.2.0 bundles **10 skills**, **1 always-on rule (`rules/AGENTS.md`)**, **4 custom agents** (`verifier`, `blind-edge-hunter`, `acceptance-auditor`, `doc-auditor`), **5 hooks** and **1 MCP server** (the broker).

In Google Antigravity, every skill in `skills/*/SKILL.md` is loaded via **progressive disclosure** (only its name and description sit in context until activated) and is also directly invocable from the `/` slash-command menu.

---

## 1. Native Antigravity Commands vs. Plugin Skills

The core multi-wave workflow pairs **Antigravity's native commands** with `ignis-swarm`'s skills automatically via `rules/AGENTS.md`:

| Command | Native or Plugin? | Role |
| :--- | :--- | :--- |
| **`/plan <goal>`** | Native Antigravity | Activates Antigravity planning mode and triggers `ignis-plan` (Phase 0): silent 5-archetype triage, early mode selection (`Solo`, `/swarm`, `/boost`, `/teamwork`, `Mixed`), YAGNI gate, frozen contracts, optional 1-pass `run-plan-review.mjs`, post-approval Phase 0.5 `.ignis-swarm/active/` prep, and payload-only handoffs. |
| **`/compact`** | Native Antigravity | Compacts conversation history. You type it yourself through the slash menu, with the slim `Preserve: ...` pointer payload the agent gave you in the same message; rules, skills, tools, MCPs and artifacts are never removed by `/compact`. An agent cannot run it for you. |
| **`/swarm <instruction>`** | Native Antigravity | Activates Antigravity's native Swarm runtime & message board and triggers `ignis-swarm` (Phases 1–5), loading pre-baked briefs from `.ignis-swarm/active/` and archiving on completion. |
| **`/boost <instruction>`** | Native Antigravity *(Paid plan)* | Deep single-track reasoning & verification mode; `/plan` adapts the plan and `.ignis-swarm/active/handoff.md` for `/boost` when chosen. |
| **`/teamwork <instruction>`** | Native Antigravity *(Paid plan)* | Autonomous multi-agent team mode; `/plan` adapts the plan and `.ignis-swarm/active/handoff.md` for `/teamwork` when chosen. |

### Why You Must Use Native `/swarm` (Not `/ignis-swarm` Alone)

If you type **`/ignis-swarm`** directly without invoking native **`/swarm`**, the agent loads the coordinator playbook, **but Antigravity does not activate the native Swarm runtime or unlock the `swarm` tool** (agents are strictly prohibited from starting a swarm unprompted).

**Rule of thumb:**
- To run a multi-agent wave swarm → **always type `/swarm ...`**.
- All other 9 plugin skills work normally when invoked directly with `/ignis-...`.

---

## 2. Complete Skill & Trigger Matrix

| Skill / Command | Triggered Automatically When... | Works Standalone via `/`? | Primary Output |
| :--- | :--- | :--- | :--- |
| **`/ignis-onboarding`** | First interactive session (onboarding neither `completed` nor `skipped`) or user asks to configure integrations | **Yes** | Updates `~/.ignis-broker/servers.json` & `onboarding.json`; asks to trust a repository-local broker config |
| **`/ignis-plan`** | User invokes `/plan` or asks to plan an epic/feature/slice | **Yes** *(runs Phase 0 rules without native `/plan` UI)* | Mode-adapted plan + post-approval `.ignis-swarm/active/` prep + payload-only `/compact` & mode launch handoffs |
| **`/ignis-swarm`** | User invokes native `/swarm` | **No** *(use native `/swarm` instead)* | Pre-baked brief dispatch, wave orchestration, `@verifier` gates, cache-preserving escalation, Phase 3–5 closure & archival |
| **`/ignis-broker`** | Agent calls managed MCP servers via `ignis-swarm_broker` | **Yes** | Broker MCP/CLI calls and daemon diagnostics |
| **`/ignis-tdd-bdd`** | Implementing code or tests in a slice or task | **Yes** | Behavioral BDD tests + Red→Green→Refactor implementation |
| **`/ignis-audit-docs`** | Phase 3 (`@doc-auditor`) or recording ADRs/BDRs/playbooks | **Yes** | `docs/adr/ADR-NNN-*.md`, `docs/bdr/BDR-NNN-*.md`, `INDEX.md`, optional tracker sync |
| **`/ignis-review`** | Level 1 `@verifier` or Phase 4 3-lens slice audit (blind review routed per `reviewRouting`) | **Yes** | Proven findings (`file:line` + repro), test integrity check, `PASS \| ISSUES` verdict |
| **`/ignis-bug-fix`** | Standalone bug or regression outside a full slice | **Yes** | Failing repro test → root-cause minimal fix → runtime proof |
| **`/ignis-investigate`** | Parallel read-only codebase investigation or forensics | **Yes** | Ranked evidence report (**Observed** / **Inferred** / **Unknown**) |
| **`/ignis-benchmark`** | Any latency, throughput, memory, or speedup claim | **Yes** | 6-check methodological audit (*Verified* or *Unverified*) |

---

## 3. Standalone Playbook Examples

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
