---
title: "Skill System"
owners: [garrytan]
soft_links: [/sprint-methodology, /multi-host-platform, /browse-daemon]
---

# Skill System

How gstack skills are authored, templated, registered, and delivered to AI agents.

---

## Architecture

Each skill is a **Markdown template** (SKILL.md.tmpl) with YAML frontmatter. The templating engine resolves variables, injects preamble content, and generates host-specific SKILL.md files that Claude Code (and other agents) consume.

```
SKILL.md.tmpl  →  gen-skill-docs.ts  →  SKILL.md (per host)
                       ↑
               Resolvers inject:
               - {{PREAMBLE}}
               - {{BASE_BRANCH_DETECT}}
               - {{REVIEW_DASHBOARD}}
               - {{BROWSE_SETUP}}
               - {{LEARNINGS_SEARCH}}
               - etc.
```

## Frontmatter Contract

```yaml
---
name: skill-name
preamble-tier: 1-4       # intensity of builder ethos injection
version: x.y.z
description: |
  One-liner. Use when... Proactively invoke when... (gstack)
allowed-tools:            # tool whitelist per skill
  - Bash
  - Read
  - AskUserQuestion
sensitive: true/false     # tier 4 = deployment/production skills
---
```

## Preamble Tiers

| Tier | Intensity | Used By |
|------|-----------|---------|
| 1 | Light | Utility skills (browse, setup) |
| 2 | Standard | Review, design skills |
| 3 | Startup mode | Office hours, CEO review |
| 4 | Sensitive/deployment | Ship, land-and-deploy, CSO |

All preambles inject the **builder ethos**: specificity over generalization, evidence over assumption, direct feedback over enthusiasm, completeness principle (boil lakes, flag oceans).

## Registration

- One directory per skill at top level (e.g., `review/`, `ship/`, `qa/`)
- Each contains `SKILL.md` (generated from template)
- `setup` script creates symlinks in `~/.claude/skills/gstack/` or per-project `.claude/skills/`
- Short names (`/qa`) or namespaced (`/gstack-qa`) via `~/.gstack/config.yaml`

## Key Decisions

1. **Skills are Markdown, not code.** Why: agents read prompts natively; no SDK or API layer needed. Skills are the prompt.

2. **Template generation, not runtime injection.** SKILL.md is pre-generated per host. Why: deterministic output, debuggable, no runtime template failures.

3. **Preamble tiers enforce voice consistency.** Why: Garry's voice (founder perspective, directness, humor) is preserved across all skills. Community PRs that soften tone are rejected.

4. **Allowed-tools whitelist per skill.** Why: prevents cross-contamination (no browse in ship, no write in review-only mode).

## Learning System

Operational learnings persist in `~/.gstack/projects/{slug}/learnings.jsonl`. Injected into skill prompts via `{{LEARNINGS_SEARCH}}` resolver. Learnings compound across sessions.
