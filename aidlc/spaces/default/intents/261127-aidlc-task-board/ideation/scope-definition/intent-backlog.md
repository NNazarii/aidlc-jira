# Intent Backlog

## Sources

- The confirmed answers in `scope-definition-questions.md`, cited as [Q1] to [Q7].
- The `scope-document` produced by this stage, which holds the in/out boundary these items sit inside.
- The upstream `intent-statement` from Intent Capture, cited as "intent-statement".
- The upstream `feasibility-assessment` from Feasibility & Constraints, cited as "feasibility-assessment".
- The upstream `constraint-register` from Feasibility & Constraints, cited by constraint id.

## Prioritisation Method

**MoSCoW** is used. Must-have and later-version items come directly from the user's own selections [Q1], [Q2], [Q7]; excluded items come from the confirmed boundaries in the intent-statement and the constraint-register.

WSJF and RICE were considered and not used: both need effort estimates or value scores, and neither exists at this point in the lifecycle. Inventing them would present guesses as evidence. Ordering instead comes from two things the user did state: the value-first sequencing preference [Q5] and the dependency chain [Q4].

## Backlog — Proto-Units

These are candidate units of work. They are capability-level only; how they are built is decided later in the lifecycle, and no technology is chosen yet (TC-6).

| ID | Proto-Unit | MoSCoW | Depends on | Order | Source |
|----|-----------|--------|-----------|-------|--------|
| PU-1 | AI-DLC plan and stage reference: a piece of work picks a plan, and that plan determines which phases and stages apply to it | Must | — | 1 | [Q3], [Q7] |
| PU-2 | Board view: every piece of work shown by the phase and stage it currently stands in | Must | PU-1 | 2 | [Q1], [Q4] |
| PU-3 | Manual authoring: create, edit and move pieces of work by hand | Must | PU-2 | 3 | [Q1] |
| PU-4 | Demo data: a ready-made board that can be tried with no setup | Must | PU-3 | 4 | [Q1] |
| PU-5 | Units of work: units sit under a piece of work, each carrying its own stages | Must | PU-2, PU-3 | 5 | [Q1], [Q4] |
| PU-6 | Approval gate status per stage (waiting, approved, changes requested), recorded by the requester | Must | PU-5 | 6 | [Q1], [Q4] |
| PU-7 | A history of changes to each piece of work | Should (later version) | PU-3 | — | [Q2] |
| PU-8 | Filtering and searching the board | Should (later version) | PU-2 | — | [Q2] |

## Ordering Rationale

The dependency chain the user confirmed is: the board with its pieces of work and stages first, then units of work, then approval gate status. [Q4] PU-1 to PU-3, then PU-5, then PU-6 follow that chain exactly.

PU-1 carries no value on its own; it exists because the board cannot show a stage list until a piece of work's plan determines which stages apply. [Q3], [Q7] It is therefore placed immediately before PU-2 rather than being deferred.

PU-4 is placed early, before the two heavier capabilities, because value-first sequencing [Q5] favours a board that can be looked at and judged as soon as there is something to look at. Its content is extended when PU-5 and PU-6 land, so that the demo board shows units and gate status too.

PU-7 and PU-8 are wanted but able to wait [Q2], so they sit outside the first version and carry no order number.

## Out of the Backlog

These are confirmed boundaries, recorded so that nothing in the list above drifts across them.

| Excluded | Source |
|----------|--------|
| Writing into `aidlc/` or changing AI-DLC progress | intent-statement, TC-2 |
| Pre-filling the board from `aidlc-state.md` | intent-statement |
| Notifications of any kind | intent-statement |
| Multi-user access, hosting, authentication | feasibility-assessment, TC-5 |
| Jira's general-purpose features (sprints, custom workflows, time tracking, reports) | intent-statement |
| Multiple organisations, sign-up, billing | intent-statement |

Exporting or printing a status summary was offered and not chosen [Q2]; it is absent from the backlog as not requested, not as excluded.

## Delivery Context

No item is tied to a fixed date [Q6], and there is no fixed deadline or budget (OC-1). The board is for one person on one machine in the first version (TC-3, TC-4), so no capacity or coordination constraints apply to this ordering.

## Assumptions & Open Questions

None.
