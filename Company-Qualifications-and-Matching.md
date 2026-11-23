## Create or join the correct Company

Use **/company-experiences** during onboarding and **/company** afterwards. Creating a Company requires its Thai registered name and a **13-digit TIN**; the current API prevents duplicate TINs. Finding a Company in the directory does not grant access to it.

A Company Manager approves join requests. Automatic approval applies only under the configured verified-email-domain rule, and public email-provider domains are excluded. The creator is the first manager. A Company with members must keep a manager; administrator recovery can promote an existing member when needed.

Members share Company qualification evidence and recorded work. Company management settings and membership decisions require manager authority.

## Record useful evidence

| Evidence | What to record |
| --- | --- |
| Registered capital | The Company's registered capital in THB |
| Bid budget range | Optional minimum and maximum announced procurement budgets the Company chooses to bid for |
| Company certificates | Name, standard, issuer, and validity date; record organization standards such as ISO/IEC or CMMI here |
| Personnel | Role, experience years, degree, and personal certificates; one entry represents one person for headcount checks |
| Experience | Client and work delivered, including work type and contract value where known |

Keep evidence accurate and current. The personnel roster is designed for qualification comparison without employee names, identifiers, contact details, or uploaded personnel documents.

## Read the checks before the percentage

| Check | Meaning |
| --- | --- |
| met | Recorded evidence satisfies the structured comparison |
| not_met | Recorded evidence fails that comparison |
| unknown | Evidence is missing, incomplete, unsupported, or needs manual source review |

The current matching service applies these rules:

- Any qualification marked **not_met** makes the overall score **0%**.
- An announced budget outside the Company's configured bid range also makes the score **0%**. The budget rule earns no points by itself.
- Otherwise, the score is the number of met qualifications divided by all extracted qualifications. Unknown checks earn no points.
- No qualifications, or all-unknown qualifications, have no score to rank. A missing Company context can also leave the score unavailable.

For example, three met checks and one unknown check produce **75%** if none fail and the budget rule does not fail. Three met checks and one failed check produce **0%**. All unknown checks produce **no score**, not proof of failure.

Certificate expiry, required personnel headcount, work type, and contract value can affect checks. Conditions the structured evidence cannot prove remain unknown and require reading the TOR. A score is never a bid-eligibility guarantee.

## Legacy and confidential data

Older TOR analyses without structured qualifications remain unscored. Updating Company evidence does not manufacture missing TOR evidence or trigger a synthetic upstream backfill. Gemini receives procurement PDFs during ingestion; Company evidence is compared by application code and stays out of those model calls.

Sources: [qualification schemas](https://github.com/uzimpp/torfun/blob/main/packages/types/src/qualification.ts), [matching implementation](https://github.com/uzimpp/torfun/blob/main/apps/api/src/services/qualification-match.ts), [Company API](https://github.com/uzimpp/torfun/blob/main/docs/api.md#vendor-record), [data handling](https://github.com/uzimpp/torfun/wiki/Security-and-Data-Handling).


---
Maintenance responsibility: **API and product maintainers** (role-based guidance; no individual assignment). Source-reviewed **23 November 2026**, against [main @ 28e7e52](https://github.com/uzimpp/torfun/commit/28e7e52e0c4892a3400b2c94454a824297f863b5). Repository review only; deployment and live-service checks are separate. [Documentation maintenance](https://github.com/uzimpp/torfun/wiki/Wiki-Maintenance).
