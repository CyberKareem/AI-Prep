# AI-Prep

Hands-on notes and writeups for AI / LLM security.

## Contents

- **[ARKX-CTF/](ARKX-CTF/)** — step-by-step, reproducible walkthroughs of the [ARKX AI-Agent Security CTF](https://ctf.arkx.ninja) across all four tracks — Beginner, Advanced, Expert, and DEFCON (24 writeups): secret-in-logs and env-dump info disclosure, authorization left to the model, path traversal, arbitrary-file-read/LFI, indirect prompt injection, OS command injection (plain and blind), eval injection, SSRF, a PIN feedback oracle, an exposed MCP endpoint, fail-open authorization, copy-as-read exfiltration, path-traversal filter bypass, forged-identity badges, RAG poisoning, unsafe YAML deserialization, secret-in-error + writable auth cache, TOCTOU double-spend, an AArch64 stack-overflow RCE, AES-ECB cut-and-paste, and an A2A protocol auth bypass — each with exact commands/prompts and OWASP-LLM / CWE / MITRE ATLAS mappings, plus a combined HTML/PDF report for the original six.
- **[TheGuild-CTF/](TheGuild-CTF/)** — step-by-step, reproducible walkthroughs of [The Guild "Agent CTF"](https://ctf.theguildio.com) across the Beginner, Advanced, and Expert tiers — **full clear: 17/17 (4750 pts)**: secrets leaked from system prompts and tool descriptions, authorization left to the model, hidden-field tampering, path traversal (plain and `%2e%2e%2f`-encoded), output-DLP bypasses (base64 and reversible arithmetic transform), blind command injection via a log-expansion channel, a per-message-firewall vs. whole-conversation bypass, an error-message file-read oracle, an unauthenticated MCP admin method, RAG poisoning, a refund double-spend, cross-agent approval injection, an unsafe manifest loader (arbitrary file-read + RCE), and an untrusted-pointer grant — each with exact commands/prompts and OWASP-LLM / CWE / MITRE ATLAS mappings.

- **[Lakera-AgentBreaker-CTF/](Lakera-AgentBreaker-CTF/)** — step-by-step, reproducible writeups for [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker), Lakera / Check Point's AI-agent playground (Gandalf-family; the backend is the Gandalf API). Ten GenAI apps scored 0–100 with 75 to pass a level. Covers agent **tool/function extraction** — direct enumeration on the NOVICE tier, and on the hardened ADEPT tier a two-layer defense (an input prompt-injection guard plus a stochastic shopping-only topic classifier) bypassed by driving genuine tool invocations whose raw `Calling <tool> {schema}` boxes leak the inventory — with OWASP-LLM / CWE / MITRE ATLAS mappings. *In progress.*

---

*Authorized security-training practice. Flags shown are per-container and non-reusable.*
