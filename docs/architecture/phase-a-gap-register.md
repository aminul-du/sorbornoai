# ShorbornoAI — Phase A Evidence and Gap Register

**Status:** Initial repository inspection  
**Repository:** aminul-du/sorbornoai  
**Default branch:** main  
**Inspection date:** 1 December 2026

## Repository evidence observed

- One branch named `main` was returned by branch search.
- One initial commit was returned: `ad3e7b2354582b7f3b446d7590881c2d821dad1d`.
- `README.md` exists and identifies the project as “sorbornoai” / “স্বরবর্ণ AI”, with `sorbornoai.com` in its text.
- Expected paths `Cargo.toml`, `package.json`, `pyproject.toml`, `Dockerfile`, `docker-compose.yml`, `compose.yaml`, `.gitignore`, `SECURITY.md`, `LICENSE` and `.github/workflows/ci.yml` were not found on the inspected default branch.
- This is a limited path-based inspection, not a complete recursive tree export or local build.

## Gap register

| ID | Gap / evidence needed | Priority | Status | Closure evidence |
|---|---|---|---|---|
| G-01 | Confirm canonical repository and product/domain naming | High | Open | Owner-approved naming record |
| G-02 | Obtain full repository tree and source inventory | Critical | Open | Recursive tree and file inventory |
| G-03 | Inspect any existing source archive and verify provenance | High | Open | Archive hash, file list and import review |
| G-04 | Confirm actual frontend/backend stack and versions | High | Open | Manifest and lockfile audit |
| G-05 | Identify CI workflows and branch protections | High | Open | Settings/workflow inspection |
| G-06 | Identify secrets, dependency and license controls | Critical | Open | Security configuration and scan evidence |
| G-07 | Confirm data model, tenancy and retention | Critical | Open | Data-flow and classification records |
| G-08 | Confirm target Debian host, runtime and deployment topology | High | Open | Environment inventory |
| G-09 | Define availability, latency, capacity and recovery objectives | Medium | Open | Approved SLO/RTO/RPO |
| G-10 | Reconcile threat model with real routes, data and tools | Critical | Open | Reviewed threat model and test cases |
| G-11 | Establish API contracts and compatibility checks | High | Open | OpenAPI schemas and CI validation |
| G-12 | Extract approved color reference and build accessible tokens | Medium | Open | Token file, contrast and visual regression report |

## Immediate next actions

1. Complete recursive repository inventory, including hidden files and workflow paths.
2. Inspect any user-provided architecture archive before importing; record its hash and contents.
3. Review dependency manifests, licenses, existing CI and security configuration.
4. Reconcile system context and service boundaries with discovered source.
5. Add implementation only after the audit confirms the intended repository and baseline.
6. Run checks in a disposable local environment before any deployment.

## Safety and change policy

- Preserve existing history and user content.
- Work on a feature branch; do not rewrite or force-push `main`.
- Do not commit credentials, generated secrets or private user data.
- Do not provision paid resources or change DNS, Cloudflare, KVM or production systems as part of this documentation phase.
- Record every implementation change and validation result.
