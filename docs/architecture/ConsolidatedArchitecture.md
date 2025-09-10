# Consolidated Architecture – Headwind MDM Migration (Spring Boot + React)

## Overview
- Backend: Spring Boot (Java 17), PostgreSQL (MyBatis + Liquibase), OAuth2/JWT, WebSockets (STOMP), MQTT broker, S3-compatible object storage.
- Frontend: React (TypeScript recommended), consuming REST + WebSockets.
- Domain: Android device management parity (devices, configurations, applications/files, users/roles, groups, hints, plugins).

## Architecture diagrams
- Component/package layout (Mermaid): see `docs/architecture/mermaid/diagrams.md` (Component/package layout section).
- Database ERD (Mermaid): see `docs/architecture/mermaid/diagrams.md` (Database ERD section).
- WebSocket topology (Mermaid): see `docs/architecture/mermaid/diagrams.md` (WebSocket topology section).
- Deployment view (Mermaid): see `docs/architecture/mermaid/diagrams.md` (Deployment view section).
- Applications/Versions classes (Mermaid): see `docs/architecture/mermaid/diagrams.md` (Applications/Versions classes).
- Enrollment classes (Mermaid): see `docs/architecture/mermaid/diagrams.md` (Enrollment classes).
- Device command processing internals (Mermaid): see `docs/architecture/mermaid/diagrams.md` (Device command processing internals).
- PlantUML equivalents: components, security, ERD, apps_versions, enrollment, device_commands, deployment under `docs/architecture/plantuml/`.

## Key decisions
- Monolith-first with feature packages; can be decomposed later.
- OAuth2 Resource Server (JWT) for stateless auth; shared-secret enrollment for devices.
- MyBatis with explicit SQL and tenant parameterization; JSONB for variable payloads.
- MQTT topics per tenant/device, QoS1 for commands; ACLs enforce isolation.
- WebSockets/STOMP for UI realtime updates; JWT on handshake + tenant channel interceptor.
- S3-compatible storage for large binaries; async APK analysis; streaming IO.
- Liquibase migrations; Testcontainers for integration tests.

## API surface (high level)
- `/api/v1/auth/*` login/refresh/oidc; password reset.
- `/api/v1/users`, `/api/v1/roles`.
- `/api/v1/devices`, `/api/v1/devices/{id}/commands`, `/api/v1/enroll`.
- `/api/v1/groups`, `/api/v1/configurations`.
- `/api/v1/applications`, `/api/v1/applications/{id}/versions` (multipart upload).
- `/api/v1/files`, `/api/v1/settings`, `/api/v1/hints`, `/api/v1/plugins`.

## Security model
- JWT claims: `sub`, `tenant`, `roles`, `perms`, `exp`.
- Guards: `@PreAuthorize` + tenant-scoped DAOs.
- WS handshake validator + channel interceptor.
- TLS everywhere; per-device MQTT credentials with rotation.

## MQTT topics & ACLs
- Commands: `tenants/{tenantId}/devices/{deviceId}/commands/{type}` (QoS1)
- Responses: `tenants/{tenantId}/devices/{deviceId}/responses`
- Events: `tenants/{tenantId}/devices/{deviceId}/events/{event}`
- ACL pattern (see `plantuml/device_commands.puml` note): device user SUB commands/*; PUB responses, events/*; server user PUB commands/*; SUB responses, events/*.

## Storage strategy
- Keys: `apps/{appId}/{sha256}.apk`, `icons/{uuid}`.
- Metadata in DB; checksum dedupe; WS progress during async analysis.

## Observability & operations
- Logback JSON with traceId; Micrometer → Prometheus.
- Health checks: DB, MQTT, S3, WS.
- Profiles: `dev`, `test`, `prod`; secrets externalized.

## Migration guidance
- Port users/roles → devices → configurations → apps/files → plugins.
- Reuse MyBatis XML; update for PostgreSQL specifics.
- Maintain API compatibility; use versioning when changing.

## Deliverables
- Diagrams (Mermaid & PlantUML) in `docs/architecture/*`.
- This consolidated document for review.
- Optional local stack (docker-compose) for DB/MQTT/S3/IdP.

---
Maintain diagrams and this document alongside schema/API changes to keep it authoritative.





