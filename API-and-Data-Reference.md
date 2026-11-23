## Where the contracts live

The wiki explains how to navigate the interfaces. Detailed endpoint tables belong in the [repository API reference](https://github.com/uzimpp/torfun/blob/main/docs/api.md). Route schemas and shared Zod types are authoritative when an older prose table disagrees.

| Reference | Use it for |
| --- | --- |
| [API route files](https://github.com/uzimpp/torfun/tree/main/apps/api/src/routes) | Actual methods, paths, validation, response shapes, and guards |
| [Shared schemas](https://github.com/uzimpp/torfun/tree/main/packages/types/src) | Domain objects, enums, query contracts, and payload validation |
| [Data model](https://github.com/uzimpp/torfun/blob/main/docs/data-model.md) | Collections, relationships, persistence conventions, and retention |
| [API README](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md) | Setup, deadline filters, reports, and notification behavior |

## HTTP conventions

The base path is **/api**; locally the origin is http://localhost:8080. Authentication uses httpOnly access and rotating refresh cookies. Browser requests include credentials. Production cookie security, explicit CORS origins, and Origin validation matter for writes.

Public, signed-in, Company-scoped, manager-only, administrator-only, and worker-token routes have different requirements. A Company Manager is not a third global role. Company evidence is scoped from the stored account membership. A request cannot choose another Company's evidence by passing its ID.

Payload naming and pagination are endpoint-specific: some wire payloads use snake_case while procurement domain responses use shared camelCase fields. Read the actual response schema rather than applying a global renaming rule.

| Response | Usually means |
| --- | --- |
| 400 | Input does not satisfy the route schema |
| 401 | Missing, expired, or revoked authentication |
| 403 | The account lacks the required access |
| 404 | Missing record, or a record hidden from this audience |
| 409 | Conflict with current state, such as a live Run or duplicate request |
| 429 | Request throttled; respect Retry-After where supplied |

## Important entry points

- **GET /api/tors** searches published procurements for signed-in users; **GET /api/tors/:projectId** returns detail and the current qualification match when available.
- **GET /api/tors/:projectId/source** retrieves the original main-TOR PDF from upstream.
- **/api/companies**, **/api/clients**, **/api/experiences**, and Company qualification routes manage approved Company evidence.
- **/api/favorites** and TOR report routes support saved records and moderation requests.
- **/api/ingestion/** provides administrator Run, queue, schedule, and source operations.
- **/api/notifications/** provides preferences, destinations, inbox operations, and LINE linking/webhook endpoints. **/api/admin/notifications/** exposes delivery administration.
- **POST /api/internal/notifications/run** is authenticated by the configured worker token, not ordinary user cookies.

The older API reference is not a complete inventory of later notification and qualification routes. Inspect [notification routes](https://github.com/uzimpp/torfun/blob/main/apps/api/src/routes/notifications.ts) and the route directory for the current surface.

## Core entities

A **Procurement** contains feed, timeline, archive-manifest, processing, analysis, and moderation evidence. Its 11-digit project ID comes from e-GP. **TOR** describes a document, not a separate name for that record.

A **Company** has approved members, Clients, Experiences, and qualification evidence. A **QualificationMatchResult** belongs to one Company and one Procurement and contains checks, an optional budget rule, and a nullable overall score. A **Tombstone** prevents rediscovery. A **Notification** records an event; a delivery job records a channel attempt.

State, Outcome, Procurement Status, and publication removal are distinct. See [How Ingestion Works](https://github.com/uzimpp/torfun/wiki/How-Ingestion-Works) and [Company Qualifications and Matching](https://github.com/uzimpp/torfun/wiki/Company-Qualifications-and-Matching).


---
Maintenance responsibility: **API and shared-schema maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
