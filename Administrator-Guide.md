## Access and consoles

Sign in with an account granted the **admin** role. Registration cannot claim administrator access.

| Route | Purpose |
| --- | --- |
| /admin/ingestion | Run control, progress, history, scheduling, failures, and source configuration |
| /admin/procurements | Inspect processing records, held records, and administrative procurement actions |
| /admin/accounts | Account role and active-state management |
| /admin/tor-reports | Review TOR reports and publication decisions |
| /admin/notifications | Delivery failures and supported retries |

## Set up email notifications

Follow [Email Administrator Setup](https://github.com/uzimpp/torfun/wiki/Email-Administrator-Setup) to configure the approved SMTP sender and credentials, set the public verification-link origin, verify a BD officer receiving address, and check production worker delivery. Gmail is an optional sender; Google website sign-in does not authorize email sending.

## Set up the LINE Official Account

Follow [LINE OA Administrator Setup](https://github.com/uzimpp/torfun/wiki/LINE-OA-Administrator-Setup) to create or identify the OA, enable Messaging API, configure API credentials and the webhook, link a BD officer test account, and verify worker-driven alert delivery. torfun admin access alone does not grant LINE provider or cloud-deployment permissions.

## Run ingestion

1. Review the current Run state and recent failure log before starting another Run.
2. Start the Run from the ingestion console. Starting returns immediately; the console polls progress. A conflict means a Run is already live.
3. Monitor Discovery, Retrieval, Analysis, queue state, and failures. State alone does not explain why a record stopped: read its Outcome.
4. To stop, request a graceful stop. New ingestion access to e-GP ceases and Analysis finishes archives already in memory.
5. Read the final Run summary and unresolved failures. Do not repeatedly restart to work around a forbidden or rate-limit response.

A Run has no general volume cap. Discovery's historical backfill has a separate request allowance so it does not consume the entire Run. See [How Ingestion Works](https://github.com/uzimpp/torfun/wiki/How-Ingestion-Works).

## Schedule and Source Registry

Use the stored schedule for supported daily, weekly, or interval behavior. Review the next scheduled times in the console; application calendar behavior uses Asia/Bangkok. Prevent overlapping manual and scheduled Runs by respecting the existing lease.

The current API provides Source Registry reads and add, rename, and remove operations. Removing an agency stops future collection for it; it does not delete existing records. Changing coverage is a product decision even though controls exist. Changes apply to the next Run's source snapshot.

## Resolve records deliberately

Read the source evidence and hold reason before approving a needs-review record or marking it non-software. Mixed, uncertain, or partially read documents should not be treated as confirmed software automatically.

Deletion requires an explicit decision about **allowReimport**. A tombstone prevents rediscovery; supported restoration lifts it and starts a one-project Run. Read-anyway and restoration are controlled administrator actions, not reasons to bypass the gate or synthesize data.

No archive, no TOR in an archive, unreadable analysis, and transport errors are different outcomes. Analysis failures are not automatically retried merely by starting another ordinary Run.

## Reports, accounts, and deliveries

For a TOR report, dismiss it or remove the TOR from publication with a useful note. Removal hides it from ordinary search and favorites, records the administrator and time, and does not change the agency's procurement status. Removal cannot be undone through the app. Reporting by itself changes no visibility.

Account management protects the last active administrator and disallows self-targeting role/status changes. Company Manager recovery promotes an existing Company member rather than granting a stranger Company access.

Retry delivery failures only after resolving the reported cause. Do not use dependency-health probes as automatic polling: they contact external services and can incur model charges.

Sources: [API operations](https://github.com/uzimpp/torfun/blob/main/docs/api.md), [TOR moderation behavior](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#tor-reports), [security controls](https://github.com/uzimpp/torfun/blob/main/SECURITY.md).


---
Maintenance responsibility: **Site administrators and API maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
