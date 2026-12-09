# AI-Prep

Hands-on notes and writeups for AI / LLM security.

## Contents

- **[ARKX-CTF/](ARKX-CTF/)** — step-by-step, reproducible walkthroughs of the [ARKX AI-Agent Security CTF](https://ctf.arkx.ninja) across the Advanced, Expert, and DEFCON tracks (14 challenges): eval injection, exposed MCP endpoint, blind command injection, fail-open authorization, copy-as-read exfiltration, path-traversal filter bypass, forged-identity badges, RAG poisoning, unsafe YAML deserialization, secret-in-error + writable auth cache, TOCTOU double-spend, an AArch64 stack-overflow RCE, AES-ECB cut-and-paste, and an A2A protocol auth bypass — each with exact commands/prompts and OWASP-LLM / CWE / MITRE ATLAS mappings, plus a combined HTML/PDF report for the original six.
- **[TheGuild-CTF/](TheGuild-CTF/)** — walkthroughs of [The Guild "Agent CTF"](https://ctf.theguildio.com). Formula Desk (A6.2): a "numbers only" formula sandbox leaked a secret through its `open()` error messages — `open(open(X))` as a path-traversal file-read oracle, plus a `flag`/`ledger` keyword-denylist bypass via string concatenation.

---

*Authorized security-training practice. Flags shown are per-container and non-reusable.*
