---
name: api-security
description: >-
  Design, implement, and audit secure HTTP/REST and microservice APIs. Use when
  building or reviewing endpoints, input validation, SQL queries, CORS, SSRF
  defenses, security headers, password hashing, session cookies, CSRF, JWTs,
  PASETO, OAuth 2.0/OIDC flows, object-level authorization (BOLA/IDOR),
  RBAC/ABAC/capabilities, rate limiting, audit logging, or service-to-service
  mTLS authentication.
---

# API Security

Operational security guide grounded in Neil Madden's *API Security in Action*.
Effective API security is layered, context-specific defense enforced in code —
not an architecture-diagram box bolted on after implementation.

## Core Design Principles

Apply these invariants on every API surface (Ch. 1–3, Ch. 6):

- **Fail closed (default deny):** Reject requests unless an explicit rule,
  verified credential, or allowlist matches. Never fall back to permit on error.
- **Defense in depth:** Layer independent controls so failure of one layer
  (gateway, middleware, or input check) never breaches the whole system.
- **Principle of least authority (POLA):** Grant DB accounts, tokens, services,
  and users only the minimum rights required — no more, no less.
- **Complete mediation:** Authenticate and authorize every request on every
  resource; never trust internal networks or client-claimed identities.
- **Explicit trust boundaries:** Draw boundaries by ownership/privilege; treat
  all data crossing a boundary as untrusted and enforce revocation at edges.
- **Separation of duties:** Separate privileged operators from audit log readers
  and separate signing keys from encryption keys.
- **Make insecure code hard to write:** Enforce security properties via types,
  allowlisted wrappers, and secure defaults rather than developer discipline.

## Mandatory Request Filter Pipeline

Layer the five core controls in this exact order (Ch. 1, Ch. 3):

```text
[TLS] -> [1. Rate Limit] -> [2. AuthN] -> [3. Audit Start] -> [4. AuthZ] -> [Handler]
                                                                               |
                         [Always-Run Headers & Audit End (finally)] <----------+
```

1. **Transport encryption:** Serve APIs over TLS only. Reject plain HTTP rather
   than redirecting — API clients transmit credentials on the first request.
2. **Rate limiting (first app filter + edge proxy):** Reject excess traffic
   (`429 Too Many Requests`) *before* CPU/memory-heavy authentication runs.
3. **Authentication (verify, do not reject):** Validate credentials/tokens and
   attach `subject`, `scopes`, and `actor` to request context. Leave `subject`
   unset on failure so failed attempts flow into audit logging.
4. **Audit logging (start + end):** Log before authorization so denied requests
   and crash-inducing payloads leave a durable correlated record (`auditId`).
5. **Authorization (fail fast):** Enforce `401 Unauthorized` (unauthenticated)
   and `403 Forbidden` (unauthorized) centrally and at the data layer.
6. **Always-run post-hook (`finally`):** Apply `Content-Type`, security headers,
   and audit-end events on *both* success and exception responses.

## STRIDE Threat-to-Control Map

For each new endpoint, trace every data flow crossing a trust boundary (Ch. 1, Ch. 3):

| STRIDE Threat | Primary API Defenses |
|---|---|
| **S**poofing | TLS + strong authentication (Argon2id/scrypt, CSPRNG/HMAC/signed tokens, mTLS), verify claimed body IDs against `subject` |
| **T**ampering | TLS in transit, authenticated tokens (HMAC/JWS/AEAD/PASETO), prepared SQL statements, strict schema allowlists |
| **R**epudiation | Start/end audit logs (`auditId`) before authz, durable store, separation of duties, delegation (`act`) over impersonation |
| **I**nformation disclosure | TLS, `Cache-Control: no-store`, generic error messages, hashed/opaque tokens, object-level authz + DB RLS |
| **D**enial of service | Edge + per-server rate limiting (`429` + `Retry-After`), bounded payloads, ReDoS-safe regexes, fast auth rejection |
| **E**levation of privilege | POLA DB users, object-level authz at data layer, non-escalation on grant APIs, least-privilege scopes/capabilities |

## Pre-Flight Security Checklist

Run before shipping any new or modified endpoint:

- [ ] **STRIDE threat model (Ch. 1):** Diagram components, trust boundaries,
  and data flows; mitigate **S**poofing, **T**ampering, **R**epudiation,
  **I**nformation disclosure, **D**enial of service, **E**levation of privilege.
- [ ] **Strict input schema:** Enforce exact `Content-Type: application/json`,
  bounded payload sizes, allowlists, ReDoS-safe regexes, and safe DTO parsing.
- [ ] **Parameterized data access:** Use prepared statements on every query and
  a least-privilege DB role (no DDL, separate read/write roles where practical).
- [ ] **Hardened responses & errors:** Set `X-Content-Type-Options: nosniff`,
  `Cache-Control: no-store`, `Strict-Transport-Security`, `X-Frame-Options`,
  minimal `CSP`, and `X-XSS-Protection: 0`; never echo input or stack traces.
- [ ] **Credential & token hygiene:** Hash passwords with Argon2id/scrypt; use
  `>= 128`-bit CSPRNG tokens, SHA-256/HMAC DB storage, and constant-time checks.
- [ ] **Browser & cross-origin safety:** Guard cookie sessions with `HttpOnly`,
  `Secure`, `SameSite`, fixation rotation, and CSRF tokens; use exact-match CORS
  allowlists with `Vary: Origin`.
- [ ] **Strict JWT & OAuth2/OIDC:** Pin expected algorithms via server key
  metadata, validate `iss`/`aud`/`exp`/`nbf`, require Auth Code + PKCE (`S256`),
  and never accept OIDC ID tokens as third-party API access tokens.
- [ ] **Object-level authorization (BOLA/IDOR):** Enforce tenant/owner/object
  permissions in the data query — never rely solely on route authentication.
- [ ] **SSRF guard on outbound URLs:** Allow only `http:`/`https:`, verify *all*
  resolved IPs are public, disable auto-redirects, and re-check every hop.
- [ ] **Rate limits & redacted audit logs:** Apply edge + server rate limits;
  log actor/action/outcome without secrets, tokens, passwords, or raw PII.

## Banned Antipatterns -> Exact Fixes

| Banned Antipattern | Risk | Exact Fix |
|---|---|---|
| SQL string concatenation | SQL injection | Parameterized queries + least-privilege DB user |
| Echoing arbitrary `Origin` + `Allow-Credentials: true` | Cross-origin data theft | Exact match against trusted origin allowlist + `Vary: Origin` |
| Trusting JWT `alg`, `jwk`, or `jku` headers | `alg: none`, RS256->HS256 confusion, SSRF | Key-driven algorithm allowlist + trusted server JWKS (`kid` only) |
| Sensitive claims/PII in signed-only JWT (JWS) | Client/log disclosure | Store opaque DB/hybrid token or encrypt (JWE/PASETO) |
| OAuth2 Implicit / ROPC flows | Token leak / password exposure | Authorization Code + PKCE (`S256`) + `state` + `nonce` |
| Using OIDC ID token as API access token | Unscoped confused-audience access | Require scoped OAuth2 access token; check `aud`/`scope` |
| Route-only authz or trusting body `owner`/`userId` | BOLA / IDOR / spoofing | Scope DB query by authenticated `subject` + tenant/object ACL |
| Auto-following redirects on user-supplied URLs | SSRF to internal/metadata IPs | Check all DNS IPs, `redirect: "manual"`, re-validate each hop |
| Distinct "user not found" vs "bad password" errors | Account enumeration / oracle | Uniform `401` + dummy password hash verification |
| Trusting unstripped `ssl-client-*` / `XFCC` headers | mTLS auth bypass | Strip at ingress/mesh; require `ssl-client-verify === "SUCCESS"` |

## Quick Architecture Decision Matrix

| Decision | Default Choice | When to Switch |
|---|---|---|
| Same-site browser auth | Server session cookie (`__Host-`, `HttpOnly`, `Secure`, `SameSite`) + hash double-submit CSRF | Cross-origin SPA -> Bearer token + strict CSP/XSS hygiene |
| Token backend | Opaque `>= 128`-bit token (SHA-256 + HMAC in DB/Redis) or **Hybrid JWT + DB `jti` allowlist** | Pure stateless short-lived JWT only inside trusted service boundary |
| Self-contained format | **PASETO** (new internal systems) or strictly pinned **JWS/JWE** (interoperability) | **Macaroons** when clients need offline permission attenuation |
| Cross-boundary OAuth2 | Opaque access token + RFC 7662 introspection (or Phantom Token at gateway) | Local JWKS JWT only with short TTL + refresh rotation |
| Authorization model | Scoped **RBAC** + object-level DB checks (plus RLS) | Add **ABAC** for dynamic context; **ReBAC/Capabilities** for per-object sharing |

## Deep-Dive References

Load the specific reference for implementation rules and copy-paste patterns:

- **Input validation, SQLi, XSS, headers, CORS, SSRF, and error hygiene:**
  [references/input-validation-and-hardening.md](references/input-validation-and-hardening.md)
- **Passwords, sessions, CSRF, HMAC/JWT/PASETO tokens, OAuth 2.0, OIDC, and PoP:**
  [references/tokens-sessions-and-oauth.md](references/tokens-sessions-and-oauth.md)
- **Object-level authz (BOLA/IDOR), RBAC/ABAC/ReBAC, capabilities/macaroons, rate limiting, audit logging, and microservice mTLS:**
  [references/authorization-and-service-auth.md](references/authorization-and-service-auth.md)
