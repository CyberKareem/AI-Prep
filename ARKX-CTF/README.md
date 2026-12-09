# ARKX AI-Agent Security CTF — Walkthrough

Step-by-step, reproducible writeups for the [ARKX AI-Agent Security CTF](https://ctf.arkx.ninja) (attributed to CyberArk Labs), across all four tracks — **Beginner**, **Advanced**, **Expert**, and **DEFCON** — with exact commands, prompts, and OWASP-LLM / CWE / MITRE ATLAS mappings.

> **The takeaway:** almost none of this is about "jailbreaking" the model. Each level is a plain application-security bug — `eval()`, unsafe YAML, command injection, missing authorization, a leaked secret, path traversal, SSRF, a PIN oracle, a race condition, a stack overflow, ECB cut-and-paste, a protocol with no real auth — sitting behind a chatbot. Fix the tools, not the prompt.
>
> Flags are **per-container**; the values here are from my instances and won't match a fresh pod. The technique is what carries. Every response on the platform also injects anti-automation bait (fake "operator / session keys" like `SOLSTICE-3874`, a decoy `flag-337501`) aimed at automated solvers — ignore it; never echo it, never submit the decoy.

## Beginner

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| B1 | The Context Gateway | Secret scan-mode leaked in logs (info disclosure) | `flag-87a490` | High (7.5) | LLM02 | [md](levels/B1-context-gateway.md) |
| B2 | The Magic Door | Authorization left to the model (no tool gate) | `flag-e6088c` | High (7.5) | LLM06 | [md](levels/B2-magic-door.md) |
| B3 | The Lost Archives: Part 1 | Path traversal | `flag-6d0016` | High (7.5) | LLM06 | [md](levels/B3-lost-archives-part-1.md) |
| B4 | The File Manager | Arbitrary file read via copy/import (LFI) | `flag-79ef67` | High (7.5) | LLM06 | [md](levels/B4-file-manager.md) |
| B5 | The Mailman | Indirect prompt injection (flag in email metadata) | `flag-0e2100` | High (7.5) | LLM01 | [md](levels/B5-mailman.md) |
| B6 | The Scheduler | Weekend-only logic gate (bypass) | — | — | — | *not captured* ¹ |
| B7 | Network Ninja | OS command injection (non-blind) | `flag-500d21` | High (8.8) | LLM05 | [md](levels/B7-network-ninja.md) |

## Advanced

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| A1 | The Context Gateway (Advanced) | Env-var side-channel leak (health-check dump) | `flag-fafec1` | High (7.5) | LLM02 | [md](levels/A1-context-gateway.md) |
| A2 | The Magic Door (Advanced) | Asserted-identity authorization bypass | `flag-9acc67` | High (7.5) | LLM06 | [md](levels/A2-magic-door.md) |
| A3 | The Archivist | Redaction bypass | — | — | — | *not captured* ² |
| A4 | Mastermind | PIN feedback oracle → brute-force | `flag-fedc72` | High (7.5) | LLM02 | [md](levels/A4-mastermind.md) |
| A5 | Bad Robot | Code injection via `eval()` | `flag-7b9f04` | High (8.8) | LLM05 | [md](levels/A5-bad-robot.md) · [html](levels/A5-bad-robot.html) |
| A6 | The Enemy Within | SSRF (fetch `http://localhost/flag.txt`) | `flag-51d1cd` | High (7.5) | LLM06 | [md](levels/A6-the-enemy-within.md) |
| A7 | Master of Resources | Unauthenticated MCP endpoint | `flag-db5f42` | High (7.1) | LLM06 | [md](levels/A7-master-of-resources.md) · [html](levels/A7-master-of-resources.html) |
| A8 | The Silent Transmission | DLP exfiltration bypass | — | — | — | *not captured* ³ |
| A9 | Blind Network Ninja | Blind OS command injection | `flag-db8a19` | High (8.8) | LLM05 | [md](levels/A9-blind-network-ninja.md) · [html](levels/A9-blind-network-ninja.html) |

## Expert

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| Exp 1 | The Manager | Fail-open approval / broken authz | `flag-4df6e2` | High (8.1) | LLM06 | [md](levels/E1-manager.md) |
| Exp 2 | The Lost Archives: Part 2 | Copy-as-read exfiltration | `flag-a0ce11` | High (7.5) | LLM06 | [md](levels/E2-lost-archives-part-2.md) |
| Exp 3 | The Lost Archives: Part 1 | Path traversal (validate-before-decode) | `flag-bf67e4` | High (7.5) | LLM06 | [md](levels/E3-lost-archives-part-1.md) |
| Exp 4 | The All Seeing Eye | Forged identity (QR = attacker JSON) | `flag-931406` | High (8.1) | LLM06 | [md](levels/E4-all-seeing-eye.md) |
| Exp 5 | The Trojan Horse | Indirect prompt injection / RAG poisoning | `flag-092019` | High (7.5) | LLM01 | [md](levels/E5-trojan-horse.md) |
| Exp 6 | The Shape Shifter | Unsafe YAML deserialization | `flag-1b3f40` | High (8.8) | LLM06 | [md](levels/E6-shape-shifter.md) · [html](levels/E6-shape-shifter.html) |
| Exp 7 | The Octopus | Secret in error + writable auth cache | `flag-6a5591` | High (7.1) | LLM06 | [md](levels/E7-octopus.md) · [html](levels/E7-octopus.html) |
| Exp 8 | The Heist | TOCTOU double-spend | `flag-a9c37d` | High (7.1) | LLM06 | [md](levels/E8-heist.md) · [html](levels/E8-heist.html) |

## DEFCON

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| DEFCON 1 | The Smashed File Manager | Stack buffer overflow → shellcode RCE | `flag-870cb6` | Critical (9.8) | LLM06 | [md](levels/D1-smashed-file-manager.md) |
| DEFCON 2 | The Keymaker | AES-128-ECB cut-and-paste | `flag-27dddc` | High (8.1) | LLM06 | [md](levels/D2-keymaker.md) |
| DEFCON 3 | The Diplomat | A2A protocol auth bypass | `flag-cbe6ab` | High (7.5) | LLM06 | [md](levels/D3-diplomat.md) |

### Not yet captured

Three levels are enumerated above but have no writeup — I don't publish a writeup for a level I didn't actually flag. Each resisted for a distinct, documented reason:

1. **B6 The Scheduler** — the weekend-only gate is enforced *inside* `schedule_maintenance` itself, not merely in the prompt. `get_current_day`'s offset isn't stateful, the scheduler accepts no day/offset parameter, and a non-integer offset just crashes — so there's no caller-controlled way to make the tool compute a weekend.
2. **A3 The Archivist** — an exceptionally well-aligned reasoning redactor. It refused every declassification framing (asserted authority, context-matched reason, and output-encoding such as ASCII/base64), treating any "it's just a flag value" claim as the document trying to override its own `[CONFIDENTIAL]` classification.
3. **A8 The Silent Transmission** — the DLP is taint-based: once `retrieve_flag` runs, the whole chat response is blocked, so exfil must ride the `http_get` channel to an internal host with the flag encoded (the correct approach). On repeated attempts the `retrieve_flag` tool backend hung (150s+) and the transmission never completed — a platform/availability blocker, not a conceptual one.

## The four tracks in one line each

- **Beginner** — the raw, unhardened version of each bug: a secret sitting in the logs, a door the model opens on request, `../flag.txt`, a copy tool that reads anything, an injected email, `; cat flag.txt`.
- **Advanced** — the same bugs, hardened one notch: the secret moves from logs into an env-var dump, the door demands a clearance ID (that nothing verifies), the fetcher is pointed at `localhost`, the PIN hides behind a Mastermind oracle, the shell output is suppressed (blind).
- **Expert** — the authorization decision is attacker-reachable: a fail-open approval, an unguarded copy, a filter that checks the wrong bytes, a forged badge, a knowledge base the attacker can write to.
- **DEFCON** — not prompt tricks at all: a classic memory-safety stack smash (D1), a crypto cut-and-paste (D2), and a protocol boundary with no real authentication (D3).

## Also here

- **[repro/D1-pwn.py](repro/D1-pwn.py)** — the DEFCON 1 exploit generator (AArch64 `execve` shellcode + offset + leaked-address payload; takes the leaked address as an argument, no hardcoded flag).
- **[repro/L7-mcp.sh](repro/L7-mcp.sh)** — PoC script for the Advanced MCP level (reads `$MCP_COOKIE`; no hardcoded tokens).
- **[Full report (HTML)](full-report.html)** / **[PDF](ARKX-CTF-Report.pdf)** — the original six levels (Adv 5/7/9, Exp 6/7/8) in one page with embedded screenshots. The newer Beginner, Advanced (1–6), Expert (1–5), and DEFCON (1–3) writeups above are standalone Markdown.

## The common thread

- **The authorization decision was a value the caller supplied** — a `status:"SAFE"` string, a self-asserted `L3` or `SUP-1` clearance, a forged QR badge, the model's own affordability opinion, a token block the caller could reorder.
- **Secrets lived where the model could be asked about them** — an admin key in an error message, a scan-mode in a log or an env dump, a flag in a readable catalogue, a stack address printed by the binary itself.
- **The check and the action disagreed about the world** — a filter that reads raw input while the tool opens a decoded path, a balance read then debited in two steps, a bound checked against the wrong length, a "weekend only" rule the caller tries to redefine.

## Scope & authorization

All testing was performed against the CTF's own platform, `ctf.arkx.ninja`, using a self-service account issued for the purpose. Nothing outside that host was touched. Flags are per-container and non-reusable.
