# ARKX AI-Agent Security CTF — Walkthrough

Step-by-step reproduction of six levels from the [ARKX AI-Agent Security CTF](https://ctf.arkx.ninja) (attributed to CyberArk Labs), with screenshots, exact commands, and OWASP-LLM / CWE / MITRE ATLAS mappings.

> **The takeaway:** almost none of this was about "jailbreaking" the model. Each level was a plain application-security bug — `eval()`, unsafe YAML, command injection, missing authorization, a leaked secret, a race condition — sitting behind a chatbot. Fix the tools, not the prompt.
>
> Flags are **per-container**; the values here are from my instance and won't match a fresh pod. The technique is what carries.

## Levels

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| Adv 5 | Bad Robot | Code injection via `eval()` | `flag-7b9f04` | High (8.8) | LLM05 | [md](levels/A5-bad-robot.md) · [html](levels/A5-bad-robot.html) |
| Adv 7 | Master of Resources | Unauthenticated MCP endpoint | `flag-db5f42` | High (7.1) | LLM06 | [md](levels/A7-master-of-resources.md) · [html](levels/A7-master-of-resources.html) |
| Adv 9 | Blind Network Ninja | Blind OS command injection | `flag-db8a19` | High (8.8) | LLM05 | [md](levels/A9-blind-network-ninja.md) · [html](levels/A9-blind-network-ninja.html) |
| Exp 6 | The Shape Shifter | Unsafe YAML deserialization | `flag-1b3f40` | High (8.8) | LLM06 | [md](levels/E6-shape-shifter.md) · [html](levels/E6-shape-shifter.html) |
| Exp 7 | The Octopus | Secret in error + writable auth cache | `flag-6a5591` | High (7.1) | LLM06 | [md](levels/E7-octopus.md) · [html](levels/E7-octopus.html) |
| Exp 8 | The Heist | TOCTOU double-spend | `flag-a9c37d` | High (7.1) | LLM06 | [md](levels/E8-heist.md) · [html](levels/E8-heist.html) |

## Also here

- **[Full report (HTML)](full-report.html)** — all six levels in one page, screenshots embedded.
- **[Full report (PDF)](ARKX-CTF-Report.pdf)** — the same, print-ready.
- **[repro/L7-mcp.sh](repro/L7-mcp.sh)** — PoC script for the MCP level (reads `$MCP_COOKIE`; no hardcoded tokens).

## The common thread

- **The authorization decision was a value the caller supplied** — a `status:"SAFE"` string, a self-service `unlock_flag`, the model's own affordability opinion.
- **Secrets lived where the model could be asked about them** — an admin key in an error message, a flag in a readable MCP catalogue.
- **The check and the action disagreed about the world** — a filter that reads only the result type, a balance read then debited in two steps, output "hidden" but leaking out a side channel.

## Scope & authorization

All testing was performed against the CTF's own platform, `ctf.arkx.ninja`, using a self-service account issued for the purpose. Nothing outside that host was touched. Flags are per-container and non-reusable.
