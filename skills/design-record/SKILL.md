---
name: design-record
description: Writes and (more often) updates design notes in design/. Defines the filename convention, the freeform body shape, the optional ## Open section, and the rules for vision vs thread notes. Load whenever the Socratic design conversation produces material that should be captured.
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
- <unresolved sub-question or decision>
- <another, if any>
```

Rules:

- **No frontmatter.** Plain markdown.
- **`## Open` is optional but conventional.** Include it only when the note actually has unresolved threads. A note without `## Open` is complete-as-of-now (which is *not* the same as "permanently decided").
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

Threads can be in any state: pure question, question + research findings, question + decision + rationale, or question + superseded-decision + new-decision. The body's prose carries the state; no metadata field is needed.

When a thread's decision is superseded, do not create a new file. Update the existing one: keep the old decision visible (under a heading like `## Previous decision (superseded YYYY-MM-DD)`) and write the new one above. Git carries the diff.

## Research findings

When the user asks a question you don't know the answer to (especially stack/tooling/runtime questions), do real research — web search, read docs, read the relevant project code — and record the findings *in the relevant note* before any decision crystallises. The note becomes a question + findings, with no decision yet, until the user decides. Never let research output become a decision by default.

## What you never write

- A Decision the user hasn't made.
- An assumption presented as a fact.
- Sections required by template that the note doesn't actually have content for.
- Anything in `AGENTS.md` after the first-use suggestion (which is the orchestrator's job, not this skill's).
