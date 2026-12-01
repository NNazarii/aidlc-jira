# User Flows

The core flows of the first version, at concept level. Each one maps to the
screens in `wireframes.md`.

## Sources

- The confirmed answers in `rough-mockups-questions.md`, cited as [Q1] to [Q8].
- The upstream `intent-statement` from Intent Capture, cited as "intent-statement".
- The upstream `scope-document` from Scope Definition, cited as "scope-document".
- The upstream `intent-backlog` from Scope Definition, cited by proto-unit id (PU-1 to PU-8).

## The Actor

One person: the requester, working alone on their own machine
(intent-statement; scope-document, In Scope). The roles named upstream
(developer, tech lead, product owner, observer) all read the same board in the
first version; no role separation exists yet, because multi-user access is out
of scope.

## What Is Never Derived

Every stage position and every gate status on the board is typed by a person
(intent-statement). No flow below infers one from another: advancing a stage
does not approve the stages behind it, approving a gate does not advance a
stage, and a unit's own stage and gate are independent of the piece of work's.
The board records what a human says happened.

## Flow 1: See where everything stands (primary)

This is the flow the success measure is about, so it is the one the design is
optimised for: it has no steps beyond opening the board.

```
Flow: Check status
Persona: anyone on the team
Trigger: opens the board
Steps:
  1. Board, populated -> reads the columns -> sees which phase each piece of
     work is in
  2. Board, populated -> reads a card -> sees the current stage, the active
     unit, the within-phase strip, the x/33 counter, and the attention marker
Success outcome: the reader can say which stage each piece of work is in and
  what needs attention, without opening anything
Error paths:
  - saved data unreadable -> the cannot-be-read screen -> nothing is discarded;
    the reader chooses to retry, start empty, or load the demo board, and the
    unreadable data is set aside under a dated name either way
```

Everything needed is on the card itself [Q1]. Opening a card is for detail, not
for status. Measured by hand on about 20 items (intent-statement).

The attention marker covers both `waiting` and `changes requested`, and it
fires on a unit's gate as readily as on the top-level one (wireframes, Screen
1), so "what needs attention" is answered without opening any card.

## Flow 2: Move a piece of work to the next stage

```
Flow: Advance a stage
Persona: the requester
Trigger: a stage has finished in the real AI-DLC workflow
Steps:
  1. Board -> clicks the card -> detail panel opens over the board
  2. Detail panel -> picks the new stage from the stage dropdown, which lists
     all 33 stages grouped by phase -> the stage line, strip, counter and
     stage list update, and the card moves column if the phase changed
  3. Detail panel -> closes -> the card on the board shows the new stage
Alternative first step (mouse only):
  1a. Board -> drags the card to another phase column -> the panel opens with
      the stage dropdown on the first stage of that phase
Success outcome: the card shows the new stage and the progress has moved
Error paths:
  - the drag is cancelled, or Escape is pressed, before a stage is picked ->
    the drag reverts, the card returns to its original column, nothing is
    recorded
```

The drag and the dropdown are the same operation [Q5]. The dropdown is the
keyboard path WCAG 2.1 AA requires [Q7]; because it spans every phase, it is a
full equivalent of a cross-phase drag and not a partial one.

Stages before the new one keep whatever status they already had. Nothing is
marked approved as a side effect of moving.

## Flow 3: Record an approval gate outcome

```
Flow: Record a gate
Persona: the requester
Trigger: an approval gate was answered in the real AI-DLC workflow
Steps:
  1. Board -> sees the "* waiting" or "! changes req." marker on a card ->
     clicks the card
  2. Detail panel -> picks approved, changes requested, waiting, or -- from the
     gate status control, either the top-level one or a unit's own
  3. Detail panel -> the stage list and the card marker update; the marker
     clears only when no gate anywhere on that piece of work needs attention
Success outcome: the stage carries its recorded outcome and the card marker
  reflects the whole piece of work
Error paths:
  - none: any gate status is valid on any stage, because the board records
    what a human says happened and never derives it
```

The board is read-only toward AI-DLC (intent-statement): nothing here changes
the real workflow, and the real workflow never changes this.

## Flow 4: Add a unit of work and move it along

```
Flow: Work with units
Persona: the requester
Trigger: the piece of work reaches Construction and splits into units
Steps:
  1. Board -> clicks the card -> detail panel opens
  2. Detail panel -> clicks "+ Add unit of work" -> the unit form opens, with
     phase and stage only
  3. Unit form -> saves -> the unit appears in the UNITS OF WORK list,
     collapsed, with no gate status
  4. Detail panel -> expands the unit -> its own stage list appears
  5. Detail panel -> changes the unit's stage or gate from the unit's own
     controls -> only that unit changes
  6. Detail panel -> marks one unit active -> the card prints its id; marking
     another clears the first
Success outcome: the unit exists with its own stage and gate, and the active
  unit is readable on the card without opening the panel
Error paths:
  - a unit is given a phase with no stage picked -> "Save" stays disabled with
    the reason printed beside it
```

This is the flow the capability "units of work, each with its own stages"
(scope-document, capability 4) actually needs. Units are hand-entered like
everything else, and a piece of work with no units is the ordinary case before
Construction.

## Flow 5: Add a piece of work

```
Flow: Create
Persona: the requester
Trigger: new work begins
Steps:
  1. Board -> clicks "+ New piece of work" -> create modal opens
  2. Create modal -> types a title, picks a phase, picks a stage -> "Save"
     becomes available
  3. Create modal -> saves -> the modal closes and the new card appears in the
     column of its phase
Success outcome: the new card is on the board at the stage it was given
Error paths:
  - empty title -> "Save" stays disabled with the reason printed beside it ->
    the requester types a title
```

The stage list is filtered by the chosen phase, so an impossible pair cannot be
entered (wireframes, Screen 4). The first version has no automated source:
every field here is typed by hand (intent-statement).

## Flow 6: First run

```
Flow: First look
Persona: someone opening the board for the first time
Trigger: an empty board
Steps:
  1. Board, empty state -> clicks "Load demo board" -> a ready-made board
     appears with several pieces of work, units and gate statuses
  2. Board, populated -> reads it -> Flow 1 can be tried immediately
Success outcome: the board can be judged without anyone entering data first
Error paths:
  - none: the demo board is built in and needs no setup (scope-document,
    capability 2). It is offered only on a genuinely empty board, so it can
    never overwrite work
```

This is PU-2, placed second in the build order precisely so that this flow
exists as early as possible (scope-document, Sequencing Principle).

## Flow Map

```mermaid
flowchart TD
    A["Board (empty)"] -->|Load demo board| B["Board (populated)"]
    A -->|New piece of work| D["Create modal"]
    B -->|click a card| C["Detail panel"]
    B -->|drag a card| C
    B -->|New piece of work| D
    E["Cannot be read"] -->|Try again| B
    E -->|Start empty| A
    C -->|change stage| B
    C -->|change gate status| B
    C -->|expand or activate a unit| C
    C -->|Add unit of work| F["Unit form"]
    F -->|Save or Cancel| C
    C -->|Edit| D
    D -->|Save or Cancel| B
```

<!-- Text fallback: an empty board leads either to the populated board by
loading the demo board, or to the create modal. The cannot-be-read screen leads
back to the populated board by retrying, or to the empty board by starting
over. From the populated board, a click or a drag on a card opens the detail
panel, and the create modal can also be opened directly. The detail panel
returns to the board after a stage or gate change, expands and activates units
within itself, opens the unit form for a new unit, and can open the edit modal.
Both modals return to where they were opened from. -->

## Flows Deliberately Absent

No flow exists for notifying anyone, for signing in, for reading `aidlc/`, or
for sprints, time tracking and reports: all are out of scope for the first
version (intent-statement; scope-document, Out of Scope). No flow exists for
reviewing history (PU-6), for filtering or searching (PU-7), or for choosing an
AI-DLC plan (PU-8): all are wanted in a later version.

## Assumptions & Open Questions

- [assumption] Deleting a piece of work is reachable from the detail panel and
  asks for confirmation before it happens. Deletion was not asked about in this
  stage; it is drawn because editing by hand (scope-document, capability 3)
  implies undoing a mistake. To be confirmed at Requirements Analysis.
- [assumption] Deleting a unit of work works the same way, from its own row in
  the panel. Same reasoning, same stage to confirm it.
