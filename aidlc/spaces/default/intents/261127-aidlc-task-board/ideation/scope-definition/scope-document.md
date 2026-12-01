# Scope Definition

## Sources

- The confirmed answers in `scope-definition-questions.md`, cited as [Q1] to [Q7].
- The upstream `intent-statement` from Intent Capture, cited as "intent-statement".
- The upstream `feasibility-assessment` from Feasibility & Constraints, cited as "feasibility-assessment".
- The upstream `constraint-register` from Feasibility & Constraints, cited by constraint id (TC-1 to TC-6, OC-1, OC-2, RC-1 to RC-3).
- The workflow-selected scope `mvp`. [scope]

Where an answer in this stage supersedes an earlier one, the later answer governs: [Q7] settles the relationship between the plan choice [Q3] and the must-have list [Q1], and narrows [Q3] for the first version.

## Minimum Viable Scope

The smallest first version that delivers value is a board on which a team member can see, without opening any files, which phase and stage each piece of work is in and what is waiting for approval (intent-statement, success metric).

Five capabilities make up that version, and all five come from the must-have list [Q1]. Choosing an AI-DLC plan per piece of work was considered for this version and moved out of it: [Q7] places it in a later version, so the first version carries one fixed list of AI-DLC phases and stages. That list is still the real AI-DLC lifecycle, not an invented one; what waits is the ability to vary it per piece of work.

| # | Capability | Source |
|---|-----------|--------|
| 1 | A board that shows each piece of work by its AI-DLC phase and stage, against one fixed built-in list of AI-DLC phases and stages | [Q1], [Q7] |
| 2 | Demo data, so the board can be tried straight away | [Q1] |
| 3 | Creating, editing and moving pieces of work by hand | [Q1] |
| 4 | Units of work under a piece of work, each with its own stages | [Q1] |
| 5 | Approval gate status per stage (waiting, approved, changes requested), recorded by the requester | [Q1] |

## In Scope — First Version

- The five capabilities listed above. [Q1], [Q7]
- A board used by one person, the requester, running locally on a single developer machine. (feasibility-assessment; TC-3, TC-4)
- Hand-entered content only: every piece of work, every unit of work and every approval status is typed in by the user. (intent-statement; TC-2)
- Demo data containing no confidential and no personal data. (RC-2)

## Out of Scope — First Version

These boundaries were confirmed by the user and are scope decisions, not unresolved risks.

| Excluded | Source |
|----------|--------|
| Writing into `aidlc/` or changing AI-DLC progress in any way; the board is read-only toward AI-DLC | intent-statement, TC-2 |
| Pre-filling the board by reading `aidlc-state.md` | intent-statement |
| Notifications of any kind, including a notification when a piece of work waits for approval | intent-statement |
| Multi-user access, hosting and authentication | feasibility-assessment, TC-5 |
| Jira's general-purpose features such as sprints, custom workflows, time tracking and reports | intent-statement |
| Multiple organisations, sign-up and billing | intent-statement |

## Wanted in a Later Version

Named by the user as wanted but able to wait.

- A history of changes to each piece of work. [Q2]
- Filtering and searching the board. [Q2]
- Each piece of work chooses an AI-DLC plan, and that plan decides which stages the board shows for it. [Q3], [Q7]

## Not Requested

Exporting or printing a status summary was offered as a later-version option and was not chosen. [Q2] It is recorded here as not requested rather than excluded: nothing was said against it.

## Sequencing Principle

Value first: build the smallest board that shows where work stands, then grow it. [Q5] Risk-first and dependency-first ordering were offered and not chosen. [Q5]

The dependency chain the backlog follows is: the board with its pieces of work and stages first, then units of work under them, then approval gate status on the stages. [Q4]

Demo data sits immediately after the board itself, ahead of hand authoring. With a fixed built-in stage list [Q7] the board can be filled and looked at before anything can be typed into it, so this is the earliest point at which the success measure can be tried at all.

## Value Stream Map

| Capability | Customer outcome |
|-----------|------------------|
| Board by phase and stage | A team member sees where each piece of work stands in the lifecycle. (intent-statement) |
| Demo data | The board can be tried immediately, with no setup, by anyone who opens it. [Q1] |
| Manual create, edit and move | The board can reflect reality with no integration and no automated data source. (TC-2) |
| Units of work with their own stages | Work that repeats stages per unit becomes visible, which general-purpose trackers cannot represent. (intent-statement) |
| Approval gate status | What is waiting for approval, and what was approved, is visible on the board. (intent-statement) |

## Scope Against Time and Resources

There is no fixed deadline and no fixed budget. (OC-1) No capability is tied to a fixed date. [Q6] No organisational blockers are known. (OC-2) No formal regulation or standard applies. (RC-1)

With no deadline to protect the boundary, the feasibility-assessment names scope growth beyond the confirmed boundaries as a risk. The "Out of Scope" table above is the boundary that risk is measured against.

## Success Measure for This Scope

The first version succeeds when a team member can tell, in under one minute and without opening any files, which stage each piece of work is in and what is waiting for approval. (intent-statement) It is measured by hand on a board of about 20 items, with no automated measurement; this limitation is an accepted known risk. (intent-statement)

## Assumptions & Open Questions

None.
