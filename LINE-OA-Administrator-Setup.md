This guide is for the **Site Administrator and the deployment owner** setting up torfun's LINE Official Account (OA). It covers the sender, credentials, webhook, account linking, notification worker, and operational checks.

An administrator role in torfun does not grant access to LINE's management console, the selected provider, or the cloud deployment. Arrange those permissions with their owners before setup.

## Before you begin

Have access to the intended LINE OA and its Messaging API channel, the API deployment's secret/environment configuration, the public web and API URLs, and a **BD officer test account** whose owner agrees to receive test messages. MongoDB must support the transactions used by notifications.

Use the existing project OA when one exists. Confirm its owner and environment before replacing a webhook or token. LINE supports one configured webhook endpoint per channel, so a development test can displace production if both use the same channel. [LINE webhook setup](https://developers.line.biz/en/docs/messaging-api/building-bot/)

## 1. Create the OA and enable Messaging API

1. Sign in to [LINE Official Account Manager](https://manager.line.biz/). Create the project's OA if it does not already exist, using the intended organization identity and account details.
2. Open the OA's **Settings → Messaging API** and enable Messaging API. Select the provider intended to own torfun's channel. LINE does not allow changing or removing the selected provider afterwards; confirm ownership before this selection.
3. Open [LINE Developers Console](https://developers.line.biz/console/) and select that provider and the generated Messaging API channel. Messaging API channels are created through OA enablement, rather than directly from the Developers Console.

Follow LINE's current [Getting started instructions](https://developers.line.biz/en/docs/messaging-api/getting-started/) if console labels differ.

## 2. Collect the settings and configure the API

| Setting | Where it comes from | Where torfun uses it |
| --- | --- | --- |
| LINE_CHANNEL_SECRET | Messaging API channel's Basic settings → Channel secret | Verifies incoming webhook signatures |
| LINE_CHANNEL_ACCESS_TOKEN | Messaging API channel's Messaging API tab → Channel access token | Authenticates outgoing link-token, reply, and push requests |
| LINE_OA_ID | The OA's Basic ID, including the leading @ | Creates the add-friend destination shown to users |
| WEB_APP_URL | torfun's public web origin | Builds the account-link page URL and notification links |
| NOTIFICATION_WORKER_TOKEN | Deployment-managed random secret, at least 32 characters | Authenticates production worker requests; separate from LINE credentials |

For the current manually configured integration, the Developers Console can issue a long-lived Messaging API token. torfun reads a supplied token; it does not issue or renew it. If an expiring token is used, its replacement must be managed before expiry. See [LINE token types and rotation](https://developers.line.biz/en/docs/basics/channel-access-token/).

Store the channel secret and token in the **API's secret manager/runtime environment**, never the web bundle or a wiki page. For local development, use the ignored apps/api/.env file described by the [environment example](https://github.com/uzimpp/torfun/blob/main/apps/api/.env.example). Set all three LINE settings together, then restart the local API or deploy a revision using the updated configuration.

If any of the three LINE settings is absent, the current sender is unavailable. Their presence alone does not prove the credentials are valid. Settings should show the LINE channel as available once configuration is loaded.

The [existing GCP helper](https://github.com/uzimpp/torfun/blob/main/scripts/configure-notifications-gcp.py) can plan notification configuration for an existing deployment. Its default mode is read-only. It is **not a LINE-only installer**: it checks email and LINE settings; --apply updates secrets/runtime configuration and leaves the scheduler paused. It neither deploys application source nor resumes scheduling. Review its prerequisites before using it.

## 3. Configure and verify the webhook

In the channel's Messaging API tab, set this URL using the **public API origin**, not the web origin:

```text
https://<api-host>/api/notifications/line/webhook
```

The endpoint must have publicly reachable HTTPS with a trusted certificate. Save the URL, click **Verify**, and confirm **Success**, then enable **Use webhook**. Review greeting and automatic-reply settings in OA Manager and disable messages that conflict with torfun's replies. [LINE bot and webhook instructions](https://developers.line.biz/en/docs/messaging-api/building-bot/)

Review LINE's [webhook redelivery instructions](https://developers.line.biz/en/docs/messaging-api/receiving-messages/#enable-webhook-redelivery) and enable redelivery if appropriate for the channel's operational policy; torfun deduplicates signed webhook events. The API verifies X-Line-Signature against the untouched raw request body. A valid signed verification request with an empty events array is accepted. Do not remove signature verification to make a check pass.

**Expected result:** LINE's verification succeeds and sending a supported linking message produces torfun's reply. Opening the webhook in a browser sends a GET and is not a valid verification test.

## 4. Verify a BD officer can link LINE

1. Use a **Business Development Officer account** for this test. The current linking service checks officer access; an administrator session is not a substitute.
2. Add the configured OA as a friend, then send **เชื่อมต่อ**. The bot also recognizes **link** and **เชื่อมต่อบัญชี**.
3. Open torfun's reply link, sign in to the intended officer account, and confirm linking at **/notifications/link-line**.
4. Complete LINE's account-link confirmation. Request a fresh bot reply if the one-use link expires; the current flow has a 10-minute window.
5. Return to **/settings** and confirm LINE is linked. Enable LINE for the desired event types and review filters. Read the [Notifications guide](https://github.com/uzimpp/torfun/wiki/Notifications) for eligibility and duplicate handling.

This uses Messaging API account linking and does not require a separate LINE Login channel. The user must have the OA as a friend. [LINE account-linking reference](https://developers.line.biz/en/docs/messaging-api/linking-accounts/)

A LINE account can be linked to only one torfun account. Users can unlink through their settings. Unfollowing/blocking the OA pauses delivery; restore the friend relationship before testing again.

## 5. Configure the notification worker

Webhook replies for linking happen on incoming events. **Procurement alert pushes require the notification worker.** A successful reply or linked badge does not prove the worker is running.

In production, configure a trusted scheduler to invoke **POST /api/internal/notifications/run** every minute with the **X-Notification-Worker-Token** header matching NOTIFICATION_WORKER_TOKEN. The worker secret is not the LINE token, and an administrator cookie does not authorize this endpoint. Keep it out of URLs and public logs.

Use the [Deployment and Operations guide](https://github.com/uzimpp/torfun/wiki/Deployment-and-Operations) for the deployment context. The base release workflow does not by itself establish working notification-provider or scheduler configuration. If the GCP helper was applied, verify setup and deliberately resume its paused scheduler when ready.

Development uses the API's local polling configuration. Do not assume the local timer is the production execution mechanism.

## 6. Acceptance checklist

| Check | Expected evidence |
| --- | --- |
| API configuration loaded | LINE is available in the officer's Settings |
| Incoming webhook reachable | LINE Developers Verify reports Success |
| Correct sender and token | Sending เชื่อมต่อ to the intended OA returns torfun's linking message |
| Account link completed | The intended BD officer's Settings shows linked LINE |
| User opted in | The relevant event/channel and filters are saved |
| Worker executing | Scheduler/worker request completes successfully against the intended environment |
| Actual alert delivered | A genuinely eligible event produces a message on the consenting test user's LINE account |
| Failure visibility | Administrator can inspect delivery state at /admin/notifications |

Use an actual eligible stored procurement/event under normal application rules. Do not seed procurement evidence, invent a historical status change, or trigger an extra ingestion Run merely to make an example message. Old alerts are not automatically resent when adding LINE. Provider acceptance is weaker evidence than observing receipt in the LINE app.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| torfun says LINE is not configured | All three LINE variables must be loaded by the active API process/revision |
| Verify returns 401 | Channel secret must belong to the same channel; proxies must preserve raw body and signature |
| Verify fails with 404/timeout | Correct API origin/path, HTTPS routing, service reachability, and ingress restrictions |
| Verify works but the bot gives no linking reply | Use webhook enabled, intended OA/channel, valid token, supported message, and redacted API errors |
| Link opens localhost on a phone | Set WEB_APP_URL to a public reachable website; localhost on a phone refers to the phone |
| Link fails or is expired | Use a BD officer session, obtain a fresh link, and check whether that LINE account is linked elsewhere |
| Linked but no alerts | Event/channel preferences, filters, eligibility, destination following state, and worker execution |
| LINE rejects outgoing requests | Inspect the recorded status; validate token/channel pairing and current quota/plan limits |
| Repeated delivery failures | Fix the cause, then use supported retry controls in /admin/notifications; avoid duplicate manual sends |

## Optional local webhook testing

Use the repository's [development-only webhook proxy](https://github.com/uzimpp/torfun/blob/main/scripts/line-webhook-proxy.ts) when an authorized HTTPS tunnel is needed. From the repository root, with the API running and its ignored environment configured:

```sh
bun --env-file=apps/api/.env scripts/line-webhook-proxy.ts
```

The proxy binds to **127.0.0.1:8787**, forwards only correctly signed POST requests for the LINE webhook to the API on port 8080, and drops other routes and incoming cookies/authorization. Point an approved temporary HTTPS tunnel at that proxy, then register its public origin plus the webhook path in the development channel. Do not expose the entire API or replace a production channel's webhook casually.

Temporary tunnel addresses can change and stop when the processes stop. Browser-based account linking still needs a web origin reachable from the device being used; a webhook tunnel alone does not publish the web app.

## Credential changes and handover

Record the OA name/Basic ID, provider/channel IDs, responsible administrators, environment URLs, secret **names/versions**, scheduler identity/job, and verification date in the environment's private operations record. Never record token values, channel secrets, link tokens, or recipient identifiers in this public wiki.

Coordinate token rotation with a new API configuration/revision, then repeat reply and delivery checks. Reissuing a long-lived token can invalidate the previous one; see [LINE token rotation behavior](https://developers.line.biz/en/docs/basics/channel-access-token/). Changing channel secret also requires updating torfun and repeating signature verification.

## Project references

- [LINE sender and signature verification](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/notifications/line.ts)
- [Account-link service and supported commands](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/line-notification.service.ts)
- [Webhook and worker routes](https://github.com/uzimpp/torfun/blob/main/apps/api/src/routes/notifications.ts)
- [Notification configuration and delivery rules](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#notifications)
- [Administrator Guide](https://github.com/uzimpp/torfun/wiki/Administrator-Guide)

---
Maintenance responsibility: **Site administrators, deployment owners, and notification maintainers**. Source-reviewed **23 November 2026** against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5), with the official LINE documentation linked above. Publishing this guide does not configure an OA or establish that a deployment passed these checks. [Wiki maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
