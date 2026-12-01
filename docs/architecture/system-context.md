# ShorbornoAI — System Context

**Status:** Draft for review  
**Baseline:** 1 December 2026  
**Architecture:** Vendor-neutral, browser-first, modular monorepo

## Purpose

Define the platform boundary, external actors, major capabilities and trust relationships. This is a logical architecture; it does not claim that any service has been implemented or deployed.

## Actors

| Actor | Interaction | Trust assumption |
|---|---|---|
| End user | Uses browser/mobile experience, AI modules and workspace | Untrusted client; authenticate and authorize every protected request |
| Administrator | Manages users, policy, modules and operations | Privileged identity; require strong authentication and auditable actions |
| Enterprise customer | Uses tenant-scoped platform capabilities and administration | Tenant boundary must be enforced server-side |
| AI model provider | Receives eligible inference requests | External processor; minimize and classify data before transmission |
| External tool provider | Supplies optional integrations/actions | External dependency; explicit scopes, allowlists and approval gates |
| Platform operator | Operates infrastructure and responds to incidents | Privileged operational access; least privilege and break-glass audit |

## Platform capabilities

- Web application and shared design system
- Identity, session and access management
- API gateway and policy enforcement
- AI module orchestration
- Model/provider abstraction
- User data, documents and workspace
- Billing and subscription
- Security, audit and privacy controls
- Monitoring, logging and operations
- Isolated execution workers for untrusted code and tools

## Context diagram

```mermaid
flowchart LR
  User[End users] -->|HTTPS| Web[ShorbornoAI Web App]
  Admin[Administrators] -->|Privileged HTTPS| Web
  Enterprise[Enterprise customers] -->|Tenant-scoped access| Web
  Web -->|Authenticated API| Gateway[API Gateway]
  Gateway --> IAM[Identity and Access]
  Gateway --> Modules[AI Module Services]
  Modules --> Orchestrator[Model Orchestrator]
  Orchestrator --> Providers[External AI Providers]
  Modules --> Workspace[User Data and Workspace]
  Modules --> Workers[Isolated Tool and Code Workers]
  Gateway --> Audit[Audit and Policy]
  Modules --> Telemetry[Observability]
  Workers --> Tools[External Tool Providers]
  Ops[Platform Operators] -->|Privileged control plane| Infra[Infrastructure]
  Infra --> Gateway
  Infra --> Modules
```

## Core data flow

1. The user interacts with the browser application.
2. The client may detect supported capabilities and perform explicitly permitted lightweight local work.
3. Protected requests use authenticated, versioned APIs over TLS.
4. The gateway authenticates the caller and enforces authorization, tenant scope, rate limits and request policy.
5. The request is routed to the responsible module.
6. The model orchestrator selects an eligible local runtime or provider using policy, capability, availability, privacy and cost constraints.
7. Tool execution, when required, occurs in a separately constrained worker with scoped permissions.
8. Responses are schema-validated before returning to the client.
9. Security events and operational telemetry are recorded with sensitive data minimized.
10. Data persistence follows documented purpose, retention, deletion and export rules.

## Trust boundaries

1. Browser/device ↔ public API
2. Public API gateway ↔ internal services
3. Services ↔ databases, queues and object storage
4. Model orchestrator ↔ external model providers
5. Tool/code worker ↔ platform services and external tools
6. Administrator/operator ↔ privileged control plane
7. Tenant ↔ tenant data and resources

Each boundary requires explicit identity, authorization, input validation, secure transport, resource limits and auditability. Network location alone is not authorization.

## Browser-first constraints

- Browser work is an optimization, not a trust boundary.
- The server must revalidate all security-sensitive decisions.
- Browser storage must not contain provider secrets or long-lived privileged credentials.
- Local inference is optional and capability-gated; it must have memory, CPU/GPU, battery and user-consent limits.
- Provide a server-assisted fallback for unsupported browsers and devices.
- Do not send sensitive content to an external provider without policy and user/tenant authorization.

## Open questions for evidence-based validation

- Actual repository contents and existing application entry points
- Data classification and tenant model
- Supported identity providers and authentication methods
- Required regions, residency and retention obligations
- Model-provider and tool-provider inventory
- Target traffic, latency and availability objectives
- Browser/device support matrix
- Required billing and payment integrations

## Acceptance evidence

Phase A context is accepted only after these open questions are mapped to requirements or explicitly recorded as deferred, and the diagram is reconciled with the implementation repository.
