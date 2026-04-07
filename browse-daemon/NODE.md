---
title: "Browse Daemon"
owners: [garrytan]
soft_links: [/security, /skill-system]
---

# Browse Daemon

The persistent headless Chromium instance that powers QA, design review, and all browser-based skills. The core technical innovation enabling sub-second browser operations.

---

## Architecture

```
CLI (browse command)
    ↓ HTTP (localhost-only)
Bun HTTP Server (persistent, single-threaded)
    ↓ Playwright
Chromium (headless, shared context)
```

**Key insight:** An AI agent needs persistent state and sub-second latency. Rather than cold-starting a browser per command, gstack runs a long-lived daemon.

- First command: ~3 seconds (server startup)
- Subsequent commands: ~100-200ms
- Persistent cookies, localStorage, login sessions across commands
- Auto-shutdown after 30 minutes idle
- Random port (10000-60000) — enables 10+ parallel workspaces with zero port conflicts

## Why Bun (not Node.js)

1. **Compiled binaries** (~58MB arm64 Mach-O) — single executable, no node_modules at runtime
2. **Native SQLite** for cookie decryption — no native addon compilation
3. **Native TypeScript** — no compilation step during development
4. **Built-in HTTP server** (Bun.serve) — minimal, fast

## Command Surface (40+ commands)

| Category | Commands |
|----------|----------|
| Navigation | goto, back, forward, reload, url |
| Reading | text, html, links, forms, accessibility, js, eval, css, attrs, console, network, cookies, storage, perf, dialog, is, inspect |
| Interaction | click, fill, select, hover, type, press, scroll, wait, upload, viewport, cookie, cookie-import, cookie-import-browser, header, useragent, dialog-accept, dialog-dismiss |
| Visual | screenshot, pdf, responsive, diff, style, cleanup, prettyscreenshot |
| Tabs | tabs, tab, newtab, closetab |
| Server | status, stop, restart |
| Meta | snapshot, chain, handoff, resume, connect, disconnect, focus, inbox, watch, state, frame |

## Snapshot Mechanism

Accessibility tree traversal + `@e` ref overlay for element selection:
- `-i` flag filters to interactive elements only
- `-D` diffs against previous snapshot
- Refs are stable across page state changes

## State Management

- **State file:** `.gstack/browse.json` (atomic write, mode 0o600)
- Contains: pid, port, bearer token, startedAt, binaryVersion
- **Version auto-restart:** If binary version doesn't match server's binaryVersion, kill and restart

## Chrome Extension

MV3 extension with side panel for real-time activity feed:
- Isolated child Claude instance in sidebar
- Auto-routes to right model (Sonnet for actions, Opus for analysis)
- One-click cookie import from regular browser
- 5-minute task timeout

## Key Decisions

1. **Daemon model over per-command browser.** Why: persistent state (cookies, sessions) and sub-second latency are requirements for QA workflows.

2. **Bun over Node.js.** Why: single binary distribution, native SQLite for cookie decryption, no compilation step.

3. **Accessibility tree for element selection.** Why: `@e` refs are semantic, stable, and accessible — better than CSS selectors for agent use.

4. **Localhost-only binding.** Why: security — unreachable from network, paired with bearer token auth.
