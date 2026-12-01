# Rough Wireframes

Low-fidelity concept wireframes. Layout and hierarchy only: no colour, no final
copy, no technology. They exist to be argued with before anything is built.

## Sources

- The confirmed answers in `rough-mockups-questions.md`, cited as [Q1] to [Q8].
- The upstream `intent-statement` from Intent Capture, cited as "intent-statement".
- The upstream `scope-document` from Scope Definition, cited as "scope-document".
- The upstream `intent-backlog` from Scope Definition, cited by proto-unit id (PU-1 to PU-8).

## Design Constraints Carried In

| Constraint | Source |
|---|---|
| One fixed built-in list of AI-DLC phases and stages; no plan choice per piece of work | scope-document, PU-1 |
| Every item is hand-entered; the board never reads or writes `aidlc/` | intent-statement |
| One person, one machine, desktop browser only | [Q6], intent-statement |
| A team member must tell where work stands in under a minute, without opening files | intent-statement |
| WCAG 2.1 AA | [Q7] |
| Plain and minimal; colour carries status only, never meaning on its own | [Q8] |

## The Fixed Stage List

Because plans are deferred to a later version (scope-document, PU-8), every
piece of work on the board carries the same built-in list: the complete AI-DLC
lifecycle, 33 stages across 5 phases.

| Phase | Stages | Running total |
|---|---|---|
| Initialization | 3 | 3 |
| Ideation | 7 | 10 |
| Inception | 9 | 19 |
| Construction | 7 | 26 |
| Operation | 7 | 33 |

Nothing is ever removed from this list. A piece of work that does not need a
stage leaves it unstarted; the denominator stays 33 for every card, so two
cards are always comparable. Stage numbers (`1.6`, `3.5`) are AI-DLC's own and
are displayed, never typed.

## Screen 1: Board (populated)

Columns are the five AI-DLC phases [Q2]. Each card shows the four things that
must be readable without opening anything [Q1]: the phase (its column), the
current stage, the active unit of work, and progress.

Two different measures appear, and they answer different questions:

- The **strip** is position within the current phase [Q2]. It has one slot per
  stage in that phase, so its own width is the denominator: an Ideation strip
  has 7 slots, an Inception strip 9.
- The **counter** is position in the whole lifecycle, always out of 33.

```
AI-DLC Board                                            [ + New piece of work ]

+--------------------+--------------------+--------------------+--------------------+--------------------+
| INITIALIZATION (0) | IDEATION (2)       | INCEPTION (1)      | CONSTRUCTION (1)   | OPERATION (0)      |
+--------------------+--------------------+--------------------+--------------------+--------------------+
|                    | +----------------+ | +----------------+ | +----------------+ |                    |
|                    | | Task board     | | | Payments API   | | | Mobile sync    | |                    |
|                    | | Rough Mockups  | | | User Stories   | | | Code Generation| |                    |
|                    | | [######-]      | | | [####-----]    | | | [#####--]      | |                    |
|                    | | 9/33  --    *  | | | 14/33 --       | | | 24/33 u1    *  | |                    |
|                    | | * waiting      | | |                | | | * waiting      | |                    |
|                    | +----------------+ | +----------------+ | +----------------+ |                    |
|                    |                    |                    |                    |                    |
|                    | +----------------+ |                    |                    |                    |
|                    | | Billing export | |                    |                    |                    |
|                    | | Intent Capture | |                    |                    |                    |
|                    | | [#------]      | |                    |                    |                    |
|                    | | 4/33  --    !  | |                    |                    |                    |
|                    | | ! changes req. | |                    |                    |                    |
|                    | +----------------+ |                    |                    |                    |
+--------------------+--------------------+--------------------+--------------------+--------------------+
```

Card anatomy, top to bottom: title, current stage name, the within-phase strip,
then a line carrying `<done>/33`, the active unit (`--` when none is active)
and the attention marker. The marker line under it spells the marker out, so no
status is carried by a symbol or a colour alone [Q7].

Attention markers, in order of precedence when both apply:

| Marker | Meaning | Shown when |
|---|---|---|
| `!` `changes req.` | Changes were requested at a gate | Any gate on this piece of work, at the top level or on any unit, is `changes requested` |
| `*` `waiting` | Something is waiting for approval | Any gate on this piece of work, at the top level or on any unit, is `waiting for approval` |
| none | Nothing needs attention | Every gate is `approved` or `--` |

The marker is deliberately not specific to the top-level stage: the
one-minute measure is "what needs attention" (intent-statement), and a unit
waiting on a gate needs attention just as much as the piece of work does.

Accessibility note: `h1` is the board title; the five columns are an ordered
list of `h2` regions inside `main`; the header bar is `banner`. Keyboard entry
lands on `+ New piece of work`, then tabs column by column and card by card.
Each card is a single focusable element that opens the panel on Enter.

## Screen 2: Board (empty state)

First run before demo data is loaded, and the state after everything is
deleted. Never an empty grid with no guidance.

```
AI-DLC Board                                            [ + New piece of work ]

+--------------------------------------------------------------------------+
|                                                                          |
|                            (empty board icon)                            |
|                                                                          |
|                     No pieces of work on the board yet.                  |
|                                                                          |
|          Add one by hand, or load the demo board to look around.         |
|                                                                          |
|          [ + New piece of work ]        [ Load demo board ]              |
|                                                                          |
+--------------------------------------------------------------------------+
```

`Load demo board` is PU-2, placed here because the demo board is the earliest
point at which the success measure can be tried (scope-document, Sequencing
Principle). It is offered only on a genuinely empty board; it never overwrites
existing work. The separate unreadable-data case is Screen 5.

Accessibility note: `h1` board title, `h2` on the empty-state message inside
`main`. Keyboard entry lands on `+ New piece of work`; both buttons are in tab
order left to right.

## Screen 3: Detail side panel

A panel slides in over the board from the right [Q3]. The board stays visible
behind it, so the context is not lost. Drawn here for `Mobile sync`, the
Construction card, because units of work only exist once work reaches
Construction.

```
+--------------------------------------------------------------+
| Mobile sync                                     [ X close ]  |
+--------------------------------------------------------------+
| Phase:    Construction                                       |
| Stage:    3.5 Code Generation     [ v change stage ]         |
| Progress: 24 of 33 stages, 5 of 7 in this phase              |
| Gate:     waiting for approval    [ v change gate status ]   |
+--------------------------------------------------------------+
| STAGES                                                       |
|   [x] 3.1 Functional Design         approved                 |
|   [x] 3.2 NFR Requirements          approved                 |
|   [x] 3.3 NFR Design                approved                 |
|   [x] 3.4 Infrastructure Design     approved                 |
|   [>] 3.5 Code Generation           waiting for approval     |
|   [ ] 3.6 Build and Test            --                       |
|   [ ] 3.7 CI Pipeline               --                       |
|       [ v show all 33 stages ]                               |
+--------------------------------------------------------------+
| UNITS OF WORK                                                |
|   (o) [ v ] u1  Board view                                   |
|           Stage: 3.5 Code Gen     [ v change stage ]         |
|           Gate:  waiting          [ v change gate status ]   |
|           [x] 3.1 Functional Design  approved                |
|           [>] 3.5 Code Generation    waiting for approval    |
|   ( ) [ > ] u2  Demo data                                    |
|   ( ) [ > ] u3  Manual authoring                             |
|   [ + Add unit of work ]                                     |
+--------------------------------------------------------------+
| [ Edit ]                                         [ Delete ]  |
+--------------------------------------------------------------+
```

How the controls work:

- `( )` / `(o)` is the active-unit selector [Q1]. Exactly one unit can be
  active, or none; the chosen one is what the card prints. Selecting another
  unit clears the previous one.
- `[ v ]` / `[ > ]` expands or collapses a unit's own stage list [Q4].
- Each unit carries its own stage and gate controls, identical in behaviour to
  the top-level ones. Changing a unit's stage or gate never changes the piece
  of work's own stage or gate, and the reverse holds too: the two levels are
  recorded independently, because both are hand-entered (intent-statement).
- Changing the stage does **nothing** to the stages before it. Every gate
  status is typed by a person; none is derived from a stage move. A stage left
  at `--` after the work has moved past it stays `--` until someone sets it.
- `show all 33 stages` expands the list from the current phase to the full
  fixed list; collapsed, the panel shows the current phase only, so the common
  case stays short.

Stage markers: `[x]` done, `[>]` current, `[ ]` not started. Gate status is
written as words (`approved`, `waiting for approval`, `changes requested`,
`--`), never as colour alone [Q7], and it is recorded by hand by the requester
(intent-statement).

Accessibility note: the panel is `role="dialog"` with `aria-modal`, labelled by
the piece-of-work title (`h2`); `STAGES` and `UNITS OF WORK` are `h3`. Focus
moves to the panel heading on open, is trapped while open, Escape closes it,
and focus returns to the card that opened it. The unit expanders are buttons
carrying `aria-expanded`; the active-unit selector is a radio group labelled by
the `UNITS OF WORK` heading.

## Screen 4: Create or edit a piece of work

Used for both; the edit form arrives pre-filled. A modal over the board rather
than its own page, because the input is small and focused.

```
+----------------------------------------------------+
| New piece of work                      [ X close ] |
+----------------------------------------------------+
| Title                                              |
| [__________________________________________]       |
|                                                    |
| Phase                                              |
| [ Ideation                              v ]        |
|                                                    |
| Stage                                              |
| [ 1.1 Intent Capture                    v ]        |
|                                                    |
| Gate status                                        |
| [ --                                    v ]        |
|                                                    |
|                        [ Cancel ]  [ Save ]        |
+----------------------------------------------------+
```

The `Stage` list is filtered by the chosen `Phase`, so an impossible pair
cannot be entered. That is error prevention by constraint rather than by
validation message. The form carries only fields a scope capability backs:
title, phase, stage and gate status. The same modal, pre-filled, is the edit
form; the unit form is the same shape with phase and stage only.

Accessibility note: `role="dialog"`, `aria-modal`, labelled by the `h2` form
title. Every control has a visible label above it, not a placeholder. Focus
moves to `Title` on open, is trapped, Escape cancels, and focus returns to the
trigger. `Save` stays disabled until `Title` is non-empty, with the reason
printed beside it.

## Screen 5: Stored data cannot be read

A separate screen, not a variant of the empty board, because the stakes differ:
there may be hand-entered work behind the failure and there is no export or
backup in the first version (scope-document, Out of Scope).

```
+--------------------------------------------------------------------------+
|                                                                          |
|   The saved board could not be read.                                     |
|                                                                          |
|   Nothing has been changed or deleted. The unreadable data is still      |
|   there and is kept aside until you decide.                              |
|                                                                          |
|   [ Try again ]   [ Start an empty board ]   [ Load demo board ]         |
|                                                                          |
|   Starting empty or loading the demo board sets the unreadable data      |
|   aside under a dated name; it is not overwritten.                       |
|                                                                          |
+--------------------------------------------------------------------------+
```

Both replacing actions ask for confirmation before they run, and neither
discards anything: the unreadable data is renamed, not deleted.

Accessibility note: `h1` carries the failure message inside `main`; the
explanation is ordinary prose, not an alert, because nothing is in flight.
Keyboard entry lands on `Try again`.

## Moving Work Along

Two paths, by design, and they are the same operation [Q5]:

- Drag a card from one phase column to another. The panel opens with the stage
  dropdown on the first stage of the new phase, because a phase change without
  a stage is not a valid state. Cancelling the dropdown, or pressing Escape,
  reverts the drag: the card returns to the column it came from and nothing is
  recorded. The card does not settle in the new column until a stage is picked.
- Change the stage from the dropdown in the detail panel, with no dragging. The
  dropdown lists every one of the 33 stages, grouped under their phase
  headings, so a cross-phase move is reachable without dragging. Picking a
  stage from another phase moves the card to that column.

The dropdown is not a convenience: it is the keyboard-operable equivalent of
the drag, which WCAG 2.1 AA requires [Q7]. Drag alone would leave keyboard
users unable to move work at all. Because it spans all phases, it is a complete
equivalent and not a partial one.

## The Five Screen States

| Screen | Empty | Loading | Populated | Error | Partial / edge |
|---|---|---|---|---|---|
| Board | Screen 2 above | Not applicable: data is local and loads with the page | Screen 1 above | Screen 5 above | One card in one column; a column holding 20+ cards scrolls within the column |
| Detail panel | A piece of work with no units: the `UNITS OF WORK` section shows `No units yet` plus the add button | Not applicable | Screen 3 above | A stage list that cannot be read: the panel says so and offers close | A very long title wraps to two lines and then truncates with the full text in `title` |
| Create / edit | The blank form is the empty state | Not applicable | Edit form pre-filled | Save refused: message printed under the offending field, in words | A title longer than the field wraps inside it; no limit is imposed in the first version |

The success measure is ~20 items (intent-statement), so the board is laid out
for tens of cards, not thousands. Columns scroll independently; the column
headers stay put.

## Information Architecture

```
Board (home)
  |
  +--> Detail side panel (one piece of work)
  |        |
  |        +--> Unit of work (expanded in place, with its own stages and gate)
  |
  +--> Create / edit modal
```

<!-- Text fallback: the board is the only top-level screen. From it, a card
opens the detail side panel, and a unit of work expands in place inside that
panel rather than on a screen of its own, carrying its own stage and gate
controls. The create and edit modal also opens from the board. Nothing is more
than two levels from the board, well inside the three-click rule. -->

## What These Wireframes Do Not Cover

Out of scope for the first version, so no screen exists for them
(scope-document, Out of Scope): reading `aidlc/` or pre-filling from
`aidlc-state.md`, notifications, multi-user access or sign-in, sprints, time
tracking and reports, and billing. Deferred to a later version and therefore
not drawn: history of changes (PU-6), filtering and searching (PU-7), and
choosing an AI-DLC plan per piece of work (PU-8).

## Assumptions & Open Questions

- [assumption] A piece of work that has finished its last stage stays in the
  `OPERATION` column with every stage marked done, rather than moving to a
  separate `Done` column. No answer in this stage covers completed work, and
  adding a sixth column would contradict the one-column-per-phase choice [Q2].
  To be confirmed at Requirements Analysis.
- [assumption] The phase sizes in `The Fixed Stage List` (3, 7, 9, 7, 7) are
  taken from the AI-DLC lifecycle as it stands. If the framework's stage list
  changes, the denominator and the strip widths change with it. Requirements
  Analysis should decide whether the list is pinned to a framework version.
