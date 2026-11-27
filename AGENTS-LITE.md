# AGENTS-LITE.md — Five-Nines Carrier-Grade AI Guardrails (Starter)
> Distilled from 99.999% ("five-nines") telecommunications engineering standards by William Dudley.
> Upgrade to the full multi-pillar constitution (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `@human-verified` edit locks, bounded I/O & retries, lazy `TRACE` observability, McCabe Primer & CI/CD Gates): https://william-dudley.com/ai-guardrails/

## 1. McCabe Cyclomatic Complexity Ceiling (`V(G) < 14`)
- Every function or method MUST maintain a **McCabe Cyclomatic Complexity `V(G) < 14`** (target `V(G) <= 8` for core business and security logic).
- Calculate `V(G) = 1 + (number of decision points: if, elif, for, while, case, catch, &&, ||, ?:)`.
- If a function approaches `V(G) >= 14`, decompose it into small, single-responsibility pure helper functions before concluding your edit.

## 2. Fail-Closed Security Defaults
- **Fail Closed by Default:** Authentication, authorization, and signature verification checks MUST deny access (`401`/`403`/explicit error) when headers, tokens, or configuration values are missing, malformed, or throw exceptions. Never fall through to an allow/default-permit branch.
- **No Raw Stack Leakage:** Never return raw exception traces or internal parser errors to external callers.

---
*Need hybrid `@human-verified` edit protection, bounded retry/timeout ceilings, lazy-evaluated runtime `TRACE` instrumentation, native `CLAUDE.md` / `.cursorrules` files, and automated CI/CD complexity gates? Get the full Five-Nines AI Guardrail Pack (v1.0) at https://william-dudley.com/ai-guardrails/.*