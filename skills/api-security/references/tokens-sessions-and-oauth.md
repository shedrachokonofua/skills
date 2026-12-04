# Authentication, Sessions, Tokens, JWTs & OAuth 2.0 / OIDC

Operational controls grounded in *API Security in Action* (Ch. 3–7, Ch. 9, Ch. 11).

## 1. Password Storage & Constant-Time Comparison (Ch. 3, Ch. 4)

- **Use memory-hard hashing:** Hash passwords with **Argon2id** or **scrypt**
  (bcrypt only for legacy interoperability; never plain SHA-256/MD5). Tune cost
  parameters to ~100 ms per hash to slow offline cracking from billions/sec to
  thousands/sec (NIST SP 800-63B). Store the unique per-password CSPRNG salt and
  cost parameters encoded inside the hash string so parameters can evolve safely.
- **Avoid HTTP Basic on user-facing APIs:** Submitting passwords on every call
  multiplies exposure across services, caps throughput (~10 logins/sec/core at
  100 ms), and lacks clean browser logout. Exchange credentials once at login
  for a short-lived token. Never use HTTP Digest (MD5 + weak stored secrets).
- **Constant-time equality:** Always compare secret tokens, HMAC tags, CSRF
  hashes, and certificate thumbprints with `crypto.timingSafeEqual` (Node) or
  `MessageDigest.isEqual` (Java) after checking lengths match.

## 2. Session Cookies, Fixation & CSRF Defense (Ch. 4, Ch. 5)

Server-side session cookies are a benign REST statelessness trade-off for
same-site browser clients because browsers enforce transport and domain rules.

- **Prevent session fixation:** On every login, explicitly invalidate any
  existing pre-auth session before issuing a fresh CSPRNG session ID. Disable
  URL-rewritten session IDs (`;JSESSIONID=...`).
- **Mandatory cookie attributes:**
  ```http
  Set-Cookie: __Host-sid=<opaque-token>; Path=/; Secure; HttpOnly; SameSite=Strict
  ```
  - `HttpOnly`: blocks JS reads (mitigates token theft, though not XSS proxying).
  - `Secure`: transmits only over TLS.
  - Host-only (omit `Domain`) + `__Host-` prefix: stops subdomain cookie overwrite.
  - Omit `Max-Age`/`Expires` for browser-session cookies, AND enforce server-side
    idle + absolute timeouts (browsers restore tabs across restarts).
- **CSRF defense in depth:** Never mutate state on `GET`/`HEAD`. Pair `SameSite`
  with **hash-based double-submit cookies** (SameSite treats all subdomains of
  the same eTLD+1 as same-site, so a compromised subdomain bypasses it):
  1. Derive `csrfToken = SHA-256(sessionId)` (fast hash is safe on high-entropy IDs).
  2. Expose `csrfToken` to same-origin JS and require it in `X-CSRF-Token` on
     every state-changing request (`POST`/`PUT`/`PATCH`/`DELETE`), including logout.
  3. Recompute `SHA-256(sessionCookie)` on the server and verify with `timingSafeEqual`.
- **Secure logout:** Expose `DELETE /sessions`, read the token/CSRF proof from
  headers (never from the URL path/query where logs and history leak it), revoke
  server-side state, and expire the cookie.
- **Cookies vs Web Storage:** `localStorage`/`sessionStorage` avoid CSRF and
  cross-origin SameSite friction, but any XSS can read or proxy them. Eliminating
  XSS and enforcing strict CSP in the UI remain non-negotiable for both models.

## 3. Opaque Token Storage & Token Format Selection (Ch. 5, Ch. 6, Ch. 9)

- **CSPRNG entropy:** Generate token IDs from the OS CSPRNG (`crypto.randomBytes`,
  `SecureRandom`, `/dev/urandom` — never `/dev/random` or DB sequences) with at
  least **128 bits** of entropy (160+ bits for high-volume long-lived tokens).
- **Harden the token database (Ch. 5):** A token DB breach compromises *every*
  logged-in user. Isolate the DB over TLS, index `expiry` for cleanup, and apply:
  1. **SHA-256 token hashing:** Return raw `tokenId` to client; store only
     `SHA-256(tokenId)` in the DB (blocks token theft on read-only SQLi/dump).
  2. **HMAC authentication tag:** Compute `tag = HMAC-SHA256(kmsKey, tokenId)`
     and return `<tokenId>.<tag>`. Verify `tag` in constant time *before* any DB
     lookup (blocks write-access forgery and DB timing side channels). Keep the
     HMAC key in an external KMS/keystore — never in source code or the same DB.

```ts
import crypto from "node:crypto";

export function mintHmacOpaqueToken(hmacKey: Buffer) {
  const tokenId = crypto.randomBytes(20).toString("base64url"); // 160 bits
  const tag = crypto.createHmac("sha256", hmacKey).update(tokenId).digest("base64url");
  const dbHash = crypto.createHash("sha256").update(tokenId).digest("hex");
  return { clientToken: `${tokenId}.${tag}`, dbHash };
}

export function parseAndVerifyOpaqueToken(clientToken: string, hmacKey: Buffer): string | null {
  const parts = clientToken.split(".");
  if (parts.length !== 2) return null;
  const [tokenId, suppliedTag] = parts;
  const expected = crypto.createHmac("sha256", hmacKey).update(tokenId).digest();
  const actual = Buffer.from(suppliedTag, "base64url");
  if (actual.length !== expected.length) return null;
  if (!crypto.timingSafeEqual(actual, expected)) return null; // reject before DB lookup
  return crypto.createHash("sha256").update(tokenId).digest("hex");
}
```

| Token Format | Best Use Case | Revocation & Trade-Offs |
|---|---|---|
| **Opaque DB + HMAC** | External clients, sensitive APIs | Instant revocation; zero client data leakage; requires Redis/DB lookup |
| **Hybrid JWT + DB `jti`** | Madden's Ch. 6 default for sensitive scale | Static claims in JWT; volatile state (idle timeout, revoke) in DB allowlist checked on privileged ops |
| **Stateless Signed JWT (JWS)** | Short-lived internal service hops | Hard to revoke (blocklists scale poorly); **payload is unencrypted** — never embed secrets or PII |
| **Encrypted JWT (JWE)** | Cross-team confidential claims | Symmetric direct: prefer `CBC+HMAC` over `GCM` (GCM nonce reuse is catastrophic). Asymmetric: **sign-then-encrypt** nested JOSE (EdDSA/ES256 + ECDH-ES, separate keys; ban `RSA1_5`). Keep compression disabled |
| **PASETO** | New self-contained token designs | Version-pinned cipher suites (v1/v2/v4) eliminate JOSE algorithm-flexibility vulnerabilities |
| **Macaroons** | Delegatable, attenuatable capabilities | HMAC-chained caveats allow clients to restrict scope offline without secret keys |

## 4. JWT Pitfalls & Strict Verification (Ch. 6, Ch. 7)

JOSE's flexibility is its primary security weakness: trusting unauthenticated
header fields lets attackers dictate how validation runs.

- **Ban `alg: none` & RS256->HS256 key confusion:** Never read `alg` from the
  token to pick the verification algorithm or feed an RSA public key into an
  HMAC verifier. Use **key-driven cryptographic agility**: bind each server-side
  key/JWKS entry to one explicit algorithm (`EdDSA`, `ES256`, or `HS256`) and
  pass a strict `algorithms` allowlist to the verifier.
- **Safe vs unsafe key headers:** Only `kid` (server-side lookup) is safe. Reject
  or ignore `jwk` (attacker supplies key), `jku` (key injection + SSRF), and
  `x5c`/`x5u` (complex X.509 parsing surface).
- **Validate mandatory claims:** Verify `iss` (exact trusted issuer), `aud`
  (contains this API's identifier — blocks cross-API replay & reflection), `exp`
  (with bounded clock skew), `nbf`, and `jti` (replay/revocation lookup).
- **Never paste production JWTs into web debuggers** — they are live bearer credentials.

```ts
import { createRemoteJWKSet, jwtVerify } from "jose";

const jwks = createRemoteJWKSet(new URL(config.jwksEndpoint)); // HTTPS trusted AS

export async function verifyApiJwt(token: string, expectedIssuer: string, apiAudience: string) {
  const { payload, protectedHeader } = await jwtVerify(token, jwks, {
    algorithms: ["EdDSA", "ES256"], // explicit allowlist — blocks alg:none & HS256 confusion
    issuer: expectedIssuer,
    audience: apiAudience,
    clockTolerance: 30,
  });
  if ("jwk" in protectedHeader || "jku" in protectedHeader) {
    throw new HttpError(401, "invalid token header");
  }
  return payload;
}
```

## 5. OAuth 2.0 & OpenID Connect Rules (Ch. 7, Ch. 11)

- **Grant types:**
  - Use **Authorization Code + PKCE (`S256`)** for *all* user-facing clients
    (confidential web apps, SPAs, mobile, desktop). Never use PKCE `plain`.
  - Use **Client Credentials** for service-to-service calls without a user.
  - **Ban Implicit** (exposes access tokens in URI fragments/history) and
    **ROPC** (exposes user passwords directly to clients, defeating OAuth).
- **Redirect & CSRF/Replay hardening:**
  - Pre-register exact redirect URIs (prevents open redirects). Native apps must
    use the system browser (RFC 8252) with claimed HTTPS App/Universal Links
    (or `127.0.0.1` loopback for desktop), never embedded webviews.
  - Generate and verify a per-request random `state` parameter to block Login
    CSRF; include and verify an OIDC `nonce` in ID tokens to block replay.
  - Enforce single-use, short-lived authorization codes (replay revokes issued tokens).
- **ID Token vs Access Token (Ch. 7):** *"ID tokens are like usernames; access
  tokens are like passwords."*
  - **Never** treat an OAuth2 access token as proof of user authentication to a client.
  - **Never** accept an OIDC ID token to authorize third-party API calls (unscoped,
    `aud` identifies the client). If an API inspects an ID token for freshness
    (`auth_time`, `acr`, `amr`), require it *alongside* a valid access token and
    verify signature, `iss`, `aud`/`azp`, and matching `sub`.
- **Scopes & token lifecycle:** Scopes express user-delegated API operations
  (DAC) layered over central permissions (MAC). Check scopes per method+route;
  return `403` with `WWW-Authenticate: Bearer error="insufficient_scope", scope="<req>"`.
  Keep access tokens short-lived, scope tokens per API (avoid cross-API reuse),
  and rotate single-use refresh tokens (reuse signals theft -> revoke family).
- **Introspection vs local JWKS:** Prefer **opaque tokens + RFC 7662 introspection**
  across trust boundaries for timely revocation (validate token syntax against
  `^[\x20-\x7E]{1,1024}$` and URL-encode form body + Basic auth credentials;
  require `active === true`). Prefer short-lived signed JWTs with JWKS inside a
  single trust boundary.
- **Sender-constrained (Proof-of-Possession) tokens (Ch. 11):** Upgrade high-value
  APIs beyond bearer tokens so theft alone is useless:
  - **mTLS certificate-bound tokens (RFC 8705):** Compare the SHA-256 thumbprint
    of the TLS client cert against `cnf["x5t#S256"]` in constant time (no full
    CA chain validation needed for PoP binding; reject any unrecognized `cnf` key).
  - **DPoP (RFC 9449):** Use key-bound DPoP proofs for browser/public clients
    where client certificates and PKI are impractical.
