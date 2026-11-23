## Prerequisites

- **Bun 1.3.11**, as pinned by the repository.
- Docker for the local MongoDB Atlas container.
- An authorized Google Cloud project with Vertex AI enabled and the gcloud CLI.
- A Google OAuth web client for sign-in.
- An e-GP open-data API key. Discovery does not use that API, but current configuration and dependency diagnostics still require the key.

Follow the [root README](https://github.com/uzimpp/torfun/blob/main/README.md) for the maintained setup commands and the project's Vertex access grant. Keep real configuration and credentials out of the public wiki.

## Start locally

Run these from a checkout of the main repository; they are setup instructions, not changes required for this wiki.

```sh
bun install
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
docker compose up -d mongodb
```

Fill both environment files using their examples. For local Vertex access, obtain the owner's service-account impersonation grant, then use the exact login command in [Vertex AI access](https://github.com/uzimpp/torfun/blob/main/README.md#vertex-ai-access). The project uses short-lived credentials; do not create a service-account key as a workaround.

```sh
bun run dev
```

The web app runs at http://localhost:3000 and the API at http://localhost:8080. The root command starts both. For the full container stack, use the documented **bun run docker:up** workflow after configuration.

**During ingestion:** the API watcher restarts on file saves and interrupts a Run. Use **bun run dev:stable** inside apps/api when a Run needs to finish while other work continues.

## Find your way around

| Path | Read or change it for… |
| --- | --- |
| apps/api | Routes, business services, repositories, ingestion, and integrations |
| apps/web | Pages, UI components, API client, and session handling |
| packages/types | Shared runtime validation and domain types |
| packages/config | Shared development configuration |
| docs | Requirements, technical references, diagrams, migrations, security evidence |

Read [AGENTS.md](https://github.com/uzimpp/torfun/blob/main/AGENTS.md), the [glossary](https://github.com/uzimpp/torfun/blob/main/GLOSSARY.md), and the guide for the application you touch. Company and procurement evidence must come from legitimate application workflows and ingestion, never synthetic production records.

## Validate and contribute

Before calling a code change complete, run **bun run typecheck** and **bun run lint**. Use unit tests, build, and Playwright e2e appropriate to the change. Repository tests need MongoDB and an explicit test URI; see the [API README](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#running). Web tests and browser tests are described in the [web README](https://github.com/uzimpp/torfun/blob/main/apps/web/README.md).

New API environment variables belong in the validation schema, example file, and Turbo environment declarations; containers and test defaults may also need updates. Follow repository guidance and the installed-version framework/Turbo documentation before changing configuration.

Keep scope and upstream-access rules intact. Include documentation changes with behavior changes, describe what was verified, and follow the repository's stage/commit/push instructions. For wiki changes, use [Wiki Maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).


---
Maintenance responsibility: **Developer experience and application maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
