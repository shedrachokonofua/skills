# Input Validation, Output Hygiene, CORS, SSRF & Hardening

Operational controls grounded in *API Security in Action* (Ch. 2, Ch. 3, Ch. 5, Ch. 10).

## 1. Strict Input Validation & Safe Parsing (Ch. 2)

- **Allowlist over blocklist:** Define exact acceptable types, formats, enums, and
  character classes; reject everything else (`400 Bad Request`). Blocklists fail
  against encoding tricks and unanticipated variants.
- **Bound every input:** Cap HTTP body size at the proxy and server, enforce
  min/max string lengths and numeric bounds, and validate binary length prefixes
  before allocating memory (prevents DoS exhaustion).
- **Avoid ReDoS:** Design regular expressions so every input has a *single*
  matching path. Ban nested quantifiers or overlapping alternations like
  `^(a|aa)+$`. When unsure, prefer explicit length + character-class checks.
- **Safe deserialization:** Never deserialize untrusted payloads into arbitrary
  classes or polymorphic object graphs (RCE via constructor/gadget execution).
  Use strict schema validators (e.g., Zod, JSON Schema with `additionalProperties: false`)
  over plain data objects. If XML is unavoidable, disable DTDs and external entities.
- **Prevent header & log injection:** Strip or reject `\r` and `\n` (and control
  characters) in any user input before writing it to HTTP headers or log lines.

## 2. Injection Prevention & Least-Authority Data Access (Ch. 2, Ch. 5)

- **Always use prepared statements / parameterized queries:** Escaping and input
  validation are incomplete defenses; placeholders keep data separate from code
  across SQL, LDAP, NoSQL, and OS/HTTP sub-calls. Verify ORMs parameterize raw
  fragments and dynamic `ORDER BY` / column names (allowlist identifiers explicitly).
- **Apply POLA to database accounts:** Grant the API DB role only the verbs it
  needs per table (`SELECT, INSERT` — never `DROP`, `ALTER`, or superuser).
  Consider CQRS-separated read and write DB accounts to shrink blast radius.

```ts
// Safe schema validation + parameterized SQL (TypeScript)
import { z } from "zod";

const CreateSpaceSchema = z.object({
  name: z.string().trim().min(1).max(255),
}).strict(); // rejects unexpected fields (prevents mass assignment)

export async function createSpace(db: DbPool, subject: string, rawBody: unknown) {
  const parsed = CreateSpaceSchema.safeParse(rawBody);
  if (!parsed.success) throw new HttpError(400, "invalid request payload");

  return db.query(
    "INSERT INTO spaces (name, owner_id) VALUES ($1, $2) RETURNING space_id, name",
    [parsed.data.name, subject], // owner derived from verified subject, never body
  );
}
```

## 3. Output Hygiene, Strict Content-Type & Security Headers (Ch. 2, Ch. 3)

Even JSON APIs suffer reflected XSS in SPA environments if a browser parses an
error or form response as HTML.

- **Enforce request `Content-Type`:** On endpoints expecting JSON bodies, reject
  requests unless the media type is exactly `application/json` (`415 Unsupported Media Type`).
  HTML forms can only submit `application/x-www-form-urlencoded`,
  `multipart/form-data`, or `text/plain`, so strict JSON checks block form-based XSS/CSRF.
- **Explicit response `Content-Type` with UTF-8:** Set
  `Content-Type: application/json; charset=utf-8` on *every* response, including
  `4xx`/`5xx` errors. Never echo the client's `Accept` header; explicit `utf-8`
  prevents JSON hijacking via alternate charsets (e.g., UTF-16BE).
- **Serialize via libraries:** Always build JSON with a real serializer — never
  string concatenation. Escape HTML contexts in browser UIs via framework defaults
  or a dedicated sanitizer (DOMPurify / OWASP HTML Sanitizer).
- **Apply hardening headers in an always-run `finally` / `afterAfter` hook** so
  exceptions cannot bypass them:

```http
Content-Type: application/json; charset=utf-8
X-Content-Type-Options: nosniff
Cache-Control: no-store
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'; sandbox
X-XSS-Protection: 0
```

- Strip `Server` and `X-Powered-By` banners.
- Set `Cache-Control: no-store` as the global default on authenticated APIs;
  opt in to caching only on explicitly public, non-sensitive endpoints.
- Omit `Strict-Transport-Security` on `localhost` dev servers (it pins HTTPS in
  local browsers until `max-age` expires).
- Reject plain HTTP on API listeners rather than issuing `301`/`302` redirects.

## 4. CORS Hardening (Ch. 5)

- **Exact allowlist matching:** Compare `Origin` by exact string match against a
  configured allowlist before setting `Access-Control-Allow-Origin`. Never reflect
  arbitrary `Origin` headers and never use `*` with `Access-Control-Allow-Credentials: true`.
- **Always emit `Vary: Origin`** whenever `Access-Control-Allow-Origin` varies by
  caller, preventing caches/CDNs from serving one origin's headers to another.
- **Run CORS preflight (`OPTIONS`) before authentication filters** because
  browsers omit credentials on preflight. Return `204 No Content` for allowed
  origins and `403 Forbidden` for unauthorized origins.
- **Credentials vs `SameSite`:** Cross-site `SameSite=Strict`/`Lax` cookies are
  not transmitted even with `Access-Control-Allow-Credentials: true` (same-site
  subdomains are an exception). Prefer Bearer tokens without credentialed CORS
  for cross-site SPAs.

```ts
export function corsMiddleware(allowedOrigins: ReadonlySet<string>) {
  return (req: Req, res: Res, next: Next) => {
    const origin = req.header("origin");
    const allowed = origin !== undefined && allowedOrigins.has(origin);
    if (allowed) {
      res.setHeader("Access-Control-Allow-Origin", origin);
      res.setHeader("Vary", "Origin");
    }
    const isPreflight =
      req.method === "OPTIONS" && req.header("access-control-request-method");
    if (isPreflight) {
      if (!allowed) return res.status(403).end();
      res.setHeader("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE");
      res.setHeader("Access-Control-Allow-Headers", "Content-Type, Authorization");
      res.setHeader("Access-Control-Max-Age", "600");
      return res.status(204).end();
    }
    next();
  };
}
```

## 5. SSRF & DNS Rebinding Prevention (Ch. 10)

Whenever an API makes outbound requests to user-supplied URLs (webhooks, link
previews, imports):

1. **Prefer an explicit host/URL allowlist** whenever the target set is bounded.
2. **Enforce scheme allowlist:** Permit only `https:` (or `http:`/`https:` if
   required); reject `file:`, `gopher:`, `ftp:`, `data:`, and credentials in URLs.
3. **Validate ALL resolved IP addresses:** A hostname can return multiple A/AAAA
   records. Resolve all addresses and reject if *any* falls in loopback
   (`127.0.0.0/8`, `::1`), link-local/cloud metadata (`169.254.0.0/16`, `fe80::/10`),
   private RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), CGNAT
   (`100.64.0.0/10`), IPv6 ULA (`fc00::/7`, including `fd00::/8`), IPv4-mapped
   IPv6 (`::ffff:0:0/96`), multicast, or unspecified (`0.0.0.0`, `::`).
4. **Disable automatic redirects:** Set `redirect: "manual"`, cap hops (e.g., 5),
   and run the exact same scheme + DNS/IP check on every `Location` hop.
5. **Mitigate DNS rebinding:** Pin the validated IP on the outbound socket (or
   route via an egress proxy that enforces IP blocks), validate `Host` headers on
   internal services, and enforce TLS internally so cert hostname checks fail.

```ts
import dns from "node:dns/promises";
import ipaddr from "ipaddr.js";

const BLOCKED_RANGES = new Set([
  "unspecified", "broadcast", "multicast", "linkLocal", "loopback",
  "carrierGradeNat", "private", "uniqueLocal", "reserved",
]);

export async function assertPublicTarget(rawUrl: string): Promise<URL> {
  const url = new URL(rawUrl);
  if (url.protocol !== "https:" && url.protocol !== "http:") {
    throw new HttpError(400, "unsupported URL scheme");
  }
  if (url.username || url.password) {
    throw new HttpError(400, "credentials in URL forbidden");
  }
  const records = await dns.lookup(url.hostname, { all: true, verbatim: true });
  if (records.length === 0) throw new HttpError(400, "unresolvable host");
  for (const { address } of records) {
    const parsed = ipaddr.process(address); // normalizes IPv4-mapped IPv6
    if (BLOCKED_RANGES.has(parsed.range())) {
      throw new HttpError(400, "target resolves to non-public address");
    }
  }
  return url; // connect with redirect: "manual" and re-call on each 3xx hop
}
```

## 6. Error Hygiene (Ch. 2, Ch. 3, Ch. 6)

- **Generic client errors, rich internal logs:** Never return stack traces,
  exception class names, SQL fragments, or raw user input in response bodies.
  Log full diagnostic context server-side keyed by a request/audit ID.
- **Prevent account enumeration:** Return the exact same `401` body and timing
  for unknown usernames and wrong passwords (execute a dummy Argon2id/scrypt
  verification when the user lookup misses).
- **Prevent cryptographic oracles:** Never differentiate padding errors, bad MAC
  tags, and invalid ciphertexts when rejecting tokens — treat all failures as an
  identical unauthenticated result (`401`).
