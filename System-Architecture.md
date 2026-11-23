## System context

The web app presents procurement search, TOR review, Company evidence, and administrator consoles. The API owns authentication, authorization, ingestion, matching, moderation, notifications, and persistence.

![torfun system architecture](https://raw.githubusercontent.com/uzimpp/torfun/main/docs/diagrams/png/01-architecture.png)

This existing repository diagram is an overview. Its source and historical baseline are documented in the [diagram reference](https://github.com/uzimpp/torfun/blob/main/docs/diagrams/README.md); current contracts and services remain authoritative.

| Component | Responsibility |
| --- | --- |
| apps/web | Next.js App Router and React UI; server-side access checks; API calls |
| apps/api | Fastify on Bun; application services; external-service orchestration |
| packages/types | Zod schemas and shared domain contracts imported by both apps |
| packages/config | Shared TypeScript and ESLint configuration |
| MongoDB Atlas | Accounts, Companies, evidence, procurements, ingestion metadata, moderation, and notification state |
| Vertex AI / Gemini | Reads procurement PDFs and returns structured analysis |
| e-GP | Feed, project details, timeline, and document archives |
| Google sign-in, SMTP, LINE | Identity and optional notification integrations |

## Main runtime paths

**Interactive:** browser → API → service → repository → MongoDB → validated response. Search and TOR detail can include qualification checks computed from the signed-in officer's Company evidence.

**Ingestion:** administrator or scheduler → Run lease → Discovery/detail/Retrieval through the Run gate → bounded in-memory archives → Analysis → stored outcome and evidence. See [How Ingestion Works](https://github.com/uzimpp/torfun/wiki/How-Ingestion-Works).

**Notifications:** stored changes and reconciliation → event planning → durable delivery jobs → in-app/email/LINE. External delivery rechecks current eligibility and settings. The production worker needs its own trusted invocation.

## API boundaries

- Routes validate input, invoke services, and shape responses. They do not access repositories or MongoDB directly.
- Services contain business rules and orchestration, without Fastify request/reply dependencies.
- Repositories handle persistence and document/domain mapping.
- Core owns connection lifecycle and shared error types.
- app.ts is the composition root. Services throw typed errors and the centralized handler creates client responses.

ESLint enforces layer boundaries. Shared schema changes are intended to make both applications fail to compile until their contract use is updated.

## Access and deployment

Server components gate protected pages; the API independently enforces access. Sessions use httpOnly cookies. Company scope comes from approved stored membership, not a Company ID supplied by the browser. Publication and officer visibility are applied in services.

Development uses local processes plus the MongoDB container, or Docker Compose. Production workflow targets separate web and API Cloud Run services and uses Artifact Registry, Secret Manager, runtime identities, and Workload Identity Federation.

See [Security and Data Handling](https://github.com/uzimpp/torfun/wiki/Security-and-Data-Handling), [Deployment and Operations](https://github.com/uzimpp/torfun/wiki/Deployment-and-Operations), and [API and Data Reference](https://github.com/uzimpp/torfun/wiki/API-and-Data-Reference).

Reference: [architecture detail](https://github.com/uzimpp/torfun/blob/main/docs/architecture.md), [API architecture rules](https://github.com/uzimpp/torfun/blob/main/apps/api/AGENTS.md), [web architecture rules](https://github.com/uzimpp/torfun/blob/main/apps/web/AGENTS.md). Some older reference claims are superseded by the current code; see [known limitations](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations).


---
Maintenance responsibility: **Architecture and application maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
