## Sign in and set up your Company

1. Open /register to create an account, or /login to sign in with a password or Google.
2. Complete the guided Company setup at /company-experiences. Search for your actual Company before creating another.
3. Request to join an existing Company. A pending request grants no access to Company evidence; wait for a Company Manager's approval unless the verified-domain rule approves you automatically.
4. Use /company to maintain Company evidence and past work. See [Company Qualifications and Matching](https://github.com/uzimpp/torfun/wiki/Company-Qualifications-and-Matching).

## Find procurements

Open **/search** or use a site search field. The search page itself is public, but retrieving TOR results requires sign-in. Current search uses GET /api/tors, with officer visibility; it does not require the administrator ingestion index.

Start with a few meaningful words, then use the available filters for agency, budget, procurement status, fiscal year, announcement/deadline dates, technology, or platform. Search criteria and page number are reflected in the URL so you can bookmark the query or share it with a colleague who has access.

A days-left filter uses **Thai calendar days**. A missing deadline cannot satisfy a deadline filter. A procurement's processing state is separate from the agency's procurement status. Verify whether bidding is actually open against the source announcement.

## Review one TOR

1. Open a result at **/tor/<projectId>**.
2. Read the agency, announced budget, procurement status, and deadline.
3. Read the AI summary and extracted scope as a guide to the document.
4. Inspect qualification checks and their evidence. A missing score is different from a zero score.
5. Open or download the original TOR and verify scope, mandatory qualifications, submission method, and deadline before deciding to bid.

The source PDF is retrieved from e-GP when requested; torfun does not keep the archive permanently. A summary may remain available when the upstream source is temporarily unavailable. Report the problem instead of treating the summary as a replacement.

## Keep track and report problems

Use the favorite control to save a visible procurement. Saved records appear at **/favorited**. Publication removal or a visibility change can make a saved record unavailable.

Use the TOR report action for an incorrect or unsuitable record. Select a reason and add supporting detail; the Other reason requires detail. Another pending report by the same person for the same TOR is rejected as a duplicate. Reporting alone does not hide a TOR: an administrator reviews it.

Configure alerts at **/settings** and read your inbox at **/notifications**. See [Notifications](https://github.com/uzimpp/torfun/wiki/Notifications).

## If results or scores are missing

Check sign-in, remove restrictive filters, and confirm Company membership and recorded evidence. Held, unanalysed, and removed records are excluded from the officer view. See [Troubleshooting and Known Limitations](https://github.com/uzimpp/torfun/wiki/Troubleshooting-and-Known-Limitations).

Sources: [search API client](https://github.com/uzimpp/torfun/blob/main/apps/web/src/lib/api.ts), [TOR service](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/tor.service.ts), [TOR reports](https://github.com/uzimpp/torfun/blob/main/apps/api/README.md#tor-reports).


---
Maintenance responsibility: **Product and web maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
