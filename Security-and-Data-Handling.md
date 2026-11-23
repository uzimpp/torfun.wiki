## Read the maintained security record

[SECURITY.md](https://github.com/uzimpp/torfun/blob/main/SECURITY.md) describes implemented controls, thresholds, verification, and known limits. It is not an independent audit or an ASVS certification. The wiki summarizes the model and links to evidence rather than copying a changing controls table.

## Access model

- Every self-registration creates a Business Development Officer. Administrator access is granted, never self-claimed.
- Company membership is approved. A directory match or a pending request grants no Company evidence access.
- Company Managers govern their own Company's membership and settings; this standing is separate from the two global roles.
- The API resolves Company scope from the stored account on each request. It does not trust a caller-supplied Company ID to choose confidential evidence.
- Officers see the published, allowed procurement audience. Held or unpublished records are excluded, and hidden records can appear as 404.

## Sessions and browser protections

Current security documentation specifies a 15-minute access JWT, rotating refresh tokens with a 7-day idle window, and a 30-day absolute session lifetime. Cookies are httpOnly and secure in production. Session revocation applies to logout, refresh-token reuse, account disable, role changes, and password changes.

The application uses explicit CORS origins, an Origin check for unsafe requests, security headers, credential throttling, route limits, input schemas, and credential-redacted logging. Read SECURITY.md for exact values and remaining gaps. The web CSP still permits unsafe-inline scripts; this is documented rather than described as a completed nonce policy.

## What data goes where

| Data | Handling |
| --- | --- |
| Procurement feed, timeline, TOR content | Public upstream evidence with application visibility rules |
| Archive and PDF bytes during ingestion | Held in memory; not permanently stored as document files |
| Archive identifiers and document roles | Stored so the original main TOR can be retrieved again on demand |
| Company qualifications and match evidence | Company-confidential; available only through approved Company scope; private, no-store responses |
| Personnel qualification roster | Role, experience years, degree, and certificate names; no employee names, identifiers, contact details, or document uploads |
| Password and refresh-token hashes | Secret authentication material; never serialized as normal application data |
| Email and LINE destinations | Account-linked notification contact data; do not expose them in public documentation or screenshots |

**Gemini receives the procurement PDF during ingestion. Company-confidential qualification evidence stays in the application and is compared by the matching service.** An AI summary is still unverified output; a person checks the source before bidding.

## Upstream and document safety

Ingestion uses a single request gate, politeness delays, a one-Run lease, refusal stopping, and archive limits. The protected process5 search is not used and CAPTCHA workarounds are prohibited. Research-authorization details and the on-demand-source gate gap remain documented in [known limitations](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations).

Do not publish production secrets, Company evidence, member identities, verification links, tokens, or raw environment dumps while reporting a problem. Use real ingestion evidence for product examples only when it is suitable for public display and personal/Company details have been removed.

## Vulnerability reporting and evidence

Follow [Reporting a vulnerability](https://github.com/uzimpp/torfun/blob/main/SECURITY.md#reporting-a-vulnerability): use a private repository security advisory or contact the maintainers privately. Do not disclose an exploitable vulnerability in a public issue or wiki edit.

- [Threat model](https://github.com/uzimpp/torfun/blob/main/docs/threat-model.md)
- [Penetration-test report and scope](https://github.com/uzimpp/torfun/blob/main/docs/pentest/REPORT.md)
- [SAST and dependency evidence](https://github.com/uzimpp/torfun/blob/main/docs/sast-and-dependencies.md)
- [ZAP findings and triage](https://github.com/uzimpp/torfun/blob/main/docs/zap-triage.md)
- [Security CI workflow](https://github.com/uzimpp/torfun/blob/main/.github/workflows/security.yml)

Evidence has a date and scope. Passing tests and scans do not establish the absence of vulnerabilities or certify later deployments.


---
Maintenance responsibility: **Security and API maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
