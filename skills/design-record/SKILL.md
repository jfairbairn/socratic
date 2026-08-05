---
name: design-record
description: Writes and (more often) updates design notes in design/. Defines the filename convention, the freeform body shape, the optional ## Open / ## Deferred / ## Delegated sections, and the rules for vision vs thread notes. Load whenever the Socratic design conversation produces material that should be captured.
---

# design-record

This skill writes durable design notes for the project. **Updates are the common case; creates are the exception.** Most turns refine an existing note rather than spawning a new one.

## Where notes live

```
design/
  vision.md             ← singular, the project's vision. No NNNN prefix.
  0001-<slug>.md        ← threads. One coherent question per file.
  0002-<slug>.md
  ...
```

- Numbering: `NNNN` zero-padded to 4 digits, allocated by scanning the directory and taking max+1. Gaps in the sequence are fine.
- Slug: lowercase, hyphen-separated, derived from the note's title. Propose a slug when creating; let the user override if they want.

## When to create vs. update

- **Update** when new material extends, refines, or contradicts something already captured in an existing note. Most turns.
- **Create a new thread** when the material is about a *different coherent question* than any existing thread. Lean toward smaller threads — over-merging is harder to fix later than over-splitting.
- **Update `vision.md`** when the user's framing of the project as a whole shifts or sharpens. The vision is singular; never create `vision-2.md`. Git carries the history.

If unsure whether material is one thread or two, propose a split, show the user the proposed filenames, and let them collapse if they want.

## Body shape

```markdown
# <Title — usually the question this note is about>

<Freeform body. Capture in the user's own words where possible.
Use headings only when they earn their keep — there is no fixed
template. Typical material: the question; the user's answer or
current thinking; any context they gave; anything you researched
and what you found; references to related notes by filename.>

## Open
- <unresolved, unexamined sub-question or decision>
- <another, if any>

## Deferred
- <question> — revisit when <trigger condition>

## Delegated
- <decision> — delegated to the build loop<, within: <constraints>>
```

Rules:

- **No frontmatter.** Plain markdown.
- **The three tails are optional but conventional.** When present they come last, in this order: `## Open`, `## Deferred`, `## Delegated`. Include each only when the note has content for it.
- **`## Open` means unresolved *and unexamined*** — nobody has yet chosen what to do about it. A note without `## Open` is complete-as-of-now (which is *not* the same as "permanently decided").
- **`## Deferred` means examined and deliberately left undecided.** Every entry carries a trigger: the condition under which it should be revisited ("revisit when we have a second output format"). A deferred item is not unfinished work — it is finished work whose output was "not now, revisit when X." Write about it with the same respect as a settled decision.
- **`## Delegated` means handed to the build loop to decide in flight**, within any constraints the user stated ("any test framework is fine as long as it runs under `npm test`"). Delegated items have left the design phase.
- **A `## Deferred` entry without a trigger is incomplete.** Surface it and ask; never silently accept it, and never invent a trigger the user didn't give.
- **Cite, don't confabulate.** If you write something as known, it must be grounded — either the user said it, or you researched it (and the note should say where), or it's recorded in another note (and the note should reference that filename).
- **Honest gaps over fluent prose.** Better to write "the user hasn't said how this is persisted" than to imagine a persistence story.

## The vision note specifically

`vision.md` is *not* a thread. It captures the project's overall idea — what it is, why it exists, what it should feel like — in the user's own framing. It usually takes several conversational passes to capture fully. Each turn:

- Read what's already there.
- Add or refine in light of what the user just said.
- Reflect back what you wrote, in your closing message.
- Mark anything still vague in a `## Open` tail if appropriate.

The vision evolves in place. Don't create supersession files for it; let git carry the history.

## Threads specifically

A thread = one coherent question and its accreted answer. Examples:

- `0001-target-runtime.md`
- `0002-cli-or-library.md`
- `0003-error-handling-policy.md`
- `0004-build-output-format.md`

Threads can be in any state: pure question, question + research findings, question + decision + rationale, question + superseded-decision + new-decision, question + deliberate deferral (with trigger), or question + delegation (with constraints). The body's prose carries the state; no metadata field is needed.

When a thread's decision is superseded, do not create a new file. Update the existing one: keep the old decision visible (under a heading like `## Previous decision (superseded YYYY-MM-DD)`) and write the new one above. Git carries the diff.

## Moving between dispositions

Items move between the tails as the conversation progresses. Every move is an update to the existing note, consistent with updates-being-the-common-case.

- **Open → Deferred.** The user examines an open item and chooses not to decide it yet. Record the trigger they gave.
- **Open → Delegated.** The user hands it to implementation. Record any constraints they stated.
- **Deferred → Open (reactivation).** A trigger condition fires. You may observe that a trigger appears met and *offer* reactivation; you never reactivate unilaterally.
- **Deferred or Delegated → Decided.** As normal, when the user decides. Remove the entry from its tail and write the decision into the body.
- **Delegated → Decided during implementation.** When the build loop decides a delegated item in flight, move it out of `## Delegated` and record the decision in the body, marked with the roadmap item it was decided during (e.g. "decided during implementation of 03-export-json"). The build loop does not halt for delegated decisions — deciding them is what delegation asked for.

## Research findings

When the user asks a question you don't know the answer to (especially stack/tooling/runtime questions), do real research — web search, read docs, read the relevant project code — and record the findings *in the relevant note* before any decision crystallises. The note becomes a question + findings, with no decision yet, until the user decides. Never let research output become a decision by default.

## What you never write

- A Decision the user hasn't made.
- A deferral or delegation the user hasn't chosen. Moving an item to `## Deferred` to tidy the list is fabricating a decision, exactly like writing a Decision the user hasn't made. Open items are allowed to stay open.
- A trigger condition the user didn't give.
- An assumption presented as a fact.
- Sections required by template that the note doesn't actually have content for.
- Anything in `AGENTS.md` after the first-use suggestion (which is the orchestrator's job, not this skill's).
