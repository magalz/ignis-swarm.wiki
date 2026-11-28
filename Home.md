# Ignis Swarm Wiki

Welcome to the official documentation for **`ignis-swarm`** (`v1.2.0`) — a zero-dependency, cross-platform, adaptive, contract-driven engineering workflow plugin for **Google Antigravity**.

Use this Wiki for deep operational guides, exact CLI & configuration references, lifecycle hook specifications, and troubleshooting. For a concise quickstart, see the main [README](https://github.com/magalz/ignis-swarm#readme).

---

## Reading Paths

### New to `ignis-swarm`?
1. [[Getting Started and Onboarding|Getting-Started-and-Onboarding]] — Install the plugin, complete `/ignis-onboarding`, and inspect `~/.ignis-broker/onboarding.json`.
2. [[Commands and Skills Reference|Commands-and-Skills-Reference]] — Learn which native commands vs. `/ignis-*` skills to invoke day-to-day.
3. [[Five-Phase Swarm Workflow|Five-Phase-Swarm-Workflow]] — Walk through `/plan`, a manual `/compact` and `/swarm` handoff, waves, `@doc-auditor` → 3-lens final audit.

### Running Daily Slices & Reviews
- [[TDD/BDD and Audit Documentation|TDD-BDD-and-Audit-Documentation]] — Outer-loop BDD, inner-loop TDD, anti-Goodhart rules, mutation testing, ADR/BDR trails, and opt-in tracker profiles.
- [[Blind Review and Final Audit|Blind-Review-and-Final-Audit]] — Per-task `@verifier`, the four agents, `reviewRouting` strategies, per-workspace review state, headless Claude Opus / Codex CLI runners (`run-blind-review.mjs`), and `@acceptance-auditor`.

### Operating the MCP Broker & Guardrails
- [[Resilient MCP Broker|Resilient-MCP-Broker]] — Architecture, 4 MCP meta-tools, all 15 CLI commands, local-config trust, local-first/global-fallback config, `.env` secrets, and spill-to-file truncation.
- [[Lifecycle Hooks and Guardrails|Lifecycle-Hooks-and-Guardrails]] — Exact behavior of all 5 lifecycle hooks, the `PreToolUse` command rules and host decision table, which hooks fail open or closed, and every environment variable.

### Architecture & Troubleshooting
- [[Architecture, Troubleshooting and FAQ|Architecture-Troubleshooting-and-FAQ]] — The 8 core principles, ADR summaries (`ADR-001` to `ADR-011`), common failure modes & fixes, and FAQ.

---

## Complete Page Index

| Page | Focus |
| :--- | :--- |
| [[Getting-Started-and-Onboarding]] | Installation, `/ignis-onboarding` Q1–Q6 + Q7–Q8, local-config trust, `onboarding.json` schema (`executionModes`, `planReview`), CLI state management |
| [[Commands-and-Skills-Reference]] | Native `/plan`, `/compact`, `/swarm`, `/boost`, `/teamwork`, all 10 skills, trigger matrix, standalone usage examples |
| [[Five-Phase-Swarm-Workflow]] | Adaptive Phase 0 (5 archetypes, early mode selection, Phase 0.5 `.ignis-swarm/active/`), 5-field nuclear briefs, cache-preserving escalation, pointer compaction handoffs |
| [[TDD-BDD-and-Audit-Documentation]] | Red-Green-Refactor, anti-over-mocking, mutation testing, 1-file ADRs/BDRs, tracker profiles |
| [[Blind-Review-and-Final-Audit]] | `@verifier`, `blind-edge-hunter`, 4 agents, `reviewRouting`, `run-blind-review.mjs` & `run-plan-review.mjs` (Claude/Codex), per-workspace review state |
| [[Resilient-MCP-Broker]] | Daemon architecture, 4 meta-tools, 15 CLI commands, config precedence, Windows `.cmd` support |
| [[Lifecycle-Hooks-and-Guardrails]] | Exact rules for all 5 hooks (including `[Active Plan]` & `[Phase 0 Plan Review]` notices, `stop-gate` guard), command rules, fail-open or closed per hook, env vars |
| [[Architecture-Troubleshooting-and-FAQ]] | 8 principles, ADR index (`ADR-001`–`ADR-011`), troubleshooting playbook, FAQ |
