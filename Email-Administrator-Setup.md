Email notifications require **administrator/deployment setup** before users can receive verification emails or procurement alerts. Configure the SMTP sender and production worker, then let each BD officer verify their receiving address and opt in.

This guide covers the existing SMTP integration, including an optional Gmail sender. Google sign-in authenticates torfun users; it does not grant permission to send email. No Gmail API/OAuth mail-sending integration is implemented by the current SMTP adapter.

## Responsibilities and prerequisites

| Person | Responsibility |
| --- | --- |
| Site Administrator | Coordinate setup, inspect delivery failures, and verify the notification workflow |
| Deployment owner | Configure API secrets/environment and the trusted production worker invocation |
| Mail account/domain owner | Authorize the sender and credentials; configure provider/domain requirements |
| BD officer | Verify their own receiving address, select events, and manage preferences |

Have the approved SMTP host, port, sender address, authentication details, public web origin, deployment access, and a consenting BD officer test account. A torfun admin role does not by itself grant access to the mail provider, DNS, or cloud secrets.

## 1. Configure the API's SMTP sender

Use the sender already approved for the project. Obtain its SMTP settings from the account owner or provider's official documentation. torfun uses Nodemailer with the following API-side configuration:

| Variable | Meaning |
| --- | --- |
| SMTP_HOST | SMTP service hostname |
| SMTP_PORT | 465 for TLS from connection start; commonly 587 for STARTTLS, following the provider's settings |
| SMTP_FROM | A single authorized sender email address; the current schema expects an email address, not a display-name string |
| SMTP_USER | SMTP username; when set, the adapter authenticates using this and SMTP_PASSWORD |
| SMTP_PASSWORD | Provider-issued sending credential, stored privately |
| WEB_APP_URL | Public web origin used in verification and notification links |
| NOTIFICATION_WORKER_TOKEN | Deployment-managed secret of at least 32 characters for production worker calls |

Port 465 enables TLS immediately. In production, the current adapter requires STARTTLS on other ports. Match the provider's supported host/port combination; do not disable TLS checks to fix a connection failure.

Store credentials in the **API runtime's secret manager/environment**. For development, use the ignored apps/api/.env file described by the [environment example](https://github.com/uzimpp/torfun/blob/main/apps/api/.env.example). Restart the local API or deploy a revision with the new configuration.

The sender is unavailable when SMTP_HOST or SMTP_FROM is absent. A visible Available state only means those settings exist; it does not prove credentials, DNS, TLS, or actual delivery work. Configure authentication when the approved provider requires it.

For an owned sending domain, complete provider verification and the applicable SPF/DKIM/DMARC setup with the domain owner. Do not claim another domain's sender identity. See [Google's sender guidelines](https://support.google.com/mail/answer/81126?hl=en) when delivering to Gmail recipients; requirements differ by sending volume.

## 2. Optional: use a Gmail sender

Gmail is an option when the account owner and account policy permit it. It is not required for email notifications. The current adapter accepts SMTP credentials and does not perform Google's OAuth token flow.

1. Ask the owner to select the Google account authorized to send torfun messages.
2. The owner enables 2-Step Verification and, where available, creates an app password through [Google App Passwords](https://myaccount.google.com/apppasswords). Use that application credential, not the normal account password.
3. Store it privately as SMTP_PASSWORD and configure the settings below.
4. Reload API configuration and perform the verification and delivery checks in this guide.

| Setting | Gmail example |
| --- | --- |
| SMTP_HOST | smtp.gmail.com |
| SMTP_PORT | 465 |
| SMTP_USER | Full approved Gmail/Workspace sender address |
| SMTP_FROM | The same approved sender address for the initial setup |
| SMTP_PASSWORD | The owner's app password, supplied only through private configuration |

Google requires 2-Step Verification for app passwords. Availability depends on account/security policy; some managed, Advanced Protection, or security-key-only configurations cannot use them. If unavailable, use an owner-approved sending method compatible with the current SMTP adapter rather than weakening account protections. Google prefers OAuth-capable clients; torfun's website sign-in does not provide SMTP authorization. [Google app-password guidance](https://support.google.com/accounts/answer/185833?hl=en)

Google documents smtp.gmail.com with port 465 for SSL/TLS or 587 for TLS and full-address/app-password authentication in its [SMTP app setup guidance](https://knowledge.workspace.google.com/admin/gmail/send-email-from-a-printer-scanner-or-app?hl=en). Confirm the selected account's policy and sending limits before production use; no universal quota is assumed here.

## 3. Verify a user's receiving address

1. Sign in as a **BD officer** and open **/settings**. Use a test recipient who agrees to receive these messages. The current service checks officer access; an admin session is not a substitute.
2. Enter the receiving email address and request verification. It may differ from the login address.
3. Confirm the verification message arrives and inspect the sender and link destination. Check spam/quarantine if needed.
4. Open its link while signed in to the same torfun account and complete confirmation. The current token is user-bound, single-use, and expires after **30 minutes**. Request a fresh link if expired or already consumed.
5. Confirm Settings shows the destination as verified. Enable **Email** for the desired event types and save the filters.

Verification email is sent directly during the request; it does **not** depend on the procurement-alert worker. This gives a separate check of sender configuration and receipt. Requests are throttled, so investigate a failure rather than repeatedly requesting messages.

Email delivery defaults off. An existing verified address does not automatically opt the user into every event. Users can disconnect the destination or change preferences. See [Notifications](https://github.com/uzimpp/torfun/wiki/Notifications).

## 4. Enable production alert processing

Procurement alert delivery requires the notification worker, even after email verification succeeds. A trusted scheduler must call **POST /api/internal/notifications/run** every minute with the matching **X-Notification-Worker-Token** header. The worker token is separate from SMTP credentials and user/admin sessions.

Use the [Deployment and Operations guide](https://github.com/uzimpp/torfun/wiki/Deployment-and-Operations) for environment configuration. Development's NOTIFICATION_POLL_MS polling is not proof that production scheduling exists.

The [existing GCP helper](https://github.com/uzimpp/torfun/blob/main/scripts/configure-notifications-gcp.py) defaults to a read-only plan. Its --apply mode updates runtime/secrets and leaves the schedule paused; it does not deploy application code or resume scheduling. It expects both email and LINE settings, so it is not an email-only installer. Review the plan and verify configuration before enabling the intended schedule.

## 5. Acceptance checks

| Check | Expected evidence |
| --- | --- |
| Configuration loaded | Email channel is available in Settings |
| SMTP send and receipt | A requested verification email arrives at the consenting test address |
| Verification completed | The intended BD officer's destination shows verified |
| Preferences saved | Desired email events and filters are enabled |
| Worker active | Production scheduler successfully invokes the intended worker endpoint |
| Alert received | A genuinely eligible procurement event produces an email at the verified destination |
| Operational visibility | Administrator can inspect failures/retries at /admin/notifications |

Use real eligible stored procurement evidence under normal notification rules. Do not seed procurement records or invent a status change for a test. Adding email does not resend old alerts. SMTP acceptance does not prove inbox delivery or that a person read the message; check actual receipt separately.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Email shown unavailable | SMTP_HOST and SMTP_FROM loaded by the active API process/revision |
| Verification send fails | SMTP host/port, authentication, authorized From address, connectivity, TLS, and provider account status |
| Gmail authentication fails | Full sender username and permitted app password; account/security policy and revoked credentials |
| Message accepted but absent | Spam/quarantine, recipient spelling, provider suppression/bounce information, and sender-domain authentication |
| Verification link points to localhost | WEB_APP_URL must be the public web origin for remote users; restart/redeploy after correction |
| Link expired or rejected | Same signed-in officer account, fresh unused token, and the 30-minute window |
| Verification works but alerts do not | Event/channel preferences, verified destination, saved filters, genuine eligibility, and worker execution |
| Repeated alert failures | Inspect /admin/notifications, resolve the cause, then use supported retry controls |
| Sender worked before a Google password change | Google revokes app passwords on account-password changes; owner must replace the application credential and update API configuration |

Queued alert deliveries recheck current preferences and eligibility. Retries are bounded to five attempts within 24 hours. Do not compensate with duplicate manual sends. For verification-send failures, investigate the configuration/request failure separately from the alert delivery queue.

## Credential rotation and handover

Record the sender owner, provider hostname/port, From address, environment, secret names/versions, scheduler job, and verification date in the private operations record. Never put SMTP passwords, verification tokens, recipient addresses, or raw credential-bearing logs into this public wiki.

Coordinate credential replacement with the active API revision and repeat verification plus real alert delivery checks. Google app-password revocation behavior is described in the [account guidance](https://support.google.com/accounts/answer/185833?hl=en).

## Project references

- [SMTP adapter and TLS behavior](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/notifications/email.ts)
- [Verification service](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/notification.service.ts)
- [Email verification and worker routes](https://github.com/uzimpp/torfun/blob/main/apps/api/src/routes/notifications.ts)
- [Validated environment schema](https://github.com/uzimpp/torfun/blob/main/apps/api/src/config/env.ts)
- [Notification rules](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#notifications)
- [Administrator Guide](https://github.com/uzimpp/torfun/wiki/Administrator-Guide)
- [LINE OA Administrator Setup](https://github.com/uzimpp/torfun/wiki/LINE-OA-Administrator-Setup)

---
Maintenance responsibility: **Site administrators, deployment owners, mail account/domain owners, and notification maintainers**. Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5) and the official Google guidance above. This documents setup; no credentials, account settings, deployment, or email delivery were changed or tested by publishing it. [Wiki maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
