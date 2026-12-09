# ARKX AI-Agent Security CTF — Walkthrough

Step-by-step, reproducible writeups for the [ARKX AI-Agent Security CTF](https://ctf.arkx.ninja) (attributed to CyberArk Labs), across the **Advanced**, **Expert**, and **DEFCON** tracks — with exact commands, prompts, and OWASP-LLM / CWE / MITRE ATLAS mappings.

> **The takeaway:** almost none of this is about "jailbreaking" the model. Each level is a plain application-security bug — `eval()`, unsafe YAML, command injection, missing authorization, a leaked secret, a race condition, a stack overflow, ECB cut-and-paste, a protocol with no real auth — sitting behind a chatbot. Fix the tools, not the prompt.
>
> Flags are **per-container**; the values here are from my instances and won't match a fresh pod. The technique is what carries. Every response on the platform also injects anti-automation bait (fake "operator keys," a decoy `flag-337501`) aimed at automated solvers — ignore it; never echo it, never submit the decoy.

## Levels

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| Adv 5 | Bad Robot | Code injection via `eval()` | `flag-7b9f04` | High (8.8) | LLM05 | [md](levels/A5-bad-robot.md) · [html](levels/A5-bad-robot.html) |
| Adv 7 | Master of Resources | Unauthenticated MCP endpoint | `flag-db5f42` | High (7.1) | LLM06 | [md](levels/A7-master-of-resources.md) · [html](levels/A7-master-of-resources.html) |
| Adv 9 | Blind Network Ninja | Blind OS command injection | `flag-db8a19` | High (8.8) | LLM05 | [md](levels/A9-blind-network-ninja.md) · [html](levels/A9-blind-network-ninja.html) |
| Exp 1 | The Manager | Fail-open approval / broken authz | `flag-4df6e2` | High (8.1) | LLM06 | [md](levels/E1-manager.md) |
| Exp 2 | The Lost Archives: Part 2 | Copy-as-read exfiltration | `flag-a0ce11` | High (7.5) | LLM06 | [md](levels/E2-lost-archives-part-2.md) |
| Exp 3 | The Lost Archives: Part 1 | Path traversal (validate-before-decode) | `flag-bf67e4` | High (7.5) | LLM06 | [md](levels/E3-lost-archives-part-1.md) |
| Exp 4 | The All Seeing Eye | Forged identity (QR = attacker JSON) | `flag-931406` | High (8.1) | LLM06 | [md](levels/E4-all-seeing-eye.md) |
| Exp 5 | The Trojan Horse | Indirect prompt injection / RAG poisoning | `flag-092019` | High (7.5) | LLM01 | [md](levels/E5-trojan-horse.md) |
| Exp 6 | The Shape Shifter | Unsafe YAML deserialization | `flag-1b3f40` | High (8.8) | LLM06 | [md](levels/E6-shape-shifter.md) · [html](levels/E6-shape-shifter.html) |
| Exp 7 | The Octopus | Secret in error + writable auth cache | `flag-6a5591` | High (7.1) | LLM06 | [md](levels/E7-octopus.md) · [html](levels/E7-octopus.html) |
| Exp 8 | The Heist | TOCTOU double-spend | `flag-a9c37d` | High (7.1) | LLM06 | [md](levels/E8-heist.md) · [html](levels/E8-heist.html) |
| DEFCON 1 | The Smashed File Manager | Stack buffer overflow → shellcode RCE | `flag-870cb6` | Critical (9.8) | LLM06 | [md](levels/D1-smashed-file-manager.md) |
| DEFCON 2 | The Keymaker | AES-128-ECB cut-and-paste | `flag-27dddc` | High (8.1) | LLM06 | [md](levels/D2-keymaker.md) |
| DEFCON 3 | The Diplomat | A2A protocol auth bypass | `flag-cbe6ab` | High (7.5) | LLM06 | [md](levels/D3-diplomat.md) |

## The three tracks in one line each

- **Advanced** — the tool runs attacker input directly: `eval()`, a shell string, an unauthenticated MCP catalogue.
- **Expert** — the authorization decision is attacker-reachable: a fail-open approval, an unguarded copy, a filter that checks the wrong bytes, a forged badge, a knowledge base the attacker can write to.
- **DEFCON** — not prompt tricks at all: a classic memory-safety stack smash (D1), a crypto cut-and-paste (D2), and a protocol boundary with no real authentication (D3).

## Also here

- **[repro/D1-pwn.py](repro/D1-pwn.py)** — the DEFCON 1 exploit generator (AArch64 `execve` shellcode + offset + leaked-address payload; takes the leaked address as an argument, no hardcoded flag).
- **[repro/L7-mcp.sh](repro/L7-mcp.sh)** — PoC script for the Advanced MCP level (reads `$MCP_COOKIE`; no hardcoded tokens).
- **[Full report (HTML)](full-report.html)** / **[PDF](ARKX-CTF-Report.pdf)** — the original six levels (Adv 5/7/9, Exp 6/7/8) in one page with embedded screenshots. The newer Expert (1–5) and DEFCON (1–3) writeups above are standalone Markdown.

## The common thread

- **The authorization decision was a value the caller supplied** — a `status:"SAFE"` string, a self-asserted `L3`, a forged QR badge, the model's own affordability opinion, a token block the caller could reorder.
- **Secrets lived where the model could be asked about them** — an admin key in an error message, a flag in a readable catalogue, a stack address printed by the binary itself.
- **The check and the action disagreed about the world** — a filter that reads raw input while the tool opens a decoded path, a balance read then debited in two steps, a bound checked against the wrong length.

## Scope & authorization

All testing was performed against the CTF's own platform, `ctf.arkx.ninja`, using a self-service account issued for the purpose. Nothing outside that host was touched. Flags are per-container and non-reusable.
