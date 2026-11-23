## Purpose and source of truth

The wiki helps people use, operate, and understand torfun. The repository keeps the detailed requirements, executable contracts, diagrams, migration scripts, and security evidence.

Use the source code and schemas to resolve disagreements about implemented behavior. Use the SRS and product decisions to explain intended behavior; label a requirement as planned or incomplete when it is not implemented. Historical ADR citations are not substitutes for missing ADR documents.

## Responsibility by subject

These are role-based maintenance responsibilities, not assignments of named people.

| Subject | Responsible maintainer role |
| --- | --- |
| Product scope and officer workflows | Product and web maintainers |
| Company evidence and scoring | API and product maintainers |
| Ingestion and administrator operations | Ingestion maintainers and site administrators |
| Notifications | Notification maintainers |
| Architecture, API, and schemas | Application and shared-schema maintainers |
| Setup and deployment | Developer experience and deployment maintainers |
| Security and data handling | Security and API maintainers |

Each subject page records a verification date, source commit, and responsible role. Update these when the page is reviewed. A source review is distinct from a live deployment test or delivery test.

## Update workflow

1. Identify the behavior change and the affected user, administrator, and developer pages.
2. Review the merged source, schemas, tests, and applicable requirements. Check the real role and Company boundaries.
3. Update the wiki procedure and its source links. For code changes, include the documentation impact in the normal pull-request review; publishing the wiki is a separate documentation action.
4. Verify routes, labels, examples, link destinations, and any diagrams or screenshots.
5. Update the reviewed date and commit, then save with a descriptive wiki edit message. Review the page's rendered result and history.
6. Update Home and the shared sidebar when adding or renaming a page; check incoming links before removing a page.

For a wiki-only correction, check rendered Markdown, links, and factual claims. Code checks are required when code changes, but this documentation process does not require changing application files.

## Page conventions

- Start with the task or concept a reader needs. Use steps for workflows and tables for comparisons.
- Use Procurement for the record and TOR for its document. Follow the [glossary](https://github.com/uzimpp/torfun/blob/main/GLOSSARY.md), noting current-code differences on the limitations page.
- Link to detailed repository references instead of keeping duplicate endpoint/configuration/control tables.
- Use absolute links between wiki pages so they work consistently from Home and individual page URLs.
- Distinguish AI extraction, stored Company evidence, and source-verified facts.
- Label examples as examples. Never seed or invent procurement evidence to make a screenshot look complete.
- Capture a current screenshot only when it can be obtained through an authorized environment; remove private data. Do not present a generated mockup as a verified product screenshot.
- Keep secrets, private Company data, contact destinations, and authentication links out of this public wiki.

## Review checklist

Before a release, confirm that sign-in, Company membership, search, TOR review, matching, alerts, Run control, and moderation instructions still match the implementation. Check deployment triggers and worker prerequisites. Revisit the [documentation gaps](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations) when their underlying source changes.

The initial wiki baseline is **main @ 28e7e52**, source-reviewed **23 November 2026**. No live application walkthrough, upstream ingestion Run, production rollout, or external notification delivery is claimed by that baseline.

[Home](https://github.com/uzimpp/torfun/wiki/Home) · [Repository documentation](https://github.com/uzimpp/torfun/blob/main/docs/README.md) · [Known limitations](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations)


---
Maintenance responsibility: **Documentation maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
