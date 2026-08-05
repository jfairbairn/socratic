# socratic

Socratic design skills for the [pi coding agent](https://github.com/badlogic/pi-mono). Interview-driven capture of project vision, behaviour, architecture, stack, and principles into durable design notes that brief [pi-bdd](https://github.com/jfairbairn/pi-bdd) for implementation.

## What it does

When you start a new project, you usually need to make a lot of decisions — what kind of thing it is, what it should do, what stack to use, what the constraints are — before any code is worth writing. This package gives pi a Socratic conversation pattern for that phase:

- Ask one question at a time.
- Capture answers (and findings, and open threads, and deliberate deferrals) as plain markdown notes in `design/`.
- Surface gaps rather than fill them with plausible defaults.
- Treat not-deciding as a first-class outcome: a surfaced gap can be closed, deferred with a trigger condition, or delegated to the build loop with constraints.
- Never declare a layer or decision "done" — that's the human's call.
- When the design is concrete enough, derive `.pi/bdd.config.json` and let pi-bdd take over.

It is **advisory**, not coercive. No write gates, no mechanical blockers. The mechanism is just: skills that know how to read the design state, surface what's open, and offer next moves.

## Installation

```bash
pi install git:github.com/jfairbairn/socratic
```

Or, per-project, add to `.pi/settings.json`:

```json
{
  "skills": ["/path/to/socratic/skills"],
  "prompts": ["/path/to/socratic/prompts"]
}
```

## Usage

In any project directory:

```
/design
```

That loads the `socratic-design` skill, which reads `design/` (if it exists), figures out what's there and what isn't, and offers a next move. In an empty project it opens with a neutral invitation to describe the project. In a project mid-design it surfaces open threads and asks which to push on.

## What lives where

```
AGENTS.md             ← human-authored; should mention design/ once
design/
  vision.md           ← the project's vision. Singular. Evolves in place.
  0001-<slug>.md      ← thread notes (one coherent question each)
  0002-<slug>.md
  ...
.pi/bdd.config.json   ← derived from stack threads when ready (via design-bdd-config)
```

Notes are plain markdown — no frontmatter, no required sections. The conventions are three optional tails: `## Open` (unresolved and unexamined), `## Deferred` (deliberately left undecided, each entry naming the trigger condition that should bring it back), and `## Delegated` (handed to the build loop to decide in flight, within any stated constraints). The directory listing *is* the index; there's no separate index file to keep in sync.

## Skills

| Skill | What it does |
|-------|--------------|
| `socratic-design` | Orchestrates the conversation. Reads design state, proposes next moves, surfaces gaps. |
| `design-record` | Writes and (more often) updates notes. Defines the filename, body, and `## Open` / `## Deferred` / `## Delegated` conventions. |
| `design-rehearse` | Four-column procedure (steps / requires / known / step-decisions) to stress-test a candidate slice and produce a tagged gap list with suggested dispositions. |
| `design-readiness` | Reports the current design state — what notes exist, what's open, deferred, and delegated, a disposition summary, and plausible next moves. |
| `design-bdd-config` | Derives `.pi/bdd.config.json` from stack-related notes when the design is concrete enough. |

## Prompts

| Prompt | When to use |
|--------|-------------|
| `/design` | Enter or resume the Socratic design conversation. |

## How it pairs with pi-bdd

[pi-bdd](https://github.com/jfairbairn/pi-bdd) is explicitly design-agnostic — its contract is `roadmap/NN-feature.md` markdown files, and it leaves the design phase open ("bring your own design skills"). This package fills exactly that slot:

- Socratic produces `design/` notes (and eventually `.pi/bdd.config.json`).
- The user, when ready, distils a slice into a `roadmap/NN-feature.md` file.
- Pi-bdd takes over with `/build`, implementing the slice red-green-refactor.

When a slice is distilled into a roadmap file, the `## Delegated` entries relevant to that slice travel with it — the recommended shape is a `## Delegated decisions` section in the roadmap file, listing each item with its constraints. The implementing agent then receives them as *legitimately unresolved, decide-in-flight, within these bounds* rather than encountering holes it feels obliged to fill with invented defaults.

Pi-bdd does not yet formally recognise that section. Note that its existing `## Open questions` section means the opposite — "the build loop surfaces these rather than guessing" — so delegated items must not be filed there, or they will be handed back as questions. Until pi-bdd formalises `## Delegated decisions`, entries in it are read as ordinary prose, which relies on the implementing agent taking the constraint seriously rather than on any mechanism.

Between roadmap items, the recommended pattern is to clear context and start fresh, then re-read `AGENTS.md` and `design/` from source. Anything that mattered enough to carry across the boundary should be in a note.

If a gap surfaces mid-implementation that the design didn't anticipate, halt the cycle, re-enter the Socratic loop on that specific gap, get the user's decision, record it, then resume. If instead the gap corresponds to a *delegated* decision, the agent decides it in flight within the stated constraints and records what it chose — moving the item out of `## Delegated` and into the note body, marked with the roadmap item it was decided during. It does not halt; halting on delegated decisions would punish deferral and recreate the pressure the vocabulary exists to remove.

## Principles

These are stated in every skill, but worth repeating:

1. **Surface gaps, don't fill them.** Defaults masquerade as decisions. A surfaced gap has three legitimate outcomes: decide it, defer it with a trigger, or delegate it to the build loop with constraints.
2. **The agent executes; the human reasons.** No verdicts from the skill.
3. **No app-shape assumption.** Works for libraries, CLIs, container recipes, scripts, services, experiments — anything.
4. **Vertical slices, not horizontal layers.** Rehearsal targets end-to-end behaviour, not technical layers.
5. **Notes are living.** Updates are the common case; creates are the exception.
6. **Deferral is a decision.** Choosing not to decide yet — with a named trigger — is a completed act of design, not unfinished work.

## License

MIT
