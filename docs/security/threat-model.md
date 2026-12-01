# ShorbornoAI — Initial Threat Model

**Status:** Initial design-time model; requires review against implemented flows.  
**Method:** STRIDE-oriented threat identification.

## Assets to protect

- User identity, sessions and credentials
- Tenant data, conversations, documents and learning records
- Provider API keys and other secrets
- Model prompts, outputs, retrieval indexes and datasets
- Tool permissions and code execution environments
- Billing records and subscription state
- Audit records, signing keys and release artifacts
- Availability and integrity of platform services

## Security objectives

Confidentiality, integrity, availability, tenant isolation, user privacy, accountability, supply-chain integrity and safe execution of untrusted content.

## Adversaries and failure sources

- Anonymous internet attackers
- Malicious or compromised authenticated users
- Cross-tenant access attempts
- Malicious documents, prompts, code and tool arguments
- Compromised third-party providers or dependencies
- Insider misuse or compromised administrator credentials
- Accidental misconfiguration and operational failure

## Threat register

| ID | STRIDE category | Threat scenario | Required controls | Verification evidence |
|---|---|---|---|---|
| T-01 | Spoofing | Stolen or forged session/token impersonates a user | Strong authentication, secure cookies, rotation/revocation, session expiry, MFA for privileged roles | Auth/session tests and security review |
| T-02 | Tampering | Client modifies role, tenant ID, price or model policy | Server-side authorization; derive tenant and role from trusted identity context; validate schemas | Negative authorization and tampering tests |
| T-03 | Repudiation | Privileged or sensitive action cannot be attributed | Tamper-resistant audit events, actor/resource/action/time/correlation ID | Audit completeness tests |
| T-04 | Information disclosure | Cross-tenant query or object reference exposes data | Tenant scoping at resource owner, database controls, object-level authorization | Cross-tenant isolation tests |
| T-05 | Denial of service | Chat, uploads, inference or tools exhaust resources | Per-user/tenant quotas, size limits, concurrency caps, timeouts, circuit breakers | Load and abuse tests |
| T-06 | Elevation of privilege | User or tool obtains admin/service authority | Least privilege, scoped workload identity, policy checks at each service | Privilege-boundary tests |
| T-07 | Prompt injection | Untrusted content manipulates model/tool behavior | Treat retrieved content as data, tool allowlists, least-privilege tool scopes, confirmation for consequential actions | Adversarial prompt-injection suite |
| T-08 | Unsafe execution | User code escapes worker or accesses host/secrets | Ephemeral isolated workers, no host mounts by default, resource/network limits, syscall/container hardening | Sandbox escape and isolation tests |
| T-09 | Secret exposure | Provider credentials leak through browser, logs or repository | Server-side secret manager, secret scanning, redaction, key rotation | Secret scanning and runtime inspection |
| T-10 | Supply-chain compromise | Malicious dependency or build artifact enters release | Lockfiles, dependency review, SBOM, provenance, signed artifacts, pinned actions/images | CI attestation and dependency reports |
| T-11 | API abuse | Replay, brute force or excessive automated requests | Rate limits, idempotency keys, abuse detection, request validation | API security and load tests |
| T-12 | Data loss | Faulty migration, deletion or ransomware destroys records | Tested backups, point-in-time recovery where available, restore drills, migration rollback plan | Restore-test report |
| T-13 | Privacy leakage | Sensitive content sent to external model without authorization | Data classification, provider allowlist, minimization, consent/policy checks, retention controls | Data-flow review and provider tests |
| T-14 | Browser compromise | XSS or malicious extension reads active user data | Output encoding, CSP, Trusted Types where feasible, dependency hygiene, secure session design | DAST and browser security tests |
| T-15 | Admin compromise | Privileged account changes policy or exports tenant data | MFA, just-in-time privilege, dual control for high-impact actions, alerting | Admin workflow tests and audit review |

## Mandatory control requirements

### Identity and access
- Deny by default; enforce authorization on every protected resource.
- Separate user, tenant-admin, platform-admin and workload identities.
- Require MFA or equivalent strong controls for privileged access.
- Use short-lived credentials and revocation/rotation procedures.

### Browser and API
- TLS for all network traffic.
- Secure, HttpOnly and appropriate SameSite cookie settings for browser sessions.
- CSRF protection where cookie-based authentication is used.
- Strict CORS allowlists; never use wildcard origins with credentials.
- Validate input and encode output.
- Apply request size, timeout and rate limits.
- Do not trust client-supplied tenant IDs or role claims.

### AI and tool use
- Treat prompts, retrieved documents, model output and tool arguments as untrusted.
- Separate instruction channels from retrieved content.
- Enforce tool authorization outside the model.
- Validate tool arguments against schemas and allowlists.
- Require human confirmation for high-impact or irreversible actions.
- Do not expose secrets in prompts, model context or logs.

### Execution isolation
- Run untrusted code outside the API process.
- Use ephemeral workers with bounded CPU, memory, disk, wall time and network access.
- Deny access to host credentials, metadata endpoints and internal control planes by default.
- Destroy worker state after execution.

### Data and operations
- Classify data and define retention/deletion/export behavior.
- Encrypt sensitive data at rest using managed keys.
- Redact secrets and personal data from logs.
- Maintain incident response, backup and restore procedures.
- Record security-relevant administrative and data-access events.

## Risk scoring

Do not assign numeric risk scores until likelihood, impact scales and organizational risk appetite are approved. Until then, track each item as Open, Mitigated, Accepted or Not Applicable, with an owner and evidence.

## Review gates

1. Review this model against actual repository and deployment diagrams.
2. Add data classification, abuse cases and jurisdictional requirements.
3. Assign control owners and test cases.
4. Reassess after material architecture, provider or tool changes.
