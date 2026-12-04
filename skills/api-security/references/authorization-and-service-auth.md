# Authorization, Rate Limiting, Audit Logging & Service-to-Service Auth

Operational controls grounded in *API Security in Action* (Ch. 3, Ch. 5, Ch. 8–11).

## 1. Object-Level Authorization (BOLA / IDOR) & Non-Escalation (Ch. 3, Ch. 8)

Route middleware confirming "user is logged in" or "user has role `member`" does
not stop Broken Object Level Authorization (BOLA/IDOR). Enforce ownership,
tenant, and object ACL checks at the **data layer** on every read and mutation.

- **Scope every query to the authenticated principal + tenant/domain:** Join the
  object table against the tenant/object membership or ACL table inside SQL.
- **Never trust claimed identity fields in payloads:** Ignore or assert exact
  match between `request.subject` and any `owner`, `author`, or `tenantId` field.
- **Scope roles to a security domain (realm):** Key role assignments by
  `(tenant_id, user_id)` or `(space_id, user_id)` so an `owner` in one space has
  zero privileges in another.
- **Layer PostgreSQL Row-Level Security (RLS) (Ch. 5):** Enforce tenant/user
  row filters inside the DB engine so even an application bug or SQLi cannot read
  another tenant's rows.
- **Prevent privilege escalation on grant APIs (Ch. 3):** A user adding members
  or delegating rights must never grant permissions or roles exceeding their own
  (or restrict grant endpoints to full-privilege owners).
- **Status code discipline:** Return `401 Unauthorized` (+ `WWW-Authenticate`)
  when unauthenticated; `403 Forbidden` when authenticated but unauthorized (or
  `404 Not Found` when hiding cross-tenant resource existence).

```sql
-- Object-level RBAC query scoped by resource + authenticated principal (Ch. 8)
SELECT m.message_id, m.author_id, m.body, m.created_at
FROM messages m
JOIN user_roles ur ON ur.space_id = m.space_id
JOIN role_permissions rp ON rp.role_id = ur.role_id
WHERE m.space_id = $1
  AND m.message_id = $2
  AND ur.user_id = $3
  AND rp.perms LIKE '%r%';
```

```ts
// Data-layer object authorization wrapper (fails closed on missing permission)
export async function deleteMessage(
  db: DbPool, subject: string, spaceId: number, messageId: number,
) {
  const result = await db.query(
    `DELETE FROM messages m
     USING user_roles ur
     JOIN role_permissions rp ON rp.role_id = ur.role_id
     WHERE m.space_id = $1 AND m.message_id = $2
       AND ur.space_id = m.space_id AND ur.user_id = $3
       AND position('d' in rp.perms) > 0
     RETURNING m.message_id`,
    [spaceId, messageId, subject],
  );
  if (result.rowCount === 0) throw new HttpError(403, "forbidden");
}
```

## 2. Authorization Models: RBAC, ABAC, ReBAC & Capabilities (Ch. 8, Ch. 9)

| Model | Mechanism | Strengths | Risks & Guardrails |
|---|---|---|---|
| **IBAC / Groups** | Direct user/group ACLs | Simple for small apps | Privilege accumulation when users change jobs; central LDAP groups mismatch API granularity; look up groups during authn (use parameterized LDAP filters / virtual `isMemberOf`) |
| **RBAC** | Permissions -> Roles -> Users (domain-scoped) | Auditable; supports separation of duties and session role activation | Static — cannot express dynamic runtime context; resolve roles+perms in one DB join in a pre-filter |
| **ABAC** | Policy rules over subject, resource, action, environment | Handles dynamic context (active call, shift hours, IP, risk score) | Rule complexity causes silent bypasses on schema drift; layer over RBAC, version-control policies, write automated negative tests |
| **ReBAC** | Resource-user relationship graph (owner, editor, parent folder) | Natural for nested multi-tenant sharing & object hierarchies | Graph traversal latency; cache carefully with consistent invalidation on revoke |
| **Capabilities / Macaroons** | Unforgeable token binding resource URI + exact rights | Maximum POLA; eliminates confused deputy & ambient authority | Harder global audit/revocation; combine with short TTLs or identity cookie for audit |

- **ABAC combining rule (Ch. 8):** Default to **deny with deny-overrides** when
  ABAC is the sole policy engine. When layering ABAC *on top of* RBAC purely to
  add extra restrictions, default-permit with deny-overrides is simpler while
  RBAC continues to enforce baseline denial.

### Capability URIs & Macaroon Attenuation (Ch. 9)

- **Capability URIs:** Embed a high-entropy token binding exact resource path +
  permissions. Verify `token.path === req.path` before granting rights. Returned
  HATEOAS links must never grant more permissions than the caller's capability.
  Place browser capability tokens in the URI **fragment** (`#`) to keep them out
  of server logs and `Referer` headers — and explicitly include an empty `#` on
  HTTP redirects so browsers do not forward fragments across redirects.
- **Macaroons:** HMAC-chained tokens where any holder can append restricting
  **caveats** offline (e.g., `time < ...`, `method = GET`) without knowing the
  root key — ideal for contextual attenuation before sending a token downstream.
  **Invariant:** Caveats may *only* narrow authority; never grant permissions
  from a caveat claim. Always verify the final chained HMAC tag in constant time
  before evaluating caveats.

```ts
import crypto from "node:crypto";

export interface Macaroon { id: string; caveats: string[]; sig: string; }

export function attenuateMacaroon(m: Macaroon, caveat: string): Macaroon {
  const prevTag = Buffer.from(m.sig, "base64url");
  const nextSig = crypto.createHmac("sha256", prevTag).update(caveat).digest("base64url");
  return { id: m.id, caveats: [...m.caveats, caveat], sig: nextSig };
}

export function verifyMacaroon(
  m: Macaroon, rootKey: Buffer, checkCaveat: (c: string) => boolean,
): boolean {
  let tag = crypto.createHmac("sha256", rootKey).update(m.id).digest();
  for (const caveat of m.caveats) {
    tag = crypto.createHmac("sha256", tag).update(caveat).digest();
  }
  const supplied = Buffer.from(m.sig, "base64url");
  if (supplied.length !== tag.length) return false;
  if (!crypto.timingSafeEqual(supplied, tag)) return false;
  return m.caveats.every(checkCaveat); // fail closed if any caveat is unknown or false
}
```

## 3. Rate Limiting & Tamper-Resistant Audit Logging (Ch. 3, Ch. 10)

- **Layered rate limiting:** Enforce quotas at both the reverse proxy / ingress
  (shedding load early) *and* inside each API instance (defense in depth, capped
  below per-instance capacity). Run rate limiting **first**, before password
  hashing or token verification. Return `429 Too Many Requests` with
  `Retry-After`, and charge higher permit weights to expensive routes (login,
  token mint, search).
- **Start/end audit logging:** Record a start entry *after* authentication and
  *before* authorization (capturing denied probes and crash-inducing payloads),
  and an end entry in a `finally` hook linked by a unique `auditId`.
- **Audit store integrity & redaction:** Write to durable storage with **no
  foreign keys** to mutable domain tables (audit events must succeed even for
  non-existent IDs). Enforce separation of duties so system admins cannot alter
  audit logs. Log `auditId`, timestamp, `subject`, `actor` (`act`), method, path,
  target resource ID, and HTTP status — **never** log passwords, `Authorization`
  headers, cookies, tokens, private keys, or unnecessary PII.

## 4. Microservice & Service-to-Service Security (Ch. 10, Ch. 11)

- **Zero trust + defense in depth:** Authenticate every internal service call;
  cluster network policies (Calico/Cilium allowlists) and service-mesh policies
  limit lateral movement but **never replace** API-level authorization.
- **Container & secret hygiene:** Use multistage builds with minimal/distroless
  images, run as non-root with an unused UID, set `readOnlyRootFilesystem: true`,
  `allowPrivilegeEscalation: false`, and `capabilities.drop: ["ALL"]`. Never
  embed keys in images or commit K8s `Secret` YAML (Base64 is not encryption;
  avoid unauthenticated `aescbc` etcd encryption). Use a KMS/secrets manager
  with envelope encryption and short-lived injected credentials.
- **Service authentication:** Prefer **mTLS** (session-bound `CertificateVerify`
  prevents replay; SPIFFE URI SANs identify workloads via dedicated per-service
  Kubernetes ServiceAccounts) or short-lived asymmetric **JWT bearer assertions**
  (`iss`, `sub`, `aud`, `exp <= 60s`, `jti` replay cache, JWKS rotation with
  public keys only via `toPublicJWKSet()`). Avoid long-lived static API keys and
  disable password login on service accounts. Clearly distinguish service tokens
  from end-user tokens to block cross-impersonation.
- **Guard proxy-forwarded mTLS headers:** Test that ingress/mesh strips external
  `ssl-client-verify`, `ssl-client-cert`, and `X-Forwarded-Client-Cert` headers.
  Backends must verify `ssl-client-verify === "SUCCESS"` and parse SANs from the
  certificate (not just Subject DN).
- **Prevent microservice confused deputy (Ch. 11):**
  - **Phantom Token pattern:** Gateway validates external opaque access tokens
    via introspection and replaces them internally with short-lived, scope- and
    audience-narrowed signed JWTs.
  - **OAuth 2.0 Token Exchange (RFC 8693):** Prefer **delegation** (`sub` = user,
    `act` = acting service) over impersonation so audit trails remain intact.
    Authorize using `sub` plus only the outermost `act` claim; treat deeper
    nested `act` entries as audit metadata only.
