# Build — one slice, one ladder

**Concept.** Write the smallest slice that can be proved, run the ladder, fix what
is red, take the next. A red on fifty lines names what broke it; the same red
after a day names nothing.

**Rules defined here:** `DLV-6` … `DLV-9` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DLV-6 | Every slice is gated as it lands, on the rungs its row of the ladder names. E2E and visual evidence are not among them: they run once, when all the code of the scope is written (`turystack-harness` › `HRN-18`). Every rung, the closing run included, reads only what changed and what depends on it. The whole project is read by the pipeline alone, every test at night, never by an agent. | constitutional | `test:change-scope` · `manual` |
| DLV-7 | Red is fixed before the next slice starts. | constitutional | `manual` |
| DLV-8 | The ladder runs in order and stops at the first red rung; a later rung never reports on code an earlier one rejected. | constitutional | `test:ladder-order` |
| DLV-9 | A rung is never bypassed: no ignore comment, no disabled rule, no `--no-verify`, no changed file taken out of what the rung reads. Reading only the change is the scope of the rung (`DLV-6`), not a bypass. | constitutional | `gate:no-bypass` |

## The ladder

| # | Rung | Reads | Proves | Per slice, when it touches |
|---|---|---|---|---|
| 1 | Format | the changed files: `biome format --write <files>` | the gate reads formatted code | any code |
| 2 | Lint | the changed files: `biome check <files>` | layer direction, the stack's lints | never: when the delivery closes |
| 3 | Typecheck | the changed packages and the ones that depend on them: `tsc --noEmit` | the contract holds in the types | any code |
| 4 | Structure | the repository, since a check compares files with each other: `turystack-proof structure` | placement, naming, routes, tests where they belong, generated files untouched | a file added or moved, a route, a barrel |
| 5 | Unit Tests | the tests that reach a changed file: `vitest related --run <files>` | behaviour: unit cases mocked, database cases on the real repositories, in the same file | behaviour |
| 6 | Coverage | the changed business files, on those tests | both floors (`DLV-11`) | behaviour |
| 7 | E2E | the changed suites, those of the task's cases, and those of the routes, handlers and pages the change reaches | the wiring, on real infrastructure, and the real API equal to the contract | never: part 5, when all the code is written |
| 8 | Visual Evidence | the `@evidence` of the same pages | the screens, in every required state | never: part 5, when all the code is written |

`turystack-proof run` finds the change by itself, from the base of the task's run,
and `--dry-run` shows what each rung would read. By hand, a command always gets
the files or the package it is for. A rung with nothing to read is `n/a`, with the
reason. A changed file no E2E is tied to is named in the report: it gets its E2E, or
the reason it has none. A lockfile or a root configuration does not widen the run.

The lint waits for the run that closes the delivery: on a file of 700 lines it
takes 20 to 30 seconds. What it finds goes back to the owner of the part.

A part of a delivery closes on its own rungs, over its own side of the tree
(`turystack-harness` › `BRD-11`), the whole contract first
(`turystack-harness` › `HRN-59`). When every part is done, every rung runs once, on what the
delivery changed:

```bash
turystack-proof run --task T-12 --part T-12.2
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
- `biome check .`, `vitest run` or `playwright test` with no file, to be sure
  (`DLV-6`).
- A rung with a flag that keeps it from failing, such as `--passWithNoTests`
  (`DLV-9`).
- Leaving a slice's unit tests for later because it was only a rename (`DLV-6`).
- An E2E to close a slice, a part or a piece of the scope (`DLV-6`).
