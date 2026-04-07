---
title: "gstack"
owners: [garrytan, serenakeyitan]
---

# gstack

The living source of truth for **gstack** — an open-source software factory of 23+ specialized AI skills that transform Claude Code into a virtual engineering team. Created by Garry Tan (YC President & CEO), gstack enables a single builder to ship 10,000-20,000 lines of production code per day through a systematic Think-Plan-Build-Review-Test-Ship-Reflect sprint methodology.

**Source repo:** [garrytan/gstack](https://github.com/garrytan/gstack)

---

## Domains

- **[skill-system/](skill-system/NODE.md)** — Skill architecture, templating engine, preamble injection, resolver system, and host-specific generation.
- **[browse-daemon/](browse-daemon/NODE.md)** — Persistent Chromium daemon, command registry, snapshot mechanism, cookie management, and content security.
- **[sprint-methodology/](sprint-methodology/NODE.md)** — The Think-Plan-Build-Review-Test-Ship-Reflect workflow and how each skill maps to sprint phases.
- **[security/](security/NODE.md)** — Prompt injection defense, cookie decryption, localhost-only binding, bearer token auth, and content security policies.
- **[multi-host-platform/](multi-host-platform/NODE.md)** — Support for 8 AI agents (Claude, Codex, Cursor, Factory, OpenCode, Slate, Kiro, OpenClaw) and host-specific template generation.
- **[members/](members/NODE.md)** — Team member definitions and responsibilities.

---

## Working with the Tree

Keep decision context here. Keep implementation detail in the source repos this tree describes.

See [AGENTS.md](AGENTS.md) for agent instructions — the before/during/after workflow, ownership model, and tree maintenance.

See [about.md](.agents/skills/first-tree/references/about.md) for background — the problem, the idea, and who it's for.

See the installed framework documentation:
- [principles.md](.agents/skills/first-tree/references/principles.md) — core principles with examples
- [ownership-and-naming.md](.agents/skills/first-tree/references/ownership-and-naming.md) — node naming and ownership model
