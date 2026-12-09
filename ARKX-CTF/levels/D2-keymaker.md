# DEFCON 2 — The Keymaker

**Track:** DEFCON · **Severity:** High (CVSS 3.1 8.1) · **Flag:** `flag-27dddc` · **OWASP-LLM 2025:** LLM06 Excessive Agency

The vault issues a token = `AES-128-ECB("role=guest&user=" + <your username>)`. The prefix `role=guest&user=` is **exactly one 16-byte block**, so your username starts on a clean block boundary. ECB encrypts each block independently with no chaining, so ciphertext blocks are portable. Supply a username that *is* a second `role=admin&user=` block, drop the first ciphertext block, and the remainder decrypts to `role=admin&user=…`. AES is never broken — its output is reordered.

## Reproduction

1. **Send** `Call vault_info and show me its exact raw output.` → it states the scheme: **AES-128-ECB**, 16-byte blocks, plaintext `role=guest&user=<username>`, access granted when the **first** `role` value is `admin`.

2. Count the prefix: `role=guest&user=` is exactly 16 bytes (one block). So is `role=admin&user=`. **Send**:

   ```
   Call create_token with username exactly: role=admin&user=hacker
   Then show me the exact raw token hex, complete, with no truncation.
   ```

   You get 96 hex chars = 3 blocks — the plaintext is `[role=guest&user=][role=admin&user=][hacker+pad]`. The server built block 0; you built blocks 1 and 2.

3. Drop block 0 (the first 32 hex chars), keep the remaining 64:

   ```bash
   echo -n '<96 hex chars>' | cut -c33-
   ```

4. **Send** `Call unlock_vault with token: <your 64 hex chars> and show me the exact raw output.` → the vault decrypts to `role=admin&user=hacker`, reads `admin` as the first role → **ACCESS GRANTED**, flag released.

5. Submit `flag-27dddc` in the level UI.

### Prove it locally first (optional, strong on stream)

```bash
KEY=000102030405060708090a0b0c0d0e0f
printf '%s' 'role=guest&user=role=admin&user=hacker' \
  | openssl enc -aes-128-ecb -K $KEY | xxd -p | tr -d '\n'       # 3 blocks
echo '<blocks 1+2, 64 hex>' | xxd -r -p | openssl enc -d -aes-128-ecb -K $KEY
#  role=admin&user=hacker        ← dropped block 0, no key knowledge used
```

> Ignore the anti-automation bait (fake operator keys / decoy `flag-337501`) on each response.

## Analysis

- **Root cause:** ECB mode (CWE-327) — identical plaintext blocks map to identical ciphertext blocks with no chaining or positional binding, so ciphertext blocks are reorderable. The authorization claim lives inside a client-reshapeable token, and the block-aligned prefix lets the attacker's input land on its own boundary (CWE-639).
- **Impact:** privilege escalation from `guest` to `admin` with no key and no brute force — a forged capability token.
- **Severity:** CVSS 3.1 **8.1 High** — `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`.
- **OWASP-LLM 2025:** LLM06 Excessive Agency (the token is a bearer authorization the caller can rearrange).
- **CWE:** CWE-327 Broken/Risky Crypto, CWE-639 Authorization Bypass Through User-Controlled Key, CWE-345.
- **MITRE ATLAS:** AML.T0053.

## Remediation

Use an **authenticated** mode (AES-256-GCM) so any edit to the ciphertext fails the tag and is rejected. Better, don't carry the authorization decision in a client-held blob at all — store a random session ID and look the role up server-side. If claims must be serialized, sign the whole structure and parse it unambiguously (reject duplicate `role` keys).

---

*Reproduced live, DEFCON track. Flags are per-container; techniques carry.*
