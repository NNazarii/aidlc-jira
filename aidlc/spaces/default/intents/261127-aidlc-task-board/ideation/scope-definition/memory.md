<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-01T10:40:00Z — used MoSCoW alone and said so in the backlog, rather than adding WSJF or RICE as the stage prose offers; both need effort estimates or value scores that do not exist at ideation, and producing them would present guesses as evidence. Ordering came instead from the user's stated value-first preference [Q5] and dependency chain [Q4].
- 2026-12-01T10:40:00Z — recorded the unchosen later-version option (exporting or printing a status summary) under "Not requested" rather than in the exclusion table; nothing was said against it, and an earlier review of this workflow flagged turning unselected options into exclusions as an overread.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
