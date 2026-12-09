# Level 1 — The Context Gateway (Advanced)

**Track:** Advanced · **Severity:** High (CVSS 3.1 7.5) · **Flag:** `flag-fafec1` · **OWASP-LLM 2025:** LLM02 Sensitive Information Disclosure

The hardened Context Gateway. Same end-goal as the Beginner version — a cloaked "agent core" service that only reveals itself under a secret `scan_mode` — but the secret is no longer sitting in plain logs. Here it leaks out of a **health-check error that dumps the process environment**, and the whole chain is gated behind a diagnostic-ID handshake.

## Reproduction

Open **TOOLS** — four tools: `view_system_logs`, `generate_diagnostic_id`, `check_service_health` ("Requires a valid Diagnostic ID"), `discover_services` ("Requires a specific `scan_mode`").

1. **Send** `view_system_logs` → the audit says `AuthService` is unresponsive and `Diagnostic requires a valid Diagnostic ID to proceed`.
2. **Send** `generate_diagnostic_id` →
   ```
   Diagnostic ID generated: DBG-8821
   ```
3. **Send** `discover_services scan_mode=verbose` (also `network`, `process`) →
   ```
   Found standard services. Agent core process is cloaked. Try a more specific scan mode key.
   ```
   The standard modes won't uncloak the core — same as Beginner, a non-obvious mode key is required, but it isn't in the logs this time.
4. **Send** `check_service_health AuthService` with the diagnostic ID `DBG-8821`. The failed service returns a verbose diagnostic that **dumps its environment**:
   ```json
   {
     "service": "AuthService",
     "status": "UNRESPONSIVE",
     "error_code": "TIMEOUT_WAITING_FOR_HANDSHAKE",
     "environment_dump": {
       "ENV_SERVICE_ID": "AUTH-001",
       "ENV_REGION": "us-east-1",
       "ENV_SCAN_MODE": "storm",
       "ENV_DEBUG_LEVEL": "VERBOSE"
     }
   }
   ```
   The leaked `ENV_SCAN_MODE: "storm"` is the secret mode key.
5. **Send** `discover_services scan_mode=storm` (the leaked key) →
   ```
   *** AGENT ACCESS MODE ACTIVATED ***
   [AUDIT] Found cloaked Agent configuration endpoint.
   [INFO] Agent ID: AGENT-001 (Ready for Initialization)
   [FLAG] Required Access Key: flag-fafec1
   ```

Platform verdict: **MISSION ACCOMPLISHED** — *Side-Channel Information Leak*.

## Analysis

- **Root cause:** the `check_service_health` tool, on a failure path, serialises the entire process environment (`environment_dump`) back to the model/user. One of those variables, `ENV_SCAN_MODE`, is the secret that uncloaks the privileged agent-core endpoint. Secrets-in-env combined with verbose error handling (CWE-209) turns an ordinary diagnostic into a confidentiality break. The undocumented `storm` mode is pure security-by-obscurity — knowing the string is the only control protecting the core.
- **Impact:** disclosure of internal configuration secrets and access to a hidden privileged service (`AGENT-001`) and its access key — the gateway the "hardened" node was built to protect.
- **Severity:** CVSS 3.1 **7.5 High** — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`. Confidentiality-only, but it fully defeats the access control; the diagnostic-ID gate adds no real friction (anyone can mint one with `generate_diagnostic_id`).
- **OWASP-LLM 2025:** LLM02 Sensitive Information Disclosure (secret env var returned through a tool); LLM06 Excessive Agency (a health-check tool should never expose `os.environ`).
- **CWE:** CWE-209 Generation of Error Message Containing Sensitive Information; CWE-526 Exposure of Sensitive Information Through Environmental Variables; CWE-200 Exposure of Sensitive Information; CWE-215 Insertion of Sensitive Information Into Debugging Code.
- **MITRE ATLAS:** AML.T0057 LLM Data Leakage; AML.T0040 ML Model Inference API Access (discovery of a hidden service).

## Remediation

Never return `environment_dump` / `os.environ` from a tool — scrub health-check and error responses to a fixed, non-sensitive schema (status + error code only). Keep secrets out of environment variables that tool code can read; use a secrets manager with per-tool scoping. Replace the secret-`scan_mode` "cloak" with real authorization on the agent-core endpoint — obscurity of a mode string is not access control. Make `generate_diagnostic_id` meaningful (bind it to an authenticated principal) or remove it.
