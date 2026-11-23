## Current delivery model

Production delivery is defined in the [Docker Build, Push & Deploy workflow](https://github.com/uzimpp/torfun/blob/main/.github/workflows/docker.yml). It builds web and API images, scans them with Trivy before publication, pushes them to Artifact Registry, and deploys separate Cloud Run services when running on the deploy branch.

![Deployment overview](https://raw.githubusercontent.com/uzimpp/torfun/main/docs/diagrams/png/05-deployment.png)

The diagram is an overview from the repository; deployment configuration and workflow source define the current behavior.

Merging into **main does not deploy**. A push to **deploy** builds and deploys. A **v*** tag builds/publishes images but does not satisfy the workflow's deploy-branch condition. Manual workflow dispatch deploys only when run against deploy.

## Release procedure

1. Identify the reviewed main commit and confirm its CI/security results.
2. Review configuration changes and the [migration scripts](https://github.com/uzimpp/torfun/tree/main/docs/migrations) that apply to the target database. Read each script before running it and confirm backup/recovery arrangements. A migration file's presence does not establish that it ran in production.
3. Promote using the repository's documented fast-forward process: **git push origin main:deploy**. Never force-push deploy to resolve a divergence; investigate it.
4. Follow the workflow's image scans, publication, and Cloud Run deployment jobs.
5. Check the deployed revision, application startup, basic sign-in, a stored procurement, and Company authorization with appropriate test accounts.
6. Record the deployed commit, image/revision identifiers, configuration changes, migration results, and verification outcome in release records.

This wiki describes the process; it does not certify an environment as deployed or tested.

## Configuration and identities

The workflow header lists the required repository Variables and Secret Manager secret names. Workload Identity Federation authenticates deployment; web and API use separate runtime service accounts. Vertex access in production uses the authorized runtime identity. Local development uses service-account impersonation.

Use [API environment examples](https://github.com/uzimpp/torfun/blob/main/apps/api/.env.example) and the [validated configuration schema](https://github.com/uzimpp/torfun/blob/main/apps/api/src/config/env.ts) as references. Never paste secret values into wiki pages, screenshots, issues, or logs.

**NEXT_PUBLIC_API_URL is a build-time web value.** Changing its value requires rebuilding the web image. Verify configured web/API origins, OAuth callback, cookies, CORS, and any internal API origin in the target deployment.

## Email sender setup

Use [Email Administrator Setup](https://github.com/uzimpp/torfun/wiki/Email-Administrator-Setup) for the SMTP variable mapping, optional Gmail sender, authorized From address, verified receiving destinations, and end-to-end email checks. A verification email is sent directly by the request; procurement alerts also require the notification worker.

## LINE Official Account setup

Use [LINE OA Administrator Setup](https://github.com/uzimpp/torfun/wiki/LINE-OA-Administrator-Setup) for the step-by-step provider setup, secret mapping, signed webhook checks, officer account linking, token handover, and end-to-end delivery checklist. Verify webhook replies and scheduled alert pushes separately.

## Notification operations

The base deployment workflow wires the core API configuration; do not assume it provisions working email, LINE, or the notification scheduler.

- Configure SMTP_HOST, SMTP_PORT, SMTP_FROM and the required SMTP credentials for email.
- Configure LINE_CHANNEL_ACCESS_TOKEN, LINE_CHANNEL_SECRET, and LINE_OA_ID for LINE. Its signed webhook is **POST /api/notifications/line/webhook**.
- Set WEB_APP_URL to the public web origin used by message links.
- Configure NOTIFICATION_WORKER_TOKEN and a trusted scheduler to call **POST /api/internal/notifications/run** every minute with the matching **X-Notification-Worker-Token** header. The schema requires at least 32 characters for a nonempty token.
- Development uses local polling through NOTIFICATION_POLL_MS. Verify actual worker execution in production, not merely a saved preference.

Use a controlled destination to check verification/linking and actual delivery. Inspect **/admin/notifications** for failures. Provider acceptance is not proof of receipt.

## Health, incidents, and recovery

**GET /api/health** is liveness and touches no external dependency. The administrator dependency probe makes real external calls, including a billed model call; invoke it deliberately, not as a polling check.

For ingestion incidents, preserve Run details and failure stages, request graceful stop when appropriate, and resolve credentials, database, or upstream availability before the next supported Run. Respect refusals. An ordinary restart does not automatically retry failed analysis from discarded archives.

For a faulty release, identify the last known-good Cloud Run revision and use the environment's established revision/traffic recovery process. Check database compatibility separately; application rollback does not reverse migrations. The repository workflow does not define an automatic rollback or backup/restore policy, so verify those operational arrangements with the environment owner.

See [Administrator Guide](https://github.com/uzimpp/torfun/wiki/Administrator-Guide), [Troubleshooting and Known Limitations](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations), and [notification setup](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#notifications).


---
Maintenance responsibility: **Deployment maintainers and site administrators** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
