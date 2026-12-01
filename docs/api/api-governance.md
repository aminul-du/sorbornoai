# ShorbornoAI — API Governance

**Status:** Proposed baseline for public and internal APIs.

## 1. Contract-first requirement

Every API must have a versioned machine-readable contract before implementation. HTTP APIs use OpenAPI 3.x; asynchronous events use a documented schema format and registry policy. The exact supported specification version is pinned in the repository toolchain and validated in CI.

## 2. Required contract metadata

Each operation must define:
- Stable operation ID and summary
- Request and response schemas
- Authentication requirement
- Authorization policy and resource scope
- Tenant isolation behavior
- Success and error responses
- Rate and size limits
- Timeout and retry expectations
- Idempotency behavior where relevant
- Data classification and retention implications
- Deprecation and compatibility notes

## 3. Versioning and compatibility

- Prefer additive, backward-compatible changes.
- Do not silently change field meaning, units, defaults or authorization behavior.
- Breaking changes require a new API version or an explicitly approved migration plan.
- Publish deprecation date, replacement path and sunset date.
- Keep compatibility tests for supported clients.
- Version event schemas independently and reject unknown incompatible major versions.

## 4. Authentication and authorization

- Public APIs use approved user or service authentication.
- Internal service calls use workload identity or another approved service-authentication mechanism.
- Resource-owning services enforce object-level authorization.
- Tenant identity is derived from validated identity context, never trusted from arbitrary request fields.
- Administrative operations require explicit privileged scopes and audit events.

## 5. Error format

Use a consistent machine-readable error envelope with:
- Stable error code
- Safe human-readable message
- Correlation/request ID
- Optional field-level validation details
- Retryability indicator where meaningful

Never return stack traces, secrets, provider raw errors or internal topology to clients.

## 6. Reliability rules

- Every outbound call has a bounded timeout.
- Retries are limited, jittered and used only where safe.
- Mutating operations support idempotency where duplicate execution could cause harm.
- Apply concurrency limits and circuit breakers to external providers.
- Define pagination and maximum page sizes for collection endpoints.
- Define upload size, content type and processing limits.

## 7. Security and privacy

- Validate content type and schema.
- Apply rate limits by identity, tenant and risk.
- Avoid logging request bodies by default.
- Redact tokens, credentials and sensitive fields.
- Apply data minimization before external provider calls.
- Document whether data is persisted, exported or sent to third parties.

## 8. API lifecycle

1. Proposal and owner assignment
2. Contract review
3. Security and privacy review
4. Implementation
5. Contract and integration tests
6. Documentation publication
7. Monitoring and compatibility review
8. Deprecation and retirement

## 9. CI enforcement

CI should validate:
- OpenAPI syntax and style
- Schema consistency
- Breaking-change detection
- Generated SDK compatibility where applicable
- Authentication/authorization test coverage
- Contract tests against implementation
- Security linting and secret scanning

## 10. Required artifacts

Each API domain must maintain its specification, examples, changelog, owner, compatibility policy, threat notes and automated test suite.
