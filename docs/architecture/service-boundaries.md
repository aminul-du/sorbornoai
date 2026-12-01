# ShorbornoAI — Logical Service Boundaries

**Status:** Proposed logical boundaries; not a deployment mandate.

## Boundary principles

- Start with a modular monolith or a small number of deployable units where that reduces operational complexity.
- Split a module into an independently deployed service only when independent scaling, isolation, release cadence, ownership or availability requirements justify the cost.
- Keep contracts explicit and versioned.
- Avoid shared database writes across service boundaries; each data owner controls its schema and migrations.
- Rust is preferred for core platform services; Python is used where its AI/ML ecosystem materially improves integration.
- Browser code is untrusted and cannot enforce server-side authorization.

## Proposed boundaries

| Capability | Responsibility | Initial implementation direction | Data ownership / notes |
|---|---|---|---|
| Web application | User experience, navigation, accessible UI | TypeScript | No privileged secrets; uses public API contracts |
| API gateway | Routing, authentication handoff, policy, quotas | Rust | No business-data ownership |
| Identity | Authentication, sessions, authorization, tenant membership | Rust | Identity and access records |
| AI Chat | Conversation lifecycle and orchestration | Rust + Python integration | Conversation metadata and policy-governed content |
| AI Tutor | Learning workflows and tutor sessions | Rust + Python | Learning sessions and progress |
| AI Voice | Audio session orchestration and speech integration | Rust + Python | Audio retention must be explicitly governed |
| AI Image | Image-generation request orchestration | Rust + Python | Asset metadata and access control |
| AI Writing | Writing workflows and document assistance | Rust | User-owned documents remain tenant-scoped |
| AI Coding | Code assistance and controlled execution | Rust + isolated workers | Untrusted code must never run in API process |
| AI Learning | Learning content, assessment and progress | Rust + Python | Content provenance and progress records |
| AI Workspace | Documents, projects and collaboration | Rust | Workspace data and sharing policy |
| Model orchestrator | Provider/model selection, fallback and evaluation hooks | Python initially | Provider credentials remain server-side |
| Observability | Metrics, logs, traces and alert routing | OpenTelemetry-compatible | Minimize sensitive payloads |

## Cross-cutting platform capabilities

- Billing and subscription
- Audit and security event pipeline
- Notification delivery
- File/object storage abstraction
- Search and retrieval abstraction
- Background job processing
- Feature flags and configuration
- Policy and consent management

These may initially be modules within a deployable unit rather than separate microservices.

## Contract rules

1. Public and internal interfaces use documented schemas.
2. API changes are additive by default.
3. Breaking changes require a new version or a documented migration window.
4. Services authenticate workloads using short-lived workload identity where supported.
5. Authorization is checked by the resource-owning service, not only the gateway.
6. Cross-service calls have explicit timeouts, bounded retries and idempotency rules.
7. Events carry schema versions and stable event identifiers.
8. No service may depend on another service's private database tables.

## Deployment evolution

**Stage 1:** Modular application with clear internal packages and contracts.  
**Stage 2:** Extract high-load or high-risk workloads (for example, sandbox execution) into isolated deployables.  
**Stage 3:** Extract additional services only when measured operational evidence supports it.

## Exit criteria

Each proposed service needs an owner, API contract, data boundary, security model, health/readiness behavior, telemetry, deployment unit and rollback strategy before independent production deployment.
