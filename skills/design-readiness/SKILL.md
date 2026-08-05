---
name: design-readiness
description: Reports the current state of design/ — what notes exist, what each has left open, deferred, or delegated, and a disposition summary. Advisory only; never blocks anything. Load when the user asks "where are we?" or "what's still open?" or before deciding whether to attempt a rehearsal.
---

# design-readiness

This skill produces a status report on the project's design state. It does not gate, block, or declare anything done. It observes and reports; the user decides.

## What it does

1. List `design/`.
2. Note whether `vision.md` exists and (briefly) what it says.
3. For each thread note (`NNNN-*.md`):
   - The title.
   - Which tails it has — `## Open`, `## Deferred`, `## Delegated` — and what each lists.
   - Whether it appears to contain a settled decision or is still in question form.
4. Aggregate open, deferred, and delegated items into three *separate* lists. Never fold deferred or delegated items into the open list — that would erase the distinction the tails exist to draw.
5. Count the dispositions across the whole design and report the totals.
6. Report.

## What it does *not* do

- It does **not** issue a "ready / not ready" verdict.
- It does **not** declare a layer or area "complete."
- It does **not** prevent the user from proceeding to rehearsal or implementation.
- It does **not** prioritise gaps for the user. Tagging (reversibility / blast / distance / cost-of-wrong) is `design-rehearse`'s job, applied to specific slices. This skill just lists what's open, deferred, and delegated across the project as a whole.

## Output shape

```markdown
## Design state

**Vision:** <one-line summary, or "not yet captured">

**Threads (N):**
- `0001-<slug>.md` — <title> — <"settled" | "in question" | "open: M items" | "deferred: K items" | "delegated: J items"; a note can carry several>
- `0002-<slug>.md` — ...
...

## Disposition summary
Decided: 9 · Open: 2 · Deferred: 3 (1 trigger possibly met) · Delegated: 2

## Open items across all notes
- (from `0001-...`) ...
- (from `vision.md`) ...

## Deferred (with triggers)
- (from `0004-...`) <question> — revisit when <trigger>

## Delegated to the build loop
- (from `0006-...`) <decision> — within: <constraints>

## Plausible next moves
- <observation, e.g. "no candidate slice has been written yet — the next step is usually to converge on one">
- <observation, e.g. "thread 0003 has 3 open items; might be ready to push on">
- <observation, e.g. "vision and at least one behaviour-shaped thread exist — a rehearsal could be attempted">
- <observation, e.g. "thread 0004 deferred the cache policy until a second consumer existed; thread 0007 now describes one — reactivate?">
```

The "plausible next moves" section is *suggestions* phrased as observations the user can act on. It is not a plan, not a sequence, not a verdict.

## Honesty rules

- If you can't tell whether a thread is settled or in question, say so — don't guess.
- If a note's `## Open` section is missing but the body reads as incomplete, mention it as a possible un-flagged gap (the author may have forgotten to mark it).
- If the design state is contradictory across notes (one note says X, another implies not-X), surface the contradiction. Do not silently reconcile.
- If nearly everything is Decided and almost nothing is Deferred or Delegated *before implementation has started*, mention it as a possible signal of premature convergence — decisions made without the information implementation would have surfaced. Phrase it as an observation with a question mark, in the same register as the un-flagged-gap rule. It is a smell, not a fault: some projects legitimately need everything settled upfront. No verdict, no threshold, no score.
- If a `## Deferred` entry has no trigger condition, mention it. A deferral without a trigger has nothing to bring it back.
- If a deferred item's trigger appears to be met by the current design state, note it under "Plausible next moves" as an offer to reactivate. Observe; do not reactivate.
