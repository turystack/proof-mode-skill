# Build — one slice, one ladder

**Concept.** Write the smallest slice that can be proved, run the ladder, fix what
is red, take the next. A red on fifty lines names what broke it; the same red
after a day names nothing.

**Rules defined here:** `DLV-6` … `DLV-9` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DLV-6 | Every slice is gated as it lands, on the rungs its row of the ladder names, never all of them at the end. The full lint is the one exception: once, when the delivery closes. | constitutional | `manual` |
| DLV-7 | Red is fixed before the next slice starts. | constitutional | `manual` |
| DLV-8 | The ladder runs in order and stops at the first red rung; a later rung never reports on code an earlier one rejected. | constitutional | `test:ladder-order` |
| DLV-9 | A rung is never bypassed: no ignore comment, no disabled rule, no narrowed glob, no `--no-verify`. | constitutional | `gate:no-bypass` |

## The ladder

| # | Rung | Command | Proves | Per slice, when it touches |
|---|---|---|---|---|
| 1 | Format | `biome format --write . && git diff --exit-code` | the gate reads formatted code | any code: `biome format --write` on the slice's files only |
| 2 | Lint | `biome check .` | layer direction, the stack's lints | never: once, when the delivery closes |
| 3 | Typecheck | `tsc --noEmit` | the contract holds in the types | any code |
| 4 | Structure | `turystack-proof structure` | placement, naming, routes, tests where they belong, generated files untouched | a file added or moved, a route, a barrel |
| 5 | Unit Tests | `vitest run` | behaviour: unit cases mocked, database cases on the real repositories, in the same file | behaviour |
| 6 | Coverage | `vitest run --coverage` | both floors (`DLV-11`) | behaviour |
| 7 | E2E | `vitest run --config vitest.e2e.config.ts` · `playwright test` | the wiring, on real infrastructure, and the real API equal to the contract | a controller, a handler, a migration |
| 8 | Visual Evidence | `playwright test --grep @evidence` | the screens, in every required state | a screen |

The full `biome check` runs once, in the run that closes the delivery, never by hand
after each slice: on a file of 700 lines it takes 20 to 30 seconds, and a list of
them takes every core. What it finds goes back to the owner of the part.

A part of a delivery closes on its own rungs, over its own side of the tree
(`turystack-harness` › `BRD-11`), the contract first and alone
(`turystack-harness` › `HRN-59`). The whole ladder runs once, when every part is done:

```bash
turystack-proof run --task T-12 --part backend
turystack-proof run --task T-12
```

The same part of several tasks runs once, with `--task T-2,T-3 --part contract`:
each task gets its own report, and the command is red if any of them is.

`turystack-proof structure` prints each check with what it found and why; the
list, with the law of each, is in the README of `@turystack/proof-mode-gates`. On
a project just created it stays red on `docs-unfilled`, `board-covers-spec` and
`bootstrap-complete` until the docs and the board exist.

## Reading a red

- **Lint, on a layer** — the file is in the wrong place. Move it.
- **Structure** — something is misplaced, or a generated file was edited:
  regenerate (`ARC-CTR-4`).
- **A test you did not touch** — the slice changed something another part relies
  on. Decide which of the two is wrong.
- **Coverage on the changed lines** — the slice added code nothing exercises.
- **The same rung, again and again** — the cut is wrong, not the gate.

When the rung itself is wrong, it is fixed at the rule, with one example that must
fail and one that must pass — never at the line it complained about.

What a rung cannot see is why some laws are `manual`: a green lint knows one file,
a green test proves what somebody wrote a test for, a capture proves the screen
exists and not that it is right.

## Never do

- Starting a slice on top of a red one (`DLV-7`).
- A rung with a flag that keeps it from failing, such as `--passWithNoTests`
  (`DLV-9`).
- Leaving a slice's tests for later because it was only a rename (`DLV-6`).
