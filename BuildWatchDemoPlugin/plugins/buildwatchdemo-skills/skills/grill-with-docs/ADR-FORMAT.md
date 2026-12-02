# Decision record (ADR) format

Records live in `docs/adr/` at the project root, numbered in order: `0001-slug.md`, `0002-slug.md`, … To pick the number, find the highest number already in `docs/adr/` and add one. Create the folder only when the first record is written.

## Template

```md
# {Short title of the decision}

{1–3 sentences: the context, what was decided, and why.}
```

That's enough. A record can be one paragraph. Its value is recording **that** the decision was made and **why**.

## Optional sections (only when they add real value)

- **Status**: `proposed | accepted | superseded by ADR-NNNN`, when a decision may be revisited.
- **Considered options**: only when the rejected alternatives are worth remembering.
- **Consequences**: only when there are non-obvious effects further down the line.

## The three tests (all must pass before you offer one)

1. **Hard to reverse**: changing your mind later has a meaningful cost.
2. **Surprising without context**: a future reader would wonder why it was done this way.
3. **A real trade-off**: there were genuine alternatives and one was chosen for specific reasons.

Typical decisions that pass: the overall shape of the system, technology choices with lock-in, who owns which data, deliberate deviations from the obvious approach, constraints that the code doesn't show (legal, contractual, performance), and rejected alternatives whose rejection isn't obvious.

Typical decisions that fail: naming, layout, small library picks, anything that can be undone in an afternoon, and anything a reader would assume anyway.
