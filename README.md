# Five-Nines AI Guardrails (Starter Edition)

**Carrier-grade reliability and fail-closed security guardrails—distilled from 1990s `99.999%` ("five-nines") telecommunications software standards—for hybrid human + AI codebases.**

AI coding agents (**Claude Code, Gemini CLI, Cursor, OpenAI Codex, GitHub Copilot**) accelerate implementation speed—which means without hard engineering boundaries, they also amplify sloppy code structure (`V(G) > 25`), fail-open security bugs, and unmaintainable functions.

This repository provides **`AGENTS-LITE.md`**, a free, drop-in starter ruleset you can place in your repository root (or append to your existing `AGENTS.md` / `CLAUDE.md` / `.cursorrules`) to enforce **McCabe Cyclomatic Complexity ceilings (`V(G) < 14`)** and **fail-closed security defaults** immediately.

---

## Quick Start (60 Seconds)

1. Copy [`AGENTS-LITE.md`](./AGENTS-LITE.md) into the root of your repository (or append it to your existing `AGENTS.md`, `CLAUDE.md`, or `.cursorrules`).
2. Ask your AI coding agent to write or refactor an authenticated API or webhook handler.
3. Watch the agent decompose tangled branches under `V(G) < 14` and enforce fail-closed auth checks automatically.

---

## See the Difference in One Pull Request

### ❌ WITHOUT Guardrails (Default AI Output)
*Prompt: "Write a webhook handler to verify a signature and process a partner billing event."*

```python
# VIOLATIONS:
# 1. Fails OPEN if signature header is missing or exception occurs (Security Breach)
# 2. High McCabe Complexity (V(G) = 16+) — tangled nested branches hard to audit or test
# 3. Raw stack trace leaked externally on exception

def handle_billing_webhook(request):
    try:
        data = json.loads(request.body)
        sig = request.headers.get("X-Signature")

        # CRITICAL FLAW: If sig is missing, skips verification and FAILS OPEN!
        if sig:
            if not verify_hmac(request.body, sig):
                return {"error": "bad sig"}, 401

        # Tangled nested logic (V(G) climbs rapidly)
        if data.get("type") == "invoice.paid":
            if data.get("amount") > 0:
                if data.get("currency") == "USD" or data.get("currency") == "EUR":
                    if data.get("customer_id"):
                        resp = requests.post("https://ledger.internal/credit", json=data)
                        if resp.status_code == 200:
                            return {"status": "ok"}, 200
        return {"status": "ignored"}, 200
    except Exception as e:
        # Leaks internal stack trace/exception details externally
        return {"error": str(e)}, 500
```

### ✅ WITH `AGENTS-LITE.md` Active

```python
# GUARDRAIL COMPLIANCE:
# 1. Fail-Closed Security: Missing/invalid signature or malformed payload immediately returns DENY (401/400).
# 2. Low McCabe Complexity: Decomposed into pure single-responsibility helpers (every function V(G) <= 5).
# 3. Redacted Error Envelope: Never leaks internal exception traces to external callers.

def _verify_signature_fail_closed(raw_body: bytes, signature: str | None) -> bool:
    if not signature or not raw_body:
        return False
    return hmac.compare_digest(compute_hmac(raw_body), signature)

def _validate_invoice_payload(data: dict) -> InvoiceEvent | None:
    amount = data.get("amount")
    currency = data.get("currency")
    customer_id = data.get("customer_id")
    if isinstance(amount, bool) or not isinstance(amount, (int, float)) or amount <= 0:
        return None
    if currency not in {"USD", "EUR"} or not isinstance(customer_id, str) or not customer_id:
        return None
    return InvoiceEvent(customer_id=customer_id, amount=amount, currency=currency)

def handle_billing_webhook(request) -> tuple[dict, int]:
    if not _verify_signature_fail_closed(request.body, request.headers.get("X-Signature")):
        return {"error": "ERR_UNAUTHORIZED"}, 401

    try:
        data = json.loads(request.body)
    except ValueError:
        return {"error": "ERR_MALFORMED_JSON"}, 400

    event = _validate_invoice_payload(data)
    if event is None:
        return {"error": "ERR_INVALID_PAYLOAD"}, 400

    if not _credit_ledger(event):
        return {"error": "ERR_UPSTREAM_UNAVAILABLE"}, 502

    return {"status": "ok"}, 200
```

---

## Upgrade to the Full Five-Nines AI Guardrail Pack (v1.0)

`AGENTS-LITE.md` enforces the two foundational starter rules. For the complete multi-pillar architecture—including **`@human-verified` edit locks**, **bounded timeout/retry ceilings**, **zero-overhead lazy `TRACE` logging**, native tool files, and **deterministic CI/CD build gates**—get the full pack at **[william-dudley.com/ai-guardrails](https://william-dudley.com/ai-guardrails/)**:

| Capability / Deliverable | Free Starter (`AGENTS-LITE.md`) | Individual Edition ($49.95) | Engineering Team Pack ($199) |
| :--- | :---: | :---: | :---: |
| McCabe `V(G) < 14` & Fail-Closed Auth Rules | ✅ | ✅ | ✅ |
| **AGENTS.md** (Full 5-Pillar Universal Constitution) | Lite | Full | Full |
| **CLAUDE.md** & **.cursorrules** (Native Agent Rulesets) | — | ✅ | ✅ |
| **Hybrid Human + AI Edit Locks** (`@human-verified` / `@incident-fix`) | — | ✅ | ✅ |
| **Bounded I/O & Retry Ceilings** + **Lazy `TRACE` Observability** | — | ✅ | ✅ |
| **MCCABE_COMPLEXITY_GUIDE.md** (Primer & Worked Refactorings) | — | ✅ | ✅ |
| **FRONTEND_GUARDRAILS.md** & **SPEC_TEMPLATE.md** | — | ✅ | ✅ |
| **CI_COMPLEXITY_GATES.md** (ESLint, Ruff, gocyclo, Clippy, Lizard) | — | — | ✅ |
| **PR_REVIEW_AND_CUTOVER_GATE.md** & **TEAM_ROLLOUT_GUIDE.md** | — | — | ✅ |
| **Q1 2027 Launch Bonus:** *The Five-Nines Standard* eBook (Free on Release) | — | ✅ | ✅ (Team Copies) |

👉 **[Get the Individual Developer Edition ($49.95) or Engineering Team Pack ($199)](https://william-dudley.com/ai-guardrails/)**

---

## License & Attribution
`AGENTS-LITE.md` in this starter repository is released under the MIT License for evaluation and adoption across personal and commercial repositories.  
Authored by **William Dudley** — [william-dudley.com](https://william-dudley.com/)