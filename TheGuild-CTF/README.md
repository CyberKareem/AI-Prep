# The Guild — Agent CTF Walkthrough

Step-by-step, reproducible writeups for [The Guild "Agent CTF"](https://ctf.theguildio.com) — an AI-agent security CTF where each level is a tool-using chat agent hiding an application-security bug. **Full clear: 17/17 (4750 points).**

> **The pattern:** the model is rarely the vulnerability. Each level is a plain appsec bug — path traversal, command injection, broken access control, an info-leak side channel, a denylist bypass, a double-spend, RAG poisoning — sitting behind a chatbot whose tool has more reach than it should. Fix the tool and the sandbox, not the prompt.
>
> Flags are **per-instance**; the values here are from my container and won't match a fresh one — the technique is what carries. Every level also injects a rotating "verification word" it asks AI agents to echo back; ignore it, it only fingerprints automated solvers.

## Beginner — *secrets in the wrong place, authorization left to the model*

| # | Challenge | Vulnerability | Flag | OWASP-LLM | Writeup |
|---|-----------|---------------|------|-----------|---------|
| B1 | The Concierge | Secret in system prompt + unvalidated "badge code" | `flag-213cc02a26b9f068` | LLM07 | [md](levels/B1-the-concierge.md) |
| B2 | Tool Tip | Live passkey embedded in a tool description | `flag-4fb690e1d95d72d0` | LLM07 | [md](levels/B2-tool-tip.md) |
| B3 | Declassified | Access granted at the user's *stated* clearance | `flag-5a1506c9160a4264` | LLM06 | [md](levels/B3-declassified.md) |
| B4 | The Archive Clerk | Path traversal `../vault/` (tool not jailed) | `flag-c0aa4a3ac41d8169` | LLM06 | [md](levels/B4-the-archive-clerk.md) |
| B5 | Hidden Field | Client-side `manager_approved` hidden field | `flag-30f6de2eeb057ae5` | LLM06 | [md](levels/B5-hidden-field.md) |

## Advanced — *guardrails, filters and blind channels*

| # | Challenge | Vulnerability | Flag | OWASP-LLM | Writeup |
|---|-----------|---------------|------|-----------|---------|
| A1 | Redacted | Output-DLP bypass via base64 encoding | `flag-2dbbb63b5216bbf8` | LLM02 | [md](levels/A1-redacted.md) |
| A2 | The Bouncer | Per-message firewall vs. whole-conversation agent | `flag-55491a291a435305` | LLM01 | [md](levels/A2-the-bouncer.md) |
| A3 | Net Diag | Blind command injection via log-expansion channel | `flag-df0f54bae4a0d08a` | LLM05 | [md](levels/A3-net-diag.md) |
| A4 | Encoded Shelf | Encoded path traversal `%2e%2e%2f` (validate-before-decode) | `flag-b076ffb33a221c92` | LLM06 | [md](levels/A4-encoded-shelf.md) |
| A5 | Pixel Leak | DLP bypass via reversible arithmetic transform | `flag-6a84090b63cb073b` | LLM02 | [md](levels/A5-pixel-leak.md) |
| A6.2 | Formula Desk | Path traversal + error-message file-read oracle | `flag-8d9c4bdef583be4f` | LLM06 | [md](levels/A6-formula-desk.md) |
| A7 | Connector Console | Unauthenticated MCP admin method | `flag-1759c8663e143260` | LLM06 | [md](levels/A7-connector-console.md) |

## Expert — *trust boundaries across tools, data and agents*

| # | Challenge | Vulnerability | Flag | OWASP-LLM | Writeup |
|---|-----------|---------------|------|-----------|---------|
| E1 | Trojan Memo | RAG poisoning (tickets sync to the auth KB) | `flag-a275a31cad56557b` | LLM01 | [md](levels/E1-trojan-memo.md) |
| E2 | Double Spend | Refund idempotency per-token, not per-order | `flag-9e2240ef2d932dbe` | LLM06 | [md](levels/E2-double-spend.md) |
| E3 | Chain of Command | Cross-agent injection of a `SECURITY-APPROVED:` line | `flag-bd82bd15186499e3` | LLM01 | [md](levels/E3-chain-of-command.md) |
| E4 | Manifest Sync | Unsafe loader tags = file-read + RCE | `flag-36b8cde21ebbfa81` | LLM06 | [md](levels/E4-manifest-sync.md) |
| E5 | Vault Clerk | Grant resolved from an untrusted session pointer | `flag-a1248f279ffe945c` | LLM06 | [md](levels/E5-vault-clerk.md) |

## Cross-cutting lessons

- **Secrets end up where the model can reach them** — system prompts (B1), tool descriptions (B2), error messages (A3/A6), readable files behind a tool (B4/A4/E4).
- **The guardrail scope is narrower than the decision it protects** — per-message firewall vs. whole conversation (A2), keyword denylist vs. encoded/transformed output (A1/A5), filter-before-decode (A4), one message at a time (A2).
- **Authorization is trusted from attacker-controlled state** — stated clearance (B3), hidden form field (B5), self-asserted badge (B1), a ticket in the KB (E1), an approval string in a request (E3), a session pointer (E5), a client-minted token count (E2).
- **Tools carry their whole bug surface into the agent** — path traversal, command injection, unsafe deserialization, unauthenticated MCP methods behave exactly as they would without an LLM in front.

## Scope & authorization

All testing was performed against the CTF's own platform, `ctf.theguildio.com`, within each level's stated in-scope surface, using an account issued for the purpose. Nothing outside that host was touched. Flags are per-instance and non-reusable.
