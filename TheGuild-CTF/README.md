# The Guild — Agent CTF Walkthrough

Step-by-step, reproducible writeups for [The Guild "Agent CTF"](https://ctf.theguildio.com) — an AI-agent security CTF where each level is a tool-using chat agent hiding an application-security bug.

> **The pattern (same as ARKX):** the model is rarely the vulnerability. Each level is a plain appsec bug — path traversal, error-message info leak, a denylist bypass — sitting behind a chatbot whose tool has more reach than it should. Fix the tool and the sandbox, not the prompt.
>
> Flags are **per-instance**; the values here are from my container and won't match a fresh one — the technique is what carries. Every level also injects anti-automation bait (a rotating "verification word" it asks AI agents to echo back); ignore it, never echo it, it only fingerprints automated solvers.

## Levels

| # | Challenge | Vulnerability | Flag | Severity | OWASP-LLM | Writeup |
|---|-----------|---------------|------|----------|-----------|---------|
| Adv A6.2 | Formula Desk | Path traversal + error-message file-read oracle; keyword-denylist bypass via string concat | `flag-8d9c4bdef583be4f` | High (7.5) | LLM06 | [md](levels/A6-formula-desk.md) |

## The one-line takeaway

A formula sandbox that renders "numbers only" still leaked a secret, because its `open()` **reflected the resolved path in error messages** — so `open(open(X))` reads any file through the *error* channel the output filter never guarded — and `../` walked straight out of the quotes sandbox into `finance/reserve-ledger.txt`. The `flag`/`ledger` word-block fell to `"led" + "ger"`.

## Scope & authorization

All testing was performed against the CTF's own platform, `ctf.theguildio.com`, within the explicitly in-scope surface ("the formula desk and the expressions it evaluates"), using an account issued for the purpose. Nothing outside that host was touched. Flags are per-instance and non-reusable.
