---
title: "Sprint Methodology"
owners: [garrytan]
soft_links: [/skill-system]
---

# Sprint Methodology

The Think-Plan-Build-Review-Test-Ship-Reflect workflow that organizes gstack's 23+ skills into a systematic software development process.

---

## Sprint Phases

### 1. Think
- **`/office-hours`** — YC Office Hours diagnostic. Two modes: Startup (6 forcing questions exposing demand reality) or Builder (design thinking brainstorm). Outputs a design doc.

### 2. Plan
- **`/plan-ceo-review`** — CEO/founder rethinking. Four modes: Scope Expansion, Selective Expansion, Hold Scope, Scope Reduction. Challenges premises, finds the 10-star product.
- **`/plan-eng-review`** — Eng manager architecture lock-in. Data flow diagrams, edge cases, test matrices, failure modes.
- **`/plan-design-review`** — Senior designer interactive review. Rates 0-10, explains what 10 looks like, edits plan to get there.
- **`/plan-devex-review`** — DX lead interactive review. Developer personas, TTHW benchmarking, magical moments.
- **`/design-consultation`** — Design system from scratch. Researches landscape, proposes creative risks, builds DESIGN.md.
- **`/autoplan`** — Auto-review pipeline: CEO, design, eng, DX in sequence. Surfaces only taste decisions at approval gate.

### 3. Build
- **`/design-shotgun`** — Generate 4-6 AI mockup variants, comparison board, feedback, iteration.
- **`/design-html`** — Turn approved mockup into production HTML/CSS. Pretext-native, zero deps.

### 4. Review
- **`/review`** — Staff engineer pre-landing review. Finds bugs that pass CI but fail in production. Auto-fixes obvious issues.
- **`/design-review`** — Designer visual audit. Spacing, hierarchy, AI slop patterns. Atomic fixes with before/after screenshots.
- **`/investigate`** — Systematic debugging. Iron Law: no fixes without root cause. Four phases.
- **`/codex`** — Independent OpenAI Codex review (pass/fail gate, adversarial challenge, open consultation).

### 5. Test
- **`/qa`** — QA lead: test, find bugs, fix source, commit atomically, re-verify.
- **`/qa-only`** — QA reporter: structured bug report, no fixes.

### 6. Ship
- **`/ship`** — Release engineer: sync main, test, coverage audit, push, PR. Bootstraps test frameworks if missing.
- **`/land-and-deploy`** — Post-approval: merge, CI, deploy, canary verify.
- **`/canary`** — SRE post-deploy monitoring: console errors, performance regressions, page failures.
- **`/document-release`** — Post-ship doc updates: README, ARCHITECTURE, CONTRIBUTING, CHANGELOG, VERSION.

### 7. Reflect
- **`/retro`** — Weekly retrospective: commit analysis, work patterns, code quality. `/retro global` aggregates across all projects + all AI tools.

## Three Core Principles (Builder Ethos)

### 1. Boil the Lake
AI compression means completeness is cheap. A "lake" is boilable (100% coverage, all edge cases). An "ocean" is not (multi-quarter migration). Always do the complete thing when marginal cost is seconds.

### 2. Search Before Building
Three layers of knowledge: Tried & true (standard patterns), New & popular (current best practices), First principles (original observations). Prize Layer 3 — the eureka moment.

### 3. User Sovereignty
AI recommends, users decide. Even when two models agree, present, explain, ask — never act unilaterally. The Iron Man suit philosophy: augment, don't replace.

## Key Decisions

1. **Skills map to sprint phases, not tool categories.** Why: the process is the product — skills guide the workflow, not just provide functionality.

2. **Each skill is self-contained.** Why: any skill can be invoked independently; dependencies are on the methodology, not on runtime coupling.

3. **Review readiness dashboard.** Skills check preconditions before running (tests pass, diff clean, etc.). Why: prevents wasted review cycles on unready code.

4. **Autoplan chains reviews automatically.** Why: most projects need all three reviews (CEO, design, eng); autoplan removes manual sequencing while still surfacing taste decisions.
