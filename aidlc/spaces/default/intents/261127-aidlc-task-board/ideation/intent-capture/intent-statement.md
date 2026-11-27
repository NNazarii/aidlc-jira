# Intent Statement

## Problem Statement

- Teams working with the AWS AI-DLC framework use general-purpose trackers such as Jira, and those trackers do not understand AI-DLC: its phases, stages, units of work and approval gates. [desc]
- Nobody can see which lifecycle phase and stage each piece of work is currently in. [Q1]
- Approval gates are invisible in the tracker: who approved what, and what is waiting for approval. [Q1]
- Units of work, with their per-unit stages, cannot be represented without awkward workarounds. [Q1]
- The requested product is a web-based task tracker whose board mirrors those AI-DLC concepts, so a team can see where each piece of work stands in the lifecycle. [desc]

## Target Customer

- The first version serves one team only: the requesting team on its own AI-DLC projects. [Q13]
- After the first version, other teams that adopt AWS AI-DLC are the intended next customers. [Q2]
- The pain they share is the loss of lifecycle visibility described in the Problem Statement. [Q1]
- The roles who will look at or act on the board are developers working on units of work, tech leads or architects, product owners or whoever gives approvals at gates, and engineering managers or other observers who only want status. [Q5]

## Success Metrics

- A team member can tell, in under one minute and without opening any files, which stage each piece of work is in and what is waiting for approval. [Q3]
- The metric is measured by hand on a board of about 20 items. [Q12]
- It has no automated measurement and no further scale; this is accepted as a known risk. [Q12]

## Initiative Trigger

- The trigger is an opportunity: AI-DLC adoption is growing and there is no tooling that mirrors it. [Q4]

## Initial Scope Signal

- Workflow-selected scope (workflow-selected): `mvp`. [scope]
- User-confirmed boundary: the board is read-only toward AI-DLC. It never writes into `aidlc/` and never changes AI-DLC progress. [Q10]
- User-confirmed boundary: in the first version every item on the board is hand-entered by the user. [Q10]
- User-confirmed boundary: the requester records the approval status of gates on the board by hand. [Q14]
- User-confirmed boundary: pre-filling the board by reading `aidlc-state.md` is an explicitly deferred idea, not part of the first version. [Q10]
- User-confirmed boundary: notifications, including a notification when a piece of work is waiting for approval, are out of scope for the first version. [Q11]
- User-confirmed boundary: the first version does not replace Jira's general-purpose features such as sprints, custom workflows, time tracking and reports. [Q8]
- User-confirmed boundary: the first version does not handle multiple organisations, sign-up or billing. [Q8]

## Assumptions & Open Questions

None.
