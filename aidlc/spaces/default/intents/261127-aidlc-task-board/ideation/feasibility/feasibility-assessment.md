# Feasibility Assessment

Sources: the confirmed answers in `feasibility-questions.md` (cited as Q1 to Q10) and the upstream `intent-statement` from Intent Capture (cited as "intent-statement"). Judgements marked "hypothesis" are the architect's reading, not confirmed facts. Q9 and Q10 supersede the earlier Q3, Q6 and Q7 answers where they differ.

## Initiative Summary

A web-based task tracker whose board mirrors AWS AI-DLC phases, stages, units of work and approval gates, so a team can see where each piece of work stands (intent-statement). The first version is read-only toward AI-DLC, and every item and approval status is entered by hand (intent-statement). In the first version the board runs locally on a single developer machine and is used by one person, the requester (Q9).

## Technical Viability

| Area | Finding | Basis |
|------|---------|-------|
| Integrations | None are required in the first version. A Jira import and a company login were considered and deferred. | Q2, Q8 |
| Data source | Items and approval status are hand-entered; the board never reads or writes AI-DLC records in the first version. | intent-statement |
| Users | One person, the requester, uses the board. Multi-user access is deferred to a later version. | Q9 |
| Hosting | The first version runs locally on a single developer machine. Hosting is deferred to a later version. | Q9 |
| Access control | Authentication is deferred to a later version. | Q9 |
| Technology | The team has no stated preference, so the technology is open. | Q1 |

Overall assessment (hypothesis): technically feasible with low technical uncertainty, because the first version has no integrations, a single user, local running and hand-entered data.

## Risk Analysis

- With no technology preference (Q1), the first technology choice has no team-skill basis to rest on yet (hypothesis).
- With no fixed deadline or budget (Q4), scope growth beyond the confirmed boundaries is a risk (hypothesis).
- Success is measured by hand on about 20 items with no automated measure (intent-statement), so a result that looks good may not hold at larger sizes (hypothesis).

## Regulatory View

No formal regulation or standard applies to the first version (Q3). The first version contains demo data only, with no confidential and no personal data, so no data-protection controls are required in this version (Q10).

## Organisational View

No blockers are known (Q5), and there is no fixed deadline and no fixed budget (Q4). The first version needs no hosting (Q9).

## Deferred to a Later Version

These are scope decisions, not unresolved risks (Q9):

- Multi-user access
- Hosting
- Authentication

## Assumptions & Open Questions

None.
