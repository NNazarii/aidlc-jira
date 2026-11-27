# Intent Capture Questions

## Sources

- [desc] Initial description: "Build a web-based task tracker for teams working with the AWS AI-DLC framework. Existing trackers like Jira do not understand AI-DLC: its phases, stages, units of work and approval gates. I need a board that mirrors those concepts so a team can see where each piece of work stands in the lifecycle. Write all artifacts in English; speak to me in Ukrainian."
- [scope] Workflow-selected scope: `mvp`.

## Q1. [Product owner] Core problem

You said existing trackers such as Jira "do not understand AI-DLC". Which concrete gaps hurt the team most today? (select all that apply)

- A. Nobody can see which lifecycle phase and stage each piece of work is currently in
- B. Approval gates (who approved what, what is waiting for approval) are invisible in the tracker
- C. Units of work (and their per-unit stages) cannot be represented without awkward workarounds
- D. Not yet defined

X. Other (please specify)

[Answer]: A, B, C

## Q2. [Product owner] Who is the customer

Who will use this tracker first?

- A. Internal: my own team, on our own AI-DLC projects
- B. External: other teams or organisations adopting AWS AI-DLC
- C. Both: our team first, then other teams
- D. Not yet defined

X. Other (please specify)

[Answer]: C

## Q3. [Product owner] What success looks like

How will you know the first version succeeded?

- A. A team member can tell, in under one minute and without opening any files, which stage each piece of work is in and what is waiting for approval
- B. Every approval gate of an active piece of work is visible and its status (waiting / approved / changes requested) is correct on the board
- C. A stated number of teams or projects actually use the board for real work (please give the number)
- D. Not yet defined

X. Other (please specify)

[Answer]: A

## Q4. [Product owner] Why now

What triggered this initiative?

- A. Pain on our own current AI-DLC project (Jira does not fit how we work)
- B. An opportunity: growing adoption of AI-DLC with no tooling that mirrors it
- C. A demo, hackathon or learning exercise
- D. Not yet defined

X. Other (please specify)

[Answer]: B

## Q5. [Product owner] Who uses the board

Which roles will look at or act on the board? (select all that apply)

- A. Developers working on units of work
- B. Tech lead or architect
- C. Product owner or whoever gives the approvals at gates
- D. Engineering manager or other observers who only want status
- E. Not yet defined

X. Other (please specify)

[Answer]: A, B, C, D

## Q6. [Product owner] Who decides scope and priority

Who decides what goes into this tracker and in what order?

- A. You alone
- B. You together with a tech lead
- C. The whole team, by agreement
- D. Not yet defined

X. Other (please specify)

[Answer]: A

## Q7. [Delivery] Communication and reporting

Is there a reporting cadence or notification the board must support in the first version?

- A. None: the board itself is the status report
- B. A regular status summary for stakeholders (for example weekly)
- C. A notification when a piece of work is waiting for someone's approval
- D. Not yet defined

X. Other (please specify)

[Answer]: C

## Q8. [Product owner] What this first version leaves out

What should the first version NOT do? (select all that apply)

- A. Replace Jira's general-purpose features (sprints, custom workflows, time tracking, reports)
- B. Run or drive AI-DLC stages itself (it only shows where work stands)
- C. Let people change AI-DLC progress from the board (the board is read-only with respect to AI-DLC)
- D. Handle multiple organisations, sign-up and billing
- E. None: leave nothing out yet

X. Other (please specify)

[Answer]: A, D

## Q9. [Product owner] Where the board's data comes from

For the board to "mirror" AI-DLC, which of these should be true about its data?

- A. The board shows what AI-DLC itself has recorded for the project (the board follows AI-DLC)
- B. People enter and update work on the board by hand (the board is its own source of truth)
- C. A mix: AI-DLC's recorded progress plus hand-entered extra information
- D. Not yet defined

X. Other (please specify)

[Answer]: C

## Q10. [Product owner] Relationship between the board and AI-DLC records (follow-up to Q9 and Q8)

The review found it unsettled whether the board only reads AI-DLC progress or can change it, and what "hand-entered" covers. Your later answer: which statement holds for the first version?

- A. The board is read-only toward AI-DLC: it never writes into `aidlc/` and never changes AI-DLC progress. In v1 every item is hand-entered by the user. Pre-filling the board from `aidlc-state.md` is an explicitly deferred idea, not v1 scope.
- B. The board may write progress back into AI-DLC records
- C. Not yet defined

X. Other (please specify)

[Answer]: A

## Q11. [Product owner] Notifications in the first version (follow-up to Q7)

The review found that the approval-waiting notification had no recipient, channel or timing. Your later answer: what happens to notifications in the first version?

- A. Drop notifications from the first version and record them as out of scope for v1
- B. Keep them and specify recipient, channel and timing
- C. Not yet defined

X. Other (please specify)

[Answer]: A

## Q12. [Product owner] Measuring the success metric (follow-up to Q3)

The review found the one-minute metric has no stated scale or measurement method. Your later answer: how is it handled?

- A. Accept as a known risk: the metric is measured by hand on a board of about 20 items
- B. Define a scale and an automated measurement now
- C. Not yet defined

X. Other (please specify)

[Answer]: A

## Q13. [Product owner] Audience of the first version (follow-up to Q2)

The review found it unclear whether the first version serves one team or several. Your later answer: who does the first version serve?

- A. One team only
- B. Several teams in one organisation
- C. Not yet defined

X. Other (please specify)

[Answer]: A

## Q14. [Product owner] Who records approval status on the board (follow-up to Q10 and Q1)

In the first version every item is hand-entered, yet making approval gates visible is a stated pain. The review asked how approval status gets onto the board. Who records it?

- A. Whoever gives the approval records it on the board
- B. Any team member records it on the board
- C. The requester records it on the board
- D. Not yet defined: leave it to be settled in requirements analysis

X. Other (please specify)

[Answer]: C

## Consolidated Summary Confirmation

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
