torfun helps a software house find Thai government software procurements it can credibly bid on. It discovers e-bidding announcements, reads TOR documents with Gemini, and compares structured bidder qualifications with the Company's recorded evidence.

**Start with your role**

| I want to… | Start here |
| --- | --- |
| Understand the product and its boundaries | [Product Overview and Scope](Product-Overview-and-Scope) |
| Find and review a procurement | [BD Officer Guide](BD-Officer-Guide) |
| Set up my Company and understand a score | [Company Qualifications and Matching](Company-Qualifications-and-Matching) |
| Receive alerts in the app, email, or LINE | [Notifications](Notifications) |
| Manage ingestion, accounts, and moderation | [Administrator Guide](Administrator-Guide) |
| Understand how procurements reach the app | [How Ingestion Works](How-Ingestion-Works) |
| Understand the technical design | [System Architecture](System-Architecture) |
| Run the project locally or contribute | [Developer Setup and Contribution](Developer-Setup-and-Contribution) |
| Find HTTP contracts and stored entities | [API and Data Reference](API-and-Data-Reference) |
| Release or operate the services | [Deployment and Operations](Deployment-and-Operations) |
| Diagnose a problem or check a limitation | [Troubleshooting and Known Limitations](Troubleshooting-and-Known-Limitations) |
| Understand security and confidential data | [Security and Data Handling](Security-and-Data-Handling) |
| Update these pages | [Wiki Maintenance](Wiki-Maintenance) |

## A procurement's journey

1. **Discovery** reads the e-GP announcement feed for draft TORs and invitations. A title never determines whether work is software.
2. **Retrieval** reads project details, the announcement timeline, and the document archive under the ingestion request gate.
3. **Analysis** has Gemini read TOR PDFs and extracts a summary and structured qualifications. Uncertain findings are held for administrator review.
4. A **Business Development Officer** searches published records, examines match evidence, and checks the original source before deciding whether to prepare a bid.

A **Procurement** is the record identified by e-GP's 11-digit project ID. A **TOR** is a document attached to it. A match belongs to a Procurement and a Company; it is not a universal score.

## Read the evidence

AI summaries and scores help prioritize review. Verify scope, qualifications, budget, and deadline against the original documents before committing to a bid. Missing evidence stays unknown.

The [repository documentation](https://github.com/uzimpp/torfun/blob/main/docs/README.md) contains the detailed requirements, architecture, data model, API reference, diagrams, and security evidence. The [glossary](https://github.com/uzimpp/torfun/blob/main/GLOSSARY.md) defines domain terminology. Some reference documents describe older baselines; the limitations page records differences checked against current code.

## Documentation baseline

Source-reviewed on **23 November 2026**, against [main at 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). This is a repository review, not a claim that a deployed environment or external delivery was tested. See [Wiki Maintenance](Wiki-Maintenance) for verification and ownership conventions.
