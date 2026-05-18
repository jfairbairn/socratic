# socratic

Socratic design skills for the [pi coding agent](https://github.com/badlogic/pi-mono). Interview-driven capture of project vision, behaviour, architecture, stack, and principles into durable design notes that brief [pi-bdd](https://github.com/jfairbairn/pi-bdd) for implementation.

## What it does

When you start a new project, you usually need to make a lot of decisions — what kind of thing it is, what it should do, what stack to use, what the constraints are — before any code is worth writing. This package gives pi a Socratic conversation pattern for that phase:

- Ask one question at a time.
- Capture answers (and findings, and open threads) as plain markdown notes in `design/`.
- Surface gaps rather than fill them with plausible defaults.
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

Notes are plain markdown — no frontmatter, no required sections. The only convention is an optional `## Open` tail listing whatever the note leaves unresolved. The directory listing *is* the index; there's no separate index file to keep in sync.

## Skills

| Skill | What it does |
|-------|--------------|
| `socratic-design` | Orchestrates the conversation. Reads design state, proposes next moves, surfaces gaps. |
| `design-record` | Writes and (more often) updates notes. Defines the filename, body, and `## Open` conventions. |
| `design-rehearse` | Four-column procedure (steps / requires / known / step-decisions) to stress-test a candidate slice and produce a tagged gap list. |
| `design-readiness` | Reports the current design state — what notes exist, what's still open, what plausible next moves are. |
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

Between roadmap items, the recommended pattern is to clear context and start fresh, then re-read `AGENTS.md` and `design/` from source. Anything that mattered enough to carry across the boundary should be in a note.

If a gap surfaces mid-implementation that the design didn't anticipate, halt the cycle, re-enter the Socratic loop on that specific gap, get the user's decision, record it, then resume.

## Principles

These are stated in every skill, but worth repeating:

1. **Surface gaps, don't fill them.** Defaults masquerade as decisions.
2. **The agent executes; the human reasons.** No verdicts from the skill.
3. **No app-shape assumption.** Works for libraries, CLIs, container recipes, scripts, services, experiments — anything.
4. **Vertical slices, not horizontal layers.** Rehearsal targets end-to-end behaviour, not technical layers.
5. **Notes are living.** Updates are the common case; creates are the exception.

## License

MIT
