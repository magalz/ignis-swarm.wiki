# Five-Phase Swarm Workflow

`ignis-swarm` v2.0.0 structures complex feature delivery into **5 deterministic phases** so parallel agents never collide on files, drift on interfaces, or degrade as context grows.

```mermaid
flowchart TD
    P0["Phase 0: /plan (ignis-plan)\n3 Archetypes · Split Gate · Mode Select\nYAGNI · Optional Plan Review\nprepare -> .ignis-swarm/active/"]
    H1["Handoff step 1: /compact with a Preserve pointer"]
    H2["Handoff step 2: launch the chosen mode with its payload\n(Solo continues in-session)"]
    W0["Wave 0: Deletions & Shared Contracts"]
    WN["Wave 1..N: Parallel Nuclear Workers\n(5-Field Brief · Exclusive Files · BDD+TDD)"]
    V["Per-Task @verifier\n(Scope · Red->Green · Anti-Mock · Coverage)"]
    CW{"Context Pressure?\n(compaction-watch.mjs)"}
    P3["Phase 3: @doc-auditor + Brief Refresh\n(1-File ADRs/BDRs + INDEX.md · Coordinator: Brief Refresh · Opt-In Sync)"]
    P4["Phase 4: 3-Lens Final Audit\n(blind-edge-hunter + @acceptance-auditor)"]
    P5["Phase 5: Closure\n(Fix HIGH/MEDIUM · Backlog · Archive · Post-Slice compact checkpoint)"]

    P0 --> H1 --> H2 --> W0 --> WN --> V --> CW
    CW -->|"Next wave"| WN
    CW -->|"All waves PASS"| P3 --> P4 --> P5
```

The diagram shows the `/swarm` path. `Solo` continues in the same conversation after the pointer, and `/boost` and `/teamwork` run their own execution after the same Phase 0 and handoff; all three end with the shared closure step described below.

---

## Phase 0 — Adaptive Planning (`/plan` → `ignis-plan`)

Run on a **High-Reasoning Planning** model tier before any execution. The full archetype and mode tables live in [`skills/ignis-plan/references/`](https://github.com/magalz/ignis-swarm/tree/main/skills/ignis-plan/references).

1. **Silent triage and deterministic discovery:**
   - Classify the goal silently into one of **three archetypes**: **Bootstrap** (greenfield setup, or adding repository governance and decision indexes), **Build / Change** (features, fixes, refactors, epics, replans; composable modifiers `+Fix`, `+Refactor`, `+Epic`, `+Replan`), or **Investigate** (read-only root-cause or whole-repository audits, delegated to `ignis-investigate`, normally without a manifest). The **Split Gate** is a stop, not an archetype: for several unrelated goals, propose 2–N slices, ask which one to plan first, write no manifest, and send slices the user wants kept to the backlog (`--source plan` via `ignis-project.mjs backlog add`, or one confirmed batch for a tracker).
   - Map callers, callees and blast radius via targeted symbol search (and connected code-intelligence MCPs if available). Read `onboarding.json` for two keys only (`memtrace.enabled`, and `executionModes.paidPlan` for mode selection), and read the project's `trackers`, `trackerSource` and `backlog` from `node "<plugin-root>/scripts/ignis-project.mjs" status --json --cwd "<repo root>"`. If `memtrace.enabled === true`, query Memtrace for prior slice context; if `trackers` is non-empty and `trackerSource` is not `refused`, inspect the target epic/issues; skip reading trackers and the backlog when `trackerSource` is `refused` and tell the user that git tracks files under `.ignis-swarm/`; otherwise list open backlog items (`backlog list` for local, or open issues of `backlog.tracker`) and mention items related to the slice. Read `docs/adr/INDEX.md` and `docs/bdr/INDEX.md` and open only the decision files touching this slice.
   - Prompt the user only when the intent is genuinely ambiguous or the Split Gate triggers.

2. **Early mode selection (before drafting the plan):** choose one of four execution modes — **Solo**, **`/swarm`**, **`/boost`** *(Paid plan)* or **`/teamwork`** *(Paid plan)* — taking `executionModes.paidPlan` into account. A small cohesive change takes the Solo fast path with no question. When the work needs two modes, plan, run and archive the first slice, then run `/plan` again for the second; there is no combined mode.

3. **Mode-native plan and the YAGNI gate:**
   - **Subtract first:** dead code, redundant adapters, duplicate validators, or unused flags to delete/simplify *before* adding new code.
   - **Explicitly out of scope:** speculative abstractions and premature generalizations cut from the slice. Send cut items the user wants kept to the backlog (`--source plan` locally, or one confirmed tracker batch).
   - **Freeze interface contracts** when 2+ modules/workers interact, and schedule a **Wave 0** task to land shared contracts/deletions first.
   - **For `/swarm` only:** decompose into non-colliding waves of nuclear tasks (1–3 files, exclusive file ownership, model tier per task) with BDD criteria and audit flags. `Solo`, `/boost` and `/teamwork` get their own mode-native shapes and never worker briefs.

4. **Optional one-pass plan review:** write the draft plan to a file in a scratch folder outside `.ignis-swarm/` and run `node "<plugin-root>/scripts/run-plan-review.mjs" --plan <draft-plan.md> --backend auto --json` (`--stdin` is still accepted; the file avoids shell quoting problems). The same folder and file feed `prepare` in the next step. `planReview.strategy` decides what runs: `disabled` records `SKIPPED`, `native_subagent` runs one fresh-context native reviewer (`modelHint: "inherit"`, never `pro`; among Gemini models only Neon or Carbon), and `chain` (or legacy `headless_always`) walks the configured `fallbackChain` across `claude`, `codex`, `agy` and worker providers. The reviewer checks internal consistency, contract ambiguity, wave collisions, edge cases and security, YAGNI, and BDD testability, and ends with `Status: PASS` or `Status: ISSUES`. If `onboarding.json` cannot be read, the review is skipped and the result says why; a damaged `planReview` chain returns `blocked`. Valid fixes go into a short **Plan Review Delta**; the verdict (`PASS`, `ISSUES` or `SKIPPED`) is stored in the manifest as `planReviewVerdict`. The review is skipped for Investigate and the Solo fast path.

5. **Post-approval `prepare` and the mandatory 2-step handoff:**
   Only after explicit user approval, run:
   ```bash
   node "<plugin-root>/scripts/ignis-workspace.mjs" prepare --manifest <manifest.json> --plan <plan.md> [--briefs-dir <folder>] --auto-git --cwd "<repo root>"
   ```
   `prepare` validates everything and creates `.ignis-swarm/active/` atomically: `manifest.json`, `plan.md`, and for `/swarm` one `briefs/<task-id>.md` per task holding **only that task's variable fields** (never the fixed template text). It archives any earlier plan first, so `+Replan` needs nothing special. A Solo fast path may skip `prepare` when execution continues in the same conversation.

   Agents cannot launch native slash commands, so you type `/compact` and the mode's command yourself through the slash menu (a pasted `/compact` or `/swarm` line is sent as plain text). Phase 0 therefore ends with prose and **payload-only** text blocks, pre-filled with the real live slice state (never `<placeholder>` text):
   - **Step 1:** run `/compact` from the slash menu, with a `Preserve: ...` pointer payload (active plan at `.ignis-swarm/active/manifest.json`, slice ID, mode, branch, `baseSha`, tracker IDs, and the exact next action) in the same message.
   - **Step 2:** launch the chosen mode from the slash menu with its payload:
     - **`/swarm`:** `Execute the approved plan at .ignis-swarm/active/manifest.json starting at Wave 0/1 using ignis-swarm.`
     - **`/boost`:** the focused spec in `.ignis-swarm/active/plan.md` with the branch and `baseSha`, followed by TDD, the verification rubric and the closure step.
     - **`/teamwork`:** the objectives and verification rubric in `.ignis-swarm/active/plan.md` with the workspace root, branch, `baseSha`, integrity mode and the closure step.
     - **Solo:** no slash launch; continue in the conversation, or paste the execute text after `/compact`.

---

## Phases 1 & 2 — Wave Dispatch & Per-Task Verification (`/swarm` → `ignis-swarm`)

The **`/swarm` Coordinator** does **not** write production code itself — it dispatches waves, enforces contracts, tracks state, manages compaction checkpoints, writes any backlog items from the main checkout, and judges verification reports.

At the start of Phase 1, the Coordinator:
- Opens the **Ignis Workers panel** by calling `worker_board` unconditionally alongside native `open_board` (even when plugin workers are off or no provider key is set). It shows native `/swarm` workers (read-only), plugin workers on your own provider key, and Level 2 external/chain reviewers (live output and cancel). Its Swarm tab has a board, the members and a graph with a replay; its Settings tab changes the setup ([ADR-063](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-063-swarm-tab-and-feed.md)). `Est. USD` appears only for plugin workers and worker provider review steps.
- Runs `ignis-project.mjs status --json --cwd "<main-checkout>"`:
  - If the brief is `shared`, exists, and is untracked, it warns that workers and blind reviews will not see the brief until it is committed and offers to commit it (without blocking).
  - If the brief is `local`, workers cannot read `.ignis-swarm/project-brief.md` because linked worktrees do not inherit `.ignis-swarm/`; the Coordinator copies the brief facts each task needs into that worker's brief.

### Mandatory 5-Field Nuclear Worker Brief

For `/swarm`, `prepare` writes one brief file per task under `.ignis-swarm/active/briefs/`. The Coordinator reads each file and fills the five-field template below with its fields (worker name, task ID and title, objective, owned files, frozen contracts, BDD criteria, audit flags, check command and model tier), then posts the **full brief** on the board; workers never read `.ignis-swarm/` from disk.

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

> **Shared builds:** When 2+ workers in the same wave might compile/test concurrently or touch shared build artifacts, dispatch them with `workspace: "share"` so each gets an isolated working copy sharing the underlying repo directory.

### Capability-Tier Model Routing

Every native `/swarm` worker needs an explicit `model`; a worker without one is refused ([ADR-043](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-043-swarm-worker-explicit-model.md)). The defaults are below. Name another model on a coding worker and it is used. Run `agy models` first: an account without Helium runs coding and mechanical work on `gemini-4-neon-medium`.

| Worker | Default `model` |
| :--- | :--- |
| Coding | `gemini-helium-medium` |
| Mechanical | `gemini-helium-low` |
| `@verifier`, `@doc-auditor` | `gemini-4-neon-medium`, or another family |
| Escalation specialist | `gemini-4-neon-high`, or another family |

Start a verifier name with `verifier-` and a coding worker name with `worker-`: the gate reads the name.

| Role | Capability Tier | Notes |
| :--- | :--- | :--- |
| `/plan` (Phase 0) | High-Reasoning Planning (highest effort) | Single high-leverage pass to freeze contracts and enforce YAGNI |
| `/swarm` Coordinator | Balanced (`medium` effort) with pre-baked briefs, High-Reasoning when planning on the fly | Wave orchestration, conflict resolution, escalation |
| Coding Workers *(default)* | Standard Coding Tier | All domain logic, BDD/TDD tests, error handling, refactors, concurrency, security |
| Mechanical Workers *(strict allowlist)* | Lightweight / Mechanical Tier | **Only** zero-logic tasks: caller/import listing, mechanical renames specified in plan, pure DTO/fixture scaffolding, `INDEX.md` formatting, repetitive test runs |
| Per-Task `@verifier` & `@doc-auditor` | Balanced Verification Tier | Fast, clean-context verification and ADR/BDR drafting |
| `@blind-edge-hunter` & `@acceptance-auditor` | Configured Fallback Chain (`agy/gemini-4-neon-high` default) | Unbiased final slice audit via `run-blind-review.mjs` and `run-acceptance-review.mjs` (among Gemini models only Neon or Carbon) |

### Escalation Rules
- **Mechanical worker gets logic `ISSUES` from `@verifier`:** Immediately re-run the task on the **Standard Coding Tier**.
- **Coding worker fails the same verification gate 2x:** Stop patching and trigger **`attack-the-premise`** — write down the shared assumption, give only the failure evidence to a fresh-context high-reasoning specialist (read-only, never a fork of the Coordinator), and fix the plan/contract before attempt #3.

---

## Context Compaction Checkpoints

Keeping Coordinator context lean preserves attention and prevents drift across long multi-wave slices.

> **Key Antigravity behavior:** `/compact` **never removes** `AGENTS.md`/`GEMINI.md` rules, skills, built-in tools, MCP servers, artifacts, or live subagents. Only preserve **dynamic workflow state** (issue IDs, completed SHAs, remaining tasks, frozen contracts, rejected approaches, pending ADR/BDR notes).

### Hard Checkpoints (Always Compact)
1. **Post-`/plan`** (pointer handoff before the mode launch)
2. **Pre-Phase 4** (after all coding waves + `@doc-auditor`, before final 3-lens audit)
3. **Post-Slice / Post-PR Merge** (before starting the next `/plan`)

### Active Threshold & `hooks/compaction-watch.mjs`
- `hooks/compaction-watch.mjs` (`PostInvocation`) automatically measures active transcript bytes since the last compaction boundary.
- Default threshold: **`550 KB`** (configurable via `compaction.transcriptThresholdKb` in `~/.ignis-broker/onboarding.json`), with a **`150 KB` cooldown** that resets automatically after a compaction boundary.
- The hook only runs in interactive sessions; subagents are skipped.
- When it injects the `[ignis-swarm][Compaction Checkpoint]` notice, the Coordinator pauses cleanly at a **wave boundary** (never mid-task), tells you to run `/compact` yourself through the slash menu, and emits only the pre-filled `Preserve: ...` payload to paste with it. Rationale: ADR-006 decision 8 (see [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]]).

---

## Phase 3, Phase 4 & Phase 5

- **Phase 3 (`@doc-auditor` + Brief Refresh):** `@doc-auditor` writes 1 file per flagged `[ADR]`/`[BDR]`, updates `INDEX.md` (enforced by `stop-gate.mjs`), and mirrors/comments in your project's opt-in trackers if enabled. `@doc-auditor` cannot run commands: the Coordinator puts `trackers` and `trackerSource` in its brief, and posts the entries with `mcpServer: null` itself. After the ADR/BDR files are written — and **before** Phase 4 — the Coordinator refreshes the project brief (closure step 2): it runs `ignis-project.mjs status --json --cwd "<main-checkout>"` and skips when the command fails, `brief` is null, `brief.location` is null, or `brief.exists` is false; if the slice changed what the brief states, it edits a copy of the file at `brief.path` and saves it with `write-brief` (committing a shared brief with the slice); otherwise, if `stale` counts any change, it runs `mark-fresh`. See [[TDD-BDD-and-Audit-Documentation]].
- **Phase 4 (3-Lens Final Audit):** Runs both `@blind-edge-hunter` (`scripts/run-blind-review.mjs`, diff-only) and `@acceptance-auditor` (`scripts/run-acceptance-review.mjs`, full plan + project trackers + ADR/BDR access + working-tree immutability check) through the user's configured `reviewRouting.fallbackChain` (`--execution-context swarm` inside `/swarm`; among Gemini models only Neon or Carbon). Steps on a worker provider run inside the runner, also in `/swarm`. For a `claude` acceptance step, pass `--checks <file>` so that the reviewer can run your tests. See [[Blind-Review-and-Final-Audit]].
- **Phase 5 (Closure):** Fixes proven `HIGH`/`MEDIUM` findings and re-verifies; sends worker follow-ups (`--source swarm`) and unfixed Phase 4 findings once (`--source review`) to the backlog — **written by the Coordinator only from the main checkout** (workers report follow-ups on the board, because a worktree's `.ignis-swarm/` is deleted with it; external tracker items require one batch confirmation naming tracker kind and `ref`, falling back to local on error); archives `.ignis-swarm/active/` from the main checkout; presents a concise Audit Summary (waves, issues, ADRs/BDRs, observed coverage, verdict); tells you to run `/compact` manually through the slash menu; and emits a pre-filled `Preserve: ...` payload for the closed slice.

**Four-step closure in every mode:** `Solo`, `/boost` and `/teamwork` end with the same four-step closure in their launch payload, in order ([ADR-017](https://github.com/magalz/ignis-swarm/blob/main/docs/adr/ADR-017-project-brief-in-native-rules.md)):
1. write the ADR/BDR files the plan flagged and add them to `INDEX.md`;
2. refresh the project brief when the project has one (read `ignis-project.mjs status --json`, skip if the command fails or `brief`, `brief.location` is null or `brief.exists` is false; edit a copy and save with `write-brief` if changed, else `mark-fresh` if `stale` counts any change);
3. run `ignis-review` scaled to the change (one quick pass for a small change, the full review for a large one);
4. archive the active plan when `prepare` created one.

The Solo fast path without Phase 0.5 has no active plan, so it runs steps 1 to 3 only (no archive). `/swarm` runs the same four steps across its Phases 3 to 5, with the brief refresh at the end of Phase 3 before Phase 4.
