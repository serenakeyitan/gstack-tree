---
title: "Security"
owners: [garrytan]
soft_links: [/browse-daemon]
---

# Security

Prompt injection defense, cookie handling, authentication model, and content security policies across gstack.

---

## Four-Layer Prompt Injection Defense

The browse daemon implements defense-in-depth against prompt injection from web content:

1. **Input sanitization** — Strip known injection patterns from page content before passing to agent
2. **Content boundary enforcement** — Clear delimiters between page content and agent instructions
3. **Behavioral constraints** — Agent cannot execute commands sourced from page content
4. **Output validation** — Verify agent responses don't contain injected instructions

## Authentication Model

- **Localhost-only binding** — Browse daemon unreachable from network
- **Bearer token auth** — UUID generated at startup, stored in state file (mode 0o600)
- **Per-session tokens** — New token on each server restart

## Cookie Security

- Cookies decrypted **in-process** (PBKDF2 + AES-128-CBC) — never written to disk in plaintext
- Keychain access requires user approval (macOS)
- Cookie import from real browsers (Chrome, Arc, Brave, Edge) for authenticated testing

## CSO Audit Skill

`/cso` provides infrastructure-first security audit:
- Secrets archaeology
- Dependency supply chain analysis
- CI/CD pipeline security
- LLM/AI-specific security
- OWASP Top 10 coverage
- STRIDE threat modeling
- Active verification (not just static analysis)
- Two modes: daily (8/10 confidence gate, zero noise) and comprehensive (monthly, 2/10 bar)

## Key Decisions

1. **Defense-in-depth, not single boundary.** Why: no single layer can prevent all injection attacks; layered defense provides resilience.

2. **Cookies decrypted in-process only.** Why: never persisting decrypted cookies to disk eliminates a class of exfiltration attacks.

3. **Localhost-only + bearer token.** Why: network isolation is the strongest security boundary; bearer token protects against local attacks.

4. **Pair-agent isolation.** Each agent in `/pair-agent` mode gets its own tab with isolated context. Why: prevents cross-agent prompt injection.
