## The problem

Finding a government software contract means discarding many unrelated announcements, opening Thai-language documents, checking bidder qualifications, and deciding whether enough time remains to prepare a bid. torfun brings those checks into one workflow.

## Scope

The product focuses on **Thai government software procurement using e-bidding**. Discovery reads e-GP draft-TOR and invitation announcements from the Source Registry. It does not determine whether work is software from the project title. Goods-category admission narrows retrieval; Gemini reads the TOR to classify the work, with uncertain results held for review.

Coverage depends on configured agencies, feed availability, Discovery history progress, and successful document reading. An empty result is not proof that no suitable tender exists anywhere in e-GP.

## People and responsibilities

| Person | Responsibilities |
| --- | --- |
| Business Development Officer | Search published procurements, record Company evidence, inspect matching reasons, save favorites, configure alerts, and verify original documents before bidding |
| Company Manager | A BD officer with authority inside one Company to approve membership and manage Company settings; this is not an additional global role |
| Site Administrator | Manage accounts, ingestion, Source Registry, failures, held records, publication reports, and delivery operations |

Self-registration always creates a BD officer. Administrator access is granted. Company membership requires creating a Company or an approved join request.

## Typical journey

1. Sign in and create or request membership in the correct Company.
2. Record qualifications and past work.
3. Search procurements and narrow by agency, budget, dates, status, and analysis fields.
4. Open a TOR, inspect the summary and qualification checks, then open the original PDF.
5. Save relevant procurements and enable the alerts needed for follow-up.
6. Make the bid decision outside torfun using verified source information.

## Boundaries

A score supports prioritization; it is not a procurement authority's eligibility decision. torfun does not submit a bid or guarantee an award. AI output is a summary. Missing or uncertain evidence remains visible as uncertainty.

Procurement Status is the agency's lifecycle. State and Outcome describe torfun's processing. Publication removal is a separate moderation decision. See [How Ingestion Works](https://github.com/uzimpp/torfun/wiki/How-Ingestion-Works).

## Further reading

- [Product intent and guardrails](https://github.com/uzimpp/torfun/blob/main/AGENTS.md)
- [Domain glossary](https://github.com/uzimpp/torfun/blob/main/GLOSSARY.md)
- [Requirements and implementation deviations](https://github.com/uzimpp/torfun/blob/main/docs/SRS.md)
- [BD Officer Guide](https://github.com/uzimpp/torfun/wiki/BD-Officer-Guide)


---
Maintenance responsibility: **Product maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
