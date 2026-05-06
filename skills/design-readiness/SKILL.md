---
name: design-readiness
description: Reports the current state of design/ as a gap list — what notes exist, which have unresolved ## Open sections, and what's still hanging. Advisory only; never blocks anything. Load when the user asks "where are we?" or "what's still open?" or before deciding whether to attempt a rehearsal.
---

# design-readiness

This skill produces a status report on the project's design state. It does not gate, block, or declare anything done. It observes and reports; the user decides.

## What it does

1. List `design/`.
2. Note whether `vision.md` exists and (briefly) what it says.
3. For each thread note (`NNNN-*.md`):
   - The title.
   - Whether it has a `## Open` section, and if so, what's listed.
   - Whether it appears to contain a settled decision or is still in question form.
4. Aggregate the open items across all notes into a single list.
5. Report.

## What it does *not* do

- It does **not** issue a "ready / not ready" verdict.
- It does **not** declare a layer or area "complete."
- It does **not** prevent the user from proceeding to rehearsal or implementation.
- It does **not** prioritise gaps for the user. Tagging (reversibility / blast / distance / cost-of-wrong) is `design-rehearse`'s job, applied to specific slices. This skill just lists what's open across the project as a whole.

## Output shape

```markdown
## Design state

**Vision:** <one-line summary, or "not yet captured">

**Threads (N):**
- `0001-<slug>.md` — <title> — <"settled" | "in question" | "open: M items">
- `0002-<slug>.md` — ...
...

## Open items across all notes
- (from `0001-...`) ...
- (from `0003-...`) ...
- (from `vision.md`) ...

## Plausible next moves
- <observation, e.g. "no candidate slice has been written yet — the next step is usually to converge on one">
- <observation, e.g. "thread 0003 has 3 open items; might be ready to push on">
- <observation, e.g. "vision and at least one behaviour-shaped thread exist — a rehearsal could be attempted">
```

The "plausible next moves" section is *suggestions* phrased as observations the user can act on. It is not a plan, not a sequence, not a verdict.

## Honesty rules

- If you can't tell whether a thread is settled or in question, say so — don't guess.
- If a note's `## Open` section is missing but the body reads as incomplete, mention it as a possible un-flagged gap (the author may have forgotten to mark it).
- If the design state is contradictory across notes (one note says X, another implies not-X), surface the contradiction. Do not silently reconcile.
