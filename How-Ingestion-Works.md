## Stages and evidence

A **Run** coordinates Discovery, project-detail admission, Retrieval, and Analysis. The three product stages work side by side, while ingestion requests to e-GP share one gate. Analysis calls Vertex AI and can overlap site activity.


**Procurement flow:** e-GP feed → Queued Procurement → project-detail admission → timeline and Archive → Gemini reads TOR → published result or explicit Outcome.

**Discovery** asks the RSS feed for one Source Registry agency, one announcement type (B0 draft TOR or D0 invitation), and one day per request. It admits e-bidding records without tombstones and stores them from feed evidence immediately. The title is never consulted. Days since the previous completed sweep come first; a bounded share of the past year follows. The current historical allowance is 60 feed requests per Run over a 365-day window.

**Project-detail admission** reads procurement detail and its goods category. An out-of-scope category stops normal retrieval. In-scope records obtain the actual budget year and, for relevant drafts, the comment deadline. Budget year stays unknown until read, never guessed.

**Retrieval** reads the announcement timeline (greenBook), archive lookup, and archive download. Never-read procurements are prioritized; previously read records are checked oldest-first. A timeline refresh avoids another archive/model read unless the invitation moved; that re-read focuses on the invitation.

**Analysis** identifies and reads candidate TOR PDFs, assigns document roles, extracts a summary and qualifications, and decides an Outcome. Low-confidence, mixed, or partial reads require review. Failures are logged instead of silently discarded.

## State, Outcome, and Procurement Status

| Dimension | Question it answers |
| --- | --- |
| State | Where is torfun processing? Queued, Processing, Completed, or Failed |
| Outcome | What happened? For example, tor_analysed, needs_review, out_of_scope, no_tor_package, no_tor_in_archive, analysis_failed, error, or abandoned |
| Procurement Status | Where is the procurement in the agency's own lifecycle? |
| Publication removal | Has administrator moderation hidden the TOR from ordinary publication? |

No TOR package is a legitimate upstream finding, even when the coarse processing State is Failed. It is different from a network failure. Officer visibility is narrower than the full administrator queue.

## The gate and stopping

Priority tiers are **new_day → detail → fresh → refresh → history**, with FIFO ordering within a tier. One site section runs at a time and the politeness delay follows. A 403 or 429 latches ingestion access for the rest of the Run. Administrator stop, lost lease, repeated unanswered requests, or an unexpected HTML response can also stop the Run. Archives already held can finish Analysis; untouched queued work remains queued.

No general per-Run volume cap exists. Do not parallelize around the gate, retry past a refusal, call the protected process5 search, or add CAPTCHA workarounds. The project operates under research authorization whose detailed limits are not recorded in the repository.

## Retention and an important implementation gap

Archives and PDF bytes are held in memory, not retained as permanent files. Stored archive identifiers and member roles allow an on-demand source request to retrieve the PDF again. Analysis failures are not automatically retried from a stored archive.

**The on-demand source download currently calls downloadArchive outside the ingestion Run gate.** It can overlap a Run or another source download. This is a documented implementation gap, not a supported way to bypass upstream controls. See [Troubleshooting and Known Limitations](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations).

Sources: [detailed pipeline reference](https://github.com/uzimpp/torfun/blob/main/docs/ingestion-flow.md), [Discovery](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/egp/discovery.ts), [detail admission](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/egp/detail-turn.ts), [gate](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/egp/site-gate.ts), [source download](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/tor.service.ts).


---
Maintenance responsibility: **Ingestion maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
