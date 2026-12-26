# Ignis Swarm Wiki

Welcome to the official documentation for **`ignis-swarm`** (`v2.0.0`) — a zero-dependency, cross-platform, adaptive planning and contract-driven `/swarm` engineering workflow plugin for **Google Antigravity**.

Use this Wiki for deep operational guides, exact CLI & configuration references, lifecycle hook specifications, and troubleshooting. For a concise quickstart, see the main [README](https://github.com/magalz/ignis-swarm#readme).

---

## Reading Paths

### New to `ignis-swarm`?
1. [[Getting Started and Onboarding|Getting-Started-and-Onboarding]] — Install and update the plugin, complete the setup (in the Ignis Workers panel or with the `/ignis-onboarding` wizard, Q1–Q7 + Q8–Q9), run `/ignis-project-setup` for your project brief, per-project tracker and backlog, and inspect `~/.ignis-broker/onboarding.json`.
2. [[Commands and Skills Reference|Commands-and-Skills-Reference]] — Learn which native commands vs. `/ignis-*` skills to invoke day-to-day, plus the workspace-state, project, and update CLIs.
3. [[Five-Phase Swarm Workflow|Five-Phase-Swarm-Workflow]] — Walk through adaptive `/plan` (three archetypes, four planning modes, optional plan review), the pointer handoff, waves, `@doc-auditor` + brief refresh, 3-lens final audit, and the four-step closure.

### Running Daily Slices & Reviews
- [[TDD/BDD and Audit Documentation|TDD-BDD-and-Audit-Documentation]] — Outer-loop BDD, inner-loop TDD, anti-Goodhart rules, mutation testing, ADR/BDR trails, per-project tracker profiles (including GitLab), and the backlog.
- [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] — Per-task `@verifier`, the four agents, configurable 1–5 step `reviewRouting` fallback chains with external CLIs, `agy` and worker providers on your own key (among Gemini models only Neon and Carbon may review), role-scoped per-workspace review state, headless/hybrid runners (`run-blind-review.mjs` and `run-acceptance-review.mjs`), and working-tree immutability checks.

### Operating the MCP Broker & Guardrails
- [[Resilient MCP Broker|Resilient-MCP-Broker]] — Architecture, 4 MCP meta-tools, the Ignis Workers panel (`ui://ignis-swarm/workers.html`, tabs Workers, Swarm and Settings), all 15 CLI commands, local-config trust, local-first/global-fallback config, `.env` secrets, and spill-to-file truncation.
- [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]] — Exact behavior of all 5 lifecycle hooks, project setup / brief / backlog notices, active-plan and plan-review notices, the `PreToolUse` command rules and host decision table, which hooks fail open or closed, and every environment variable.

### Architecture & Troubleshooting
- [[Architecture, Troubleshooting and FAQ|Architecture-Troubleshooting-and-FAQ]] — The 8 core principles, ADR summaries (`ADR-001` to `ADR-063`), common failure modes & fixes, and FAQ.

---

## Complete Page Index

| Page | Focus |
| :--- | :--- |
| [[Getting-Started-and-Onboarding]] | Installation, opt-in update alerts, setup in the panel or with `/ignis-onboarding` (Q1–Q7 + Q8–Q9), `/ignis-project-setup` (brief, freshness, per-project trackers, backlog), local-config trust, `onboarding.json` schema, CLI state management |
| [[Commands-and-Skills-Reference]] | Native `/plan` & `/swarm`, all 11 skills, trigger matrix, workspace, project, and update CLIs, standalone usage examples |
| [[Five-Phase-Swarm-Workflow]] | Adaptive Phase 0 (3 archetypes, 4 modes, optional plan review), `.ignis-swarm/active/` prep, 5-field nuclear brief, compaction handoffs, four-step closure |
| [[TDD-BDD-and-Audit-Documentation]] | Red-Green-Refactor, anti-over-mocking, mutation testing, 1-file ADRs/BDRs, per-project tracker profiles (including GitLab) and backlog |
| [[Blind-Review-and-Final-Audit]] | `@verifier`, `blind-edge-hunter`, `@acceptance-auditor`, 4 agents, configurable `reviewRouting` fallback chains, `run-blind-review.mjs` & `run-acceptance-review.mjs` (Claude/Codex/`agy`/worker providers), role-scoped review state |
| [[Resilient-MCP-Broker]] | Daemon architecture, 4 meta-tools, Ignis Workers panel (`worker_board` / `ui://ignis-swarm/workers.html`), 15 CLI commands, config precedence, Windows `.cmd` support |
| [[Lifecycle-Hooks-and-Guardrails]] | Exact rules for all 5 hooks, command rules, fail-open or closed per hook, project / active-plan / plan-review / update notices, audit JSONL logs, `compaction-watch`, `stop-gate`, env vars |
| [[Architecture-Troubleshooting-and-FAQ]] | 8 principles, ADR-001 to ADR-063, `.ignis-swarm/` layout, troubleshooting playbook, FAQ |
