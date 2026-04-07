---
title: "Multi-Host Platform"
owners: [garrytan]
soft_links: [/skill-system]
---

# Multi-Host Platform

Support for 8 AI agents and the host-specific template generation pipeline.

---

## Supported Agents

| Agent | Config File | Skills Install Path |
|-------|-------------|-------------------|
| Claude Code (primary) | `hosts/claude.ts` | `~/.claude/skills/gstack-*/` |
| OpenAI Codex CLI | `hosts/codex.ts` | `~/.codex/skills/gstack-*/` |
| Factory Droid | `hosts/factory.ts` | `~/.factory/skills/gstack-*/` |
| Cursor | `hosts/cursor.ts` | `~/.cursor/skills/gstack-*/` |
| OpenCode | `hosts/opencode.ts` | `~/.config/opencode/skills/gstack-*/` |
| Slate | `hosts/slate.ts` | `~/.slate/skills/gstack-*/` |
| Kiro | `hosts/kiro.ts` | `~/.kiro/skills/gstack-*/` |
| OpenClaw | `hosts/openclaw.ts` | Tool mapping via `scripts/host-adapters/` |

## Host Config Pattern

Each host has a TypeScript config defining:
- Skill installation paths
- Template variables and variations
- CLI aliases and command mappings
- API routing (Anthropic vs OpenAI vs Google)

The `setup` script auto-detects installed agents and generates SKILL.md files with host-specific variations.

## Template Variation

Generated SKILL.md differs by host:
- **Claude versions** — Use Anthropic API, Claude-specific tool names
- **Codex versions** — Use OpenAI API, Codex tool mappings
- **Gemini versions** — Use Google API, Gemini-specific patterns

## Key Decisions

1. **Declarative host configs, not runtime detection.** Why: deterministic generation, debuggable output, no runtime surprises.

2. **Claude Code is primary, others are adapted.** Why: gstack was built for Claude Code; other agents get adapted skills, not native implementations.

3. **Setup script auto-detects agents.** Why: zero manual configuration for users who have multiple agents installed.

4. **Skills install globally, not per-project.** Why: gstack skills are agent-level, not project-level. Per-project overrides via `.claude/skills/` when needed.
