---
name: design-bdd-config
description: Derives .pi/bdd.config.json from stack-related design notes so pi-bdd can take over. Reads stack threads, identifies test runner / paths / file patterns, surfaces what's still unknown rather than guessing, and offers to write the config. Load when stack decisions are settling and the user wants to prepare for pi-bdd, or when pi-bdd reports config issues.
---

# design-bdd-config

This skill produces `.pi/bdd.config.json` from the project's stack-related design notes. It is the bridge between Socratic design (this package) and pi-bdd (the implementation loop).

## The target schema

Pi-bdd reads `.pi/bdd.config.json` with this shape:

```json
{
  "productionPaths": ["src/"],
  "testPaths": ["tests/"],
  "testFilePatterns": ["\\.test\\.", "\\.spec\\."],
  "testCommand": "npm test"
}
```

Field meanings (from pi-bdd):
- `productionPaths` — directories pi-bdd's write gate guards. Production code must not be written here without a failing test first.
- `testPaths` — directories where spec files live.
- `testFilePatterns` — regex fragments that identify a file as a test/spec.
- `testCommand` — the shell command that runs the suite. Pi-bdd uses its output to detect phase transitions (RED → GREEN).

Pi-bdd ships a `/bdd-setup` command that auto-detects from files on disk. That's complementary to this skill: `/bdd-setup` works once code/conventions exist; this skill works from *design intent* before any code is written.

## On invocation

1. **Read state.** Check `design/` for stack-related threads (language choice, test framework, build tool, file layout). Read each relevant note. Note `## Open` items inside them.
2. **Check existing config.** If `.pi/bdd.config.json` already exists, read it and treat the task as an *update* — diff intent (from notes) against current config and surface the deltas.
3. **For each field, derive or flag.**
   - If the design notes ground the field, derive the value.
   - If they don't, do **not** guess. Add it to a "still needed" list.
   - If a field is partially grounded (e.g. the test runner is decided but the file pattern convention isn't), say so explicitly.
4. **Surface, then offer.** Present the proposed config and the "still needed" list to the user. Do not write the file until the user confirms or fills the gaps.
5. **Write.** When confirmed, write `.pi/bdd.config.json`. Create `.pi/` if it doesn't exist.

## Derivation guidance per field

These are *prompts for research*, not defaults. If the design notes don't say, find out — don't invent.

- **testCommand** — typically grounded in the test-runner thread. For ecosystems you don't know well, research the conventional invocation (e.g. `cargo test`, `pytest`, `go test ./...`, `npm test`, `mix test`, `rspec`, `swift test`). Record findings in the relevant note before writing.
- **productionPaths / testPaths** — grounded in the file-layout thread, or in the conventional layout for the chosen ecosystem if the user has explicitly said "follow conventions." If layout isn't decided, that's a gap.
- **testFilePatterns** — grounded in the test-framework's convention. JS often uses `\\.test\\.` / `\\.spec\\.`; Rust uses `tests/` directory + `#[test]`; Python uses `test_*.py` / `*_test.py`; Go uses `_test.go`. Pattern is regex, not glob — translate accordingly.

## Honesty rules

- **Cite the source for each field.** When presenting the proposed config, say which note (or which research finding) grounds each value.
- **Never invent a testCommand.** If the test runner isn't decided, the config can't be written. That's not a blocker — it's a gap surfaced honestly.
- **Multi-language projects.** If the project mixes languages, `testCommand` may need to be a script that runs each language's suite. Surface this as a decision the user must make; don't paper it over with a chained command.
- **Don't auto-run `/bdd-setup`.** That bypasses the design notes. If the user wants pure auto-detection, point them at `/bdd-setup` directly — but flag that doing so means the config won't be grounded in the design conversation.

## Output shape

When presenting:

```markdown
## Proposed .pi/bdd.config.json

```json
{
  "productionPaths": ["src/"],          // from design/0003-file-layout.md
  "testPaths": ["tests/"],              // from design/0003-file-layout.md
  "testFilePatterns": ["\\.test\\."],   // from design/0004-test-framework.md (vitest convention)
  "testCommand": "npm test"             // from design/0004-test-framework.md
}
```

## Grounded in
- `design/0002-language-stack.md` — TypeScript on Node
- `design/0003-file-layout.md` — src/ for prod, tests/ for specs
- `design/0004-test-framework.md` — Vitest

## Still needed
- (none) — ready to write

OR

- testCommand: the test-framework thread doesn't say how the suite is invoked in CI vs locally. Need a decision.
- testFilePatterns: convention not yet established. Research suggests Vitest defaults to `*.test.ts` / `*.spec.ts` but the user hasn't confirmed.

## Recommendation
- Write the file as proposed (if "Still needed" is empty), OR
- Resolve "Still needed" via `design-record` before writing.
```

## After writing

- Tell the user the file is written and remind them pi-bdd will pick it up on its next invocation.
- If `## Open` or `## Deferred` items remain in the relevant stack notes, surface them — writing the config doesn't close them, it just captures the current-best snapshot. A deferred item is not a gap in the config; note it and move on.
- If the user later changes stack decisions, this skill can be re-invoked to update the config; treat updates the same as creates.
