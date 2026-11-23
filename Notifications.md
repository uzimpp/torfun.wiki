**Administrators:** use [LINE OA Administrator Setup](https://github.com/uzimpp/torfun/wiki/LINE-OA-Administrator-Setup) for sender creation, credentials, webhook verification, account-link testing, the production worker, and delivery troubleshooting. This page describes user preferences and alert behavior.

**Email administrators:** use [Email Administrator Setup](https://github.com/uzimpp/torfun/wiki/Email-Administrator-Setup) for SMTP configuration, optional Gmail credentials, receiving-address verification, worker setup, acceptance checks, and delivery troubleshooting.

## Choose events and channels

Open **/settings** to configure notification preferences and destinations. Read in-app alerts at **/notifications**. Each event has independent in-app, email, and LINE choices.

| Event | When it is useful |
| --- | --- |
| match_found | A published, open TOR reaches the qualification threshold of at least 70%, with no qualification marked not_met |
| status_changed | A previously matching or favorited TOR changes procurement status or bid deadline, even if its current score is lower |
| new_open | A published software e-bidding TOR opens; this separate opt-in does not require Company evidence |

A match alert is not an eligibility guarantee. Unknown clauses remain unknown and appear in the evidence. The first observed status is a baseline, not an invented historical change.

## Connect a destination

**Email:** request verification from Settings, follow the verification link while signed in, then enable the required email event preferences. An unverified address cannot receive normal alerts. Email availability also depends on the deployment's SMTP configuration.

**LINE:** use the add-friend option for the configured Official Account, send **เชื่อมต่อ**, and follow the account-link flow. The confirmation page is **/notifications/link-line**. Linking a destination and selecting event preferences are separate steps. Availability depends on the deployment's LINE configuration.

Email and LINE delivery default off. New-open alerts also default off and must be explicitly enabled.

## Filters and duplicate handling

Saved filters support exact agency names, inclusive budget bounds, target platforms, and a minimum qualification score. Missing evidence fails an enabled filter, so a minimum-score filter can exclude unscored TORs even for new-open alerts.

When a first match and a new-open alert overlap, the match takes precedence. Otherwise a first opening takes precedence over an overlapping status-change alert. Adding a channel or re-enabling a preference does not resend previously created alerts. Turning match alerts on can pick up currently eligible TORs during the existing reconciliation pass.

Queued deliveries recheck current preferences, publication visibility, destination availability, and relevant Company evidence. A record that no longer qualifies can therefore be skipped instead of delivered.

## If an alert does not arrive

1. Confirm the event and channel are enabled and the destination is verified or linked.
2. Check saved filters, publication visibility, and whether the TOR is open.
3. Check whether the alert already exists or a higher-priority event replaced a duplicate.
4. Ask a Site Administrator to inspect **/admin/notifications** and worker configuration.

Delivery retries are bounded to five attempts within 24 hours. Provider acceptance does not prove that a person received or read the message.

Administrators: see [Deployment and Operations](https://github.com/uzimpp/torfun/wiki/Deployment-and-Operations) for the production worker and provider configuration.

Sources: [notification behavior and setup](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#notifications), [notification routes](https://github.com/uzimpp/torfun/blob/main/apps/api/src/routes/notifications.ts), [worker](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/notification-worker.service.ts).


---
Maintenance responsibility: **Product and notification maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
