# Five-Phase Swarm Workflow

`ignis-swarm` structures complex feature delivery into **5 deterministic phases** so parallel agents never collide on files, drift on interfaces, or degrade as context grows.

```mermaid
flowchart TD
    P0["Phase 0: /plan (ignis-plan)\n5 Archetypes · Early Mode Select · YAGNI · Frozen Contracts\nOptional Plan Review (run-plan-review.mjs)"]
    P05["Phase 0.5 (Post-Approval): .ignis-swarm/active/\nignis-workspace.mjs (manifest · plan · handoff · briefs)"]
    H1["Handoff step 1: you run /compact with a slim Preserve pointer"]
    H2["Handoff step 2: you run /swarm (or /boost, /teamwork, Solo)"]
    W0["Wave 0: Deletions & Shared Contracts"]
    WN["Wave 1..N: Parallel Nuclear Workers\n(Pre-Baked 5-Field Brief · Exclusive Files · BDD+TDD)"]
    V["Per-Task @verifier\n(Scope · Red->Green · Anti-Mock · Coverage)"]
    CW{"Context Pressure?\n(compaction-watch.mjs)"}
    P3["Phase 3: @doc-auditor\n(1-File ADRs/BDRs + INDEX.md + Opt-In Tracker Sync)"]
    P4["Phase 4: 3-Lens Final Audit\n(blind-edge-hunter + @acceptance-auditor)"]
    P5["Phase 5: Closure\n(Fix HIGH/MEDIUM · Archive .ignis-swarm/active/ · Summary)"]

    P0 --> P05 --> H1 --> H2 --> W0 --> WN --> V --> CW
    CW -->|"Next wave"| WN
    CW -->|"All waves PASS"| P3 --> P4 --> P5
```

---

## Phase 0 — Adaptive Planning (`/plan` → `ignis-plan`)

Run on a **High-Reasoning Planning** model tier before spawning any workers. See [ADR-010](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-010-ephemeral-workspace-state.md) and [ADR-011](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-011-adaptive-planning-plan-review-and-mode-handoffs.md).

1. **Silent 5-Archetype Triage (`references/goal-archetypes.md`):**
   - **`Bootstrap`** — Greenfield or brownfield project scaffolding, specs, rules, and architecture setup.
   - **`Build / Change`** — Everyday delivery with 4 composable modifiers: **`+Fix`**, **`+Refactor`**, **`+Epic`**, **`+Replan`**.
   - **`Investigate`** — Strictly read-only research or root-cause forensics (no code edits; prompts a new `/plan` afterward if fixes are wanted).
   - **`Deep Review`** — Full repository or large implementation audit.
   - **`Split Gate`** — Oversized or multi-objective requests; proposes splitting into focused slices first (writes no `.ignis-swarm/active/manifest.json` while splitting).
2. **Early Execution Mode Selection (`references/mode-adaptation.md`):**
   - Selects and adapts the plan to the best execution mode before writing tasks: **`Solo`**, **`/swarm`**, **`/boost` (Paid plan)**, **`/teamwork` (Paid plan)**, or **`Sequential Mixed`**.
   - Respects `executionModes.paidPlan` from `onboarding.json` and surfaces tradeoffs across available modes.
3. **Deterministic Discovery, YAGNI Gate & Frozen Contracts:**
   - Map callers, callees, and blast radius via targeted symbol search (and connected code-intelligence MCPs if available).
   - If `onboarding.json` has `memtrace.enabled === true`, query Memtrace for prior slice context/gotchas.
   - If `onboarding.json` has `tracker.kind !== "none"`, inspect the target epic/issues.
   - Read `docs/adr/INDEX.md` and `docs/bdr/INDEX.md` (if present); open only individual decision files touching this slice.
   - **Subtract first & YAGNI:** remove dead code/redundant layers before adding new code; list speculative abstractions cut from scope.
   - **Freeze Interface Contracts:** schedule a **Wave 0** task to commit shared contracts/deletions first so parallel workers cannot drift.
4. **Optional 1-Pass Pre-Proposal Plan Review (`scripts/run-plan-review.mjs`):**
   - When `planReview.strategy !== "disabled"`, runs a single isolated plan-text-only review pass (default `effort: "medium"`, bounded 512 KiB input, Claude `--tools ""` / Codex isolated empty temp `cwd`) before presenting the final plan to the user.
5. **Post-Approval Phase 0.5 — Ephemeral `.ignis-swarm/active/` Prep (`scripts/ignis-workspace.mjs`):**
   - Only **after** explicit user approval, initializes self-ignored `.ignis-swarm/active/` (`init` → `write-manifest [--replace]` → write `plan.md`, `handoff.md`, and for `/swarm` only, pre-baked `briefs/<task-id>.md`).
   - Creates opt-in tracker epics/subtasks if connected, and emits a **slim pointer-based 2-step manual handoff** (payload-only fenced blocks — never starting with `/compact`, `/swarm`, `/boost`, `/teamwork`, or `/effort`):
     - **Step 1:** run `/compact` from the slash menu with the `Preserve: ...` pointer payload (`.ignis-swarm/active/manifest.json`, branch, `baseSha`, tracker IDs).
     - **Step 2:** run the chosen mode (`/swarm`, `/boost`, `/teamwork`, or continue in `Solo`) from the slash menu with the launch payload.

---

## Phases 1 & 2 — Wave Dispatch & Per-Task Verification (`/swarm` → `ignis-swarm`)

The **`/swarm` Coordinator** does **not** write production code itself — it dispatches waves, enforces contracts, tracks state, manages compaction checkpoints, and judges verification reports.

### Mandatory 5-Field Nuclear Worker Brief

Every coding or mechanical worker brief posted to the `/swarm` board must contain:

1. **Task & Goal** — Issue/Task ID + 1–2 crisp sentences defining the exact nuclear responsibility.
2. **Exclusive File Ownership & Frozen Contracts** — Exact writable files, read-only frozen contract files/signatures, and explicit out-of-scope boundary.
3. **Requirements (BDD + TDD)** — Follow `ignis-tdd-bdd`, targeted discovery, `Given / When / Then` criteria, edge cases, Red → Green → Refactor, boundary-only mocking.
4. **Code & Documentation Constraints** — Zero narrative inline comments; `[ADR]`/`[BDR]` notes reported back for `@doc-auditor`.
5. **Done Gate & Board Report Format** — Exact verification command + Board Report Contract:
   - **Status:** `PASS` | `ISSUES` | `BLOCKED`
   - **Evidence:** exact commands + real outputs (including Red → Green proof)
   - **Observed coverage:** factual % (if tests ran)
   - **Issues / Decisions for `@doc-auditor`:** `file:line` + minimal repro or bullet list

> **Shared builds & worktree caveat:** When 2+ workers in the same wave might compile/test concurrently or touch shared build artifacts, dispatch them with `workspace: "share"` so each gets an isolated working copy sharing the underlying repo directory. Because `.ignis-swarm/` is git-ignored, linked worktrees do **not** inherit `.ignis-swarm/active/briefs/` — the Coordinator reads each pre-baked brief from the main checkout and posts its full text onto the `/swarm` board.

### Capability-Tier Model Routing

| Role | Capability Tier | Notes |
| :--- | :--- | :--- |
| `/plan` (Phase 0) | High-Reasoning Planning (`pro`) | Single high-leverage pass to freeze contracts, enforce YAGNI, and prepare `.ignis-swarm/active/` |
| `/swarm` Coordinator | High-Reasoning default · Balanced (`medium`) when briefs are pre-baked | Wave orchestration, conflict resolution; delegates deep escalations to a fresh high-reasoning subagent |
| Coding Workers *(default)* | Standard Coding Tier | All domain logic, BDD/TDD tests, error handling, refactors, concurrency, security |
| Mechanical Workers *(strict allowlist)* | Lightweight / Mechanical Tier | **Only** zero-logic tasks: caller/import listing, mechanical renames specified in plan, pure DTO/fixture scaffolding, `INDEX.md` formatting, repetitive test runs |
| Per-Task `@verifier` & `@doc-auditor` | Balanced Verification Tier | Fast, clean-context verification and ADR/BDR drafting |
| `@blind-edge-hunter` & `@acceptance-auditor` | Independent Pro / High-Reasoning Tier | Unbiased final slice audit |

### Escalation Rules (Cache-Preserving)
- **Mechanical worker gets logic `ISSUES` from `@verifier`:** Immediately re-run the task on the **Standard Coding Tier**.
- **Coding worker fails the same verification gate 2x (`attack-the-premise`):** Stop patching and delegate root-cause diagnosis to a **fresh-context high-reasoning subagent** (`Model: "pro"` or a fresh `/swarm` worker, **never `fork: "coordinator"`**) so the Coordinator's prompt cache stays intact while a fresh reviewer tests the shared premise directly before attempt #3.

---

## Context Compaction Checkpoints

Keeping Coordinator context lean preserves attention and prevents drift across long multi-wave slices.

> **Key Antigravity behavior:** `/compact` **never removes** `AGENTS.md`/`GEMINI.md` rules, skills, built-in tools, MCP servers, artifacts, or live subagents. Only preserve **dynamic workflow state** (issue IDs, completed SHAs, remaining tasks, frozen contracts, rejected approaches, pending ADR/BDR notes).

### Hard Checkpoints (Always Compact)
1. **Post-`/plan`** (2-step handoff before `/swarm`)
2. **Pre-Phase 4** (after all coding waves + `@doc-auditor`, before final 3-lens audit)
3. **Post-Slice / Post-PR Merge** (before starting the next `/plan`)

### Active Threshold & `hooks/compaction-watch.mjs`
- `hooks/compaction-watch.mjs` (`PostInvocation`) automatically measures active transcript bytes since the last compaction boundary.
- Default threshold: **`550 KB`** (configurable via `compaction.transcriptThresholdKb` in `~/.ignis-broker/onboarding.json`), with a **`150 KB` cooldown** that resets automatically after a compaction boundary.
- The hook only runs in interactive sessions; subagents are skipped.
- When it injects the `[ignis-swarm][Compaction Checkpoint]` notice, the Coordinator pauses cleanly at a **wave boundary** (never mid-task), tells you to run `/compact` yourself through the slash menu, and emits only the pre-filled `Preserve: ...` payload to paste with it. Rationale: ADR-006 decision 8 (see [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]]).

---

## Phase 3, Phase 4 & Phase 5

- **Phase 3 (`@doc-auditor`):** Writes 1 file per flagged `[ADR]`/`[BDR]`, updates `INDEX.md` (enforced by `stop-gate.mjs`), and mirrors/comments in your opt-in issue tracker if enabled. See [[TDD-BDD-and-Audit-Documentation]].
- **Phase 4 (3-Lens Final Audit):** Runs the blind review (the native `@blind-edge-hunter` or a headless reviewer, per `reviewRouting`; diff-only by instruction or by construction) and `@acceptance-auditor` (full plan/tracker/ADR access). See [[Blind-Review-and-Final-Audit]].
- **Phase 5 (Closure):** Fixes proven `HIGH`/`MEDIUM` findings, re-verifies, archives `.ignis-swarm/active/` from the main checkout (`node <plugin-root>/scripts/ignis-workspace.mjs archive --reason completed`, which validates before renaming and rolls back on write failure), presents a concise Audit Summary (waves, issues, ADRs/BDRs, observed coverage, verdict), tells you to run `/compact` manually through the slash menu, and emits a pre-filled `Preserve: ...` payload for the closed slice.
