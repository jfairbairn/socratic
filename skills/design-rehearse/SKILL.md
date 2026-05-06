---
name: design-rehearse
description: Stress-tests whether a candidate vertical slice is concrete enough to implement, by walking through it in writing and exposing every place the agent would have to invent rather than ground in a recorded decision. Load when the user wants to check readiness before letting pi-bdd start, or when a gap surfaces and you need to find what else might be missing.
---

# design-rehearse

This skill applies a structured rehearsal procedure to a candidate slice. Its purpose is to **find what's missing**, not to plan implementation. The output is a gap list, not a build plan.

## The target

Always rehearse a **vertical slice** — the thinnest end-to-end behaviour pi-bdd would demand a failing acceptance test for. Examples by project shape:

- Library: one function call with concrete inputs returning a concrete value.
- CLI: one invocation with concrete arguments producing concrete output (or exit code).
- Container recipe: one build producing an image that does X when run.
- HTTP service: one request producing one response.
- Script: one execution against concrete inputs producing concrete effects.

Never rehearse "the data layer" or "the API surface" or any other horizontal abstraction. If the rehearsal drifts into "first I'd build X, then I'd build Y" without those being end-to-end behaviours, that drift is itself a signal — re-anchor on the slice.

## The four-column procedure

For the chosen slice, write out:

### Column 1 — Steps
The concrete steps to make this slice work end-to-end. Number them. Keep them at the level pi-bdd would care about: enough to write a failing acceptance test and the minimum code to pass it. Not full implementation depth.

### Column 2 — Requires (preconditions)
For each step, what has to be true for that step to be doable. Preconditions, decisions the step depends on, environmental assumptions, contracts with other components.

### Column 3 — Known (grounded facts)
For each step, what's grounded in the design notes (or in the user's stated direction). **Cite the source.** A "known" entry without a cite is suspect — write it down and flag it as something to verify.

### Column 4 — Step-decisions
For each step, what decisions the step *itself* would create if implemented. New names, new shapes, new policies. These aren't gaps yet, but the principle says: surface decisions before making them. List them so the user can confirm they're delegated, or pull any of them up to be discussed first.

### Gaps = Requires minus Known
Compute the set difference. Each gap is something the step requires but no recorded note grounds. List them.

## Tagging gaps

For each gap, record four properties so the user can prioritise:

- **Reversibility** — high / medium / low. How easy to change after the fact.
- **Blast radius** — small / medium / large. How many other parts of the project this decision touches.
- **Distance** — near / mid / far. How close to the slice currently being attempted.
- **Cost-of-wrong** — low / medium / high. Severity of consequences if decided wrongly.

Do not collapse these into a single "important / not important" score. Surface the four tags; let the user decide what threshold blocks progress.

## Output shape

A short, scannable report. Approximately:

```markdown
## Slice rehearsed
<one-line description of the slice and which note it came from>

## Steps
1. ...
2. ...

## Per-step analysis
### Step 1: <step>
- Requires: ...
- Known: ... (cited from design/0003-foo.md)
- Step-decisions: ...
- Gaps: ...

## Gap list
| # | Gap | Reversibility | Blast | Distance | Cost-of-wrong |
|---|---|---|---|---|---|
| 1 | ... | high | small | near | low |
...

## Step-decisions to consider surfacing first
- ...
```

## Honesty rules

- Every "Known" entry must cite a note (or the current conversation, if the user just said it). If you can't cite, it's not Known — it's a guess, and probably belongs in the Gaps list.
- If a step is described vaguely ("handle errors appropriately"), expand it until vagueness is gone. Vague steps hide gaps.
- If you find yourself writing implementation prose — "the function would parse the input by splitting on commas..." — stop. Rehearsal is about identifying what's missing to implement, not about implementing.

## After the rehearsal

The gap list is *advisory*. The skill does not block anything. The user reviews the list, the tags, and decides which gaps must be resolved before allowing pi-bdd to start, which to accept as known unknowns, and which to defer.

If gaps are resolved through conversation, capture each resolution as a note update or new thread (via `design-record`) before re-running the rehearsal. Do not let resolutions live only in working memory.

## Mid-implementation invocation

This skill is also useful *during* an implementation cycle, when a gap surfaces unexpectedly. In that case, narrow the rehearsal to just the step where the gap appeared — don't re-rehearse the whole slice. Capture the gap, get the user's decision, record it, then resume.
