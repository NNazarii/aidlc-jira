# Feasibility Questions

## Q1. [Developer] Team tech stack and skills

Which technology does the team already know well enough to build and run a web application in?

- A. JavaScript or TypeScript (browser and server)
- B. Python
- C. Java or .NET
- D. No preference or not yet defined

X. Other (please specify)

[Answer]: D

## Q2. [Product owner] Systems the tracker must connect to (select all that apply)

The first version is hand-entered and read-only toward AI-DLC (intent statement). Does it still have to connect to anything?

- A. Nothing: the first version is stand-alone
- B. Jira, for example to import existing items
- C. A company login or identity provider (single sign-on)
- D. Not yet defined

X. Other (please specify)

[Answer]: B, C

## Q3. [Security] What data goes on the board and whether any rules apply

What kind of information will people put on the board?

- A. Internal work metadata only (titles, stages, statuses, names of team members); no regulation applies
- B. Also confidential business or customer information, but no formal regulation
- C. Information covered by a regulation or standard (please name it, for example SOC2, GDPR, data residency)
- D. Not yet defined

X. Other (please specify)

[Answer]: B

## Q4. [Product owner] Budget and timeline (select all that apply)

Which limits apply to the first version?

- A. No fixed deadline and no fixed budget
- B. A fixed deadline (please give the date)
- C. A cap on running cost, such as hosting (please give the amount)
- D. Not yet defined

X. Other (please specify)

[Answer]: A

## Q5. [Product owner] Organisational blockers (select all that apply)

Is anything outside the project likely to slow it down?

- A. Nothing known
- B. Competing priorities limit how much time the team has for this
- C. Hosting, tools or access need someone's approval first
- D. Not yet defined

X. Other (please specify)

[Answer]: A, D

## Q6. [AWS platform] Where the first version runs and what AWS is available

Where should the first version run, and is an AWS account available?

- A. On a developer machine only, no cloud hosting yet
- B. On an AWS account the team already has (which services to use is decided later)
- C. On another host, such as an internal server
- D. Not yet defined

X. Other (please specify)

[Answer]: A

## Q7. [Operations] How many people use it at once

How many people will use the board at the same time in the first version, which serves one team?

- A. Up to 10 people
- B. 11 to 50 people
- C. More than 50 people
- D. Not yet defined

X. Other (please specify)

[Answer]: A

## Q8. [Product owner] Integrations versus the first-version boundary (follow-up to Q2)

Your Q2 answer includes importing from Jira and a company login. The intent statement says the first version is stand-alone for one team, with every item hand-entered and the board read-only toward AI-DLC. A Jira import would mean some items are not hand-entered, and single sign-on is extra work for a one-team first version. Which holds for the first version?

- A. Neither: both are later ideas, and the first version stays stand-alone with hand-entered items
- B. A company login is in the first version; a Jira import comes later
- C. A Jira import is in the first version (items are then no longer all hand-entered); a company login comes later
- D. Both are in the first version

X. Other (please specify)

[Answer]: A

## Q9. [Product owner] Who uses the first version and where it runs (follow-up to Q6 and Q7)

Your later decision supersedes the earlier user-count and hosting answers. Which statement holds for the first version?

- A. The board runs locally on a single developer machine and is used by one person: the requester. Multi-user access, hosting and authentication are explicitly deferred to a later version, not unresolved risks.
- B. Several people must reach the board in the first version
- C. Not yet defined

X. Other (please specify)

[Answer]: A

## Q10. [Security] Data in the first version (follow-up to Q3)

Your later decision supersedes the earlier data answer. Which statement holds for the first version?

- A. The first version contains demo data only: no confidential and no personal data. No data-protection controls are required in this version.
- B. Confidential business or customer information is stored, so protection is needed
- C. Not yet defined

X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
