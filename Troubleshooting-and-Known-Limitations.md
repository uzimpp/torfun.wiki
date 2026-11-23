## Diagnose by symptom

| Symptom | Likely explanation | Supported next step |
| --- | --- | --- |
| Search asks for sign-in | The public search page cannot read authenticated results | Sign in, preserving the search URL |
| Search has no rows | Filters, publication visibility, incomplete ingestion coverage, or no matching records | Clear filters; ask an administrator to inspect Run outcomes and sources |
| A TOR returns 404 | It is missing, held, removed, or otherwise unavailable to the account | Check the project ID; administrators inspect the underlying record and moderation history |
| Match is unavailable | No approved Company context, missing evidence, no structured TOR qualifications, or all-unknown checks | Inspect Company membership and clause evidence; unavailable differs from 0% |
| Match is 0% | At least one clause is not_met, or announced budget is outside the Company's bid range | Read the failed clause and original TOR; correct inaccurate Company evidence |
| Company join remains pending | Manager approval is still required | Contact the actual Company Manager; a pending request grants no evidence access |
| Company creation returns a conflict | The TIN already exists, or another membership invariant blocks the action | Search the existing Company and request to join; ask an administrator about legacy duplicate-TIN conflicts |
| Starting a Run returns 409 | A Run is already live or another state conflict applies | Inspect Run operations before starting again |
| Run stops after 403/429 | e-GP refused a request; the ingestion gate latched | Inspect the log and stop reason; do not retry around the refusal |
| A Run stops while editing locally | The API watcher restarted the process | For a future Run, use dev:stable inside apps/api |
| Source PDF cannot open | Upstream download failure, missing archive/member evidence, or changed source availability | Inspect the error and stored source metadata; preserve the summary as unverified evidence |
| Email/LINE alert is absent | Disabled preference, unverified destination, filters, duplicate suppression, missing provider config, or worker failure | Follow the [notification checks](https://github.com/uzimpp/torfun/wiki/Notifications); administrators inspect delivery failures |

## Vertex AI credentials

| Failure text | Check |
| --- | --- |
| invalid_grant or reauth related error | Re-run the documented application-default impersonation login |
| iam.serviceAccounts.getAccessToken denied | Confirm the owner granted impersonation to the intended developer account |
| aiplatform.endpoints.predict denied | Confirm the correct service-account identity and Vertex permission; use impersonation locally |
| Invalid JWT or bad key path | Check unexpected GOOGLE_APPLICATION_CREDENTIALS or GOOGLE_SERVICE_ACCOUNT_JSON overrides against the setup guide |

Use the [README credential procedure](https://github.com/uzimpp/torfun/blob/main/README.md#vertex-ai-access). Keep tokens, credential JSON, and environment contents out of reports.

## Interpretation and upstream limits

- **Coverage is incomplete by design and dependency.** Only registry agencies and admitted e-bidding records are processed; history advances across Runs. A feed can omit entries beyond the items it returns, and such truncation is logged. Search results are not a complete government tender register.
- **Documents are not retained.** Opening a source PDF needs another upstream archive download. Failed analysis is not automatically retried from a stored archive.
- **Matching has limits.** Structured checks compare recorded evidence. Legal qualifications, industry suitability, delivery capacity, unsupported conditions, and unknown evidence still require human review. Older unstructured analyses can remain unscored.
- **Upstream authorization detail is missing.** The repository describes research authorization but does not record its full limits. The gate and refusal behavior must not be weakened to compensate for missing documentation.
- **On-demand source downloads are outside the Run gate.** Current TorService.source calls the downloader directly, so concurrent downloads can overlap a Run. This implementation gap is recorded in the pipeline reference. Do not use it as a bypass.

## Documentation gaps checked at this baseline

| Older claim or missing material | Current interpretation |
| --- | --- |
| Some architecture text calls matching a placeholder | Current qualification-match.ts implements clause checks, budget decisions, and scoring |
| Older web documentation describes search as admin-only | Current fetchProjects calls /api/tors; the administrator ingestion index remains a separate surface |
| Glossary describes TIN as optional | Current Company creation requires a 13-digit TIN and enforces uniqueness |
| Glossary describes the Source Registry as fixed | Current API exposes source management; coverage changes still need a product decision |
| Some architecture/API descriptions give a 30-day refresh window | Current security documentation distinguishes a 7-day idle refresh window from the 30-day absolute session limit |
| Code cites ADR numbers but docs/adr is absent | Treat historical citations as unresolved documentation; do not invent their original context or consequences |
| Endpoint tables describe an older baseline | Route files and shared schemas govern newer notification, qualification, and other interfaces |

These differences are documented here without changing repository files. They are not new product decisions. Verify behavior against the source baseline before copying older prose into another page.

## Report an actionable problem

Provide the route, expected and observed behavior, approximate time in Asia/Bangkok, project ID or Run ID if relevant, and the redacted failure stage/message. Do not publish Company-confidential evidence. Use the [repository issue tracker](https://github.com/uzimpp/torfun/issues) for ordinary bugs and the private route in [Security and Data Handling](https://github.com/uzimpp/torfun/wiki/Security-and-Data-Handling) for vulnerabilities.

Sources: [pipeline reference](https://github.com/uzimpp/torfun/blob/main/docs/ingestion-flow.md), [TOR service](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/tor.service.ts), [matching](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/qualification-match.ts), [API client](https://github.com/uzimpp/torfun/blob/main/apps/web/src/lib/api.ts), [Company API](https://github.com/uzimpp/torfun/blob/main/docs/api.md#vendor-record), [security](https://github.com/uzimpp/torfun/blob/main/SECURITY.md).


---
Maintenance responsibility: **Relevant feature maintainers; site administrators for operational incidents** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
