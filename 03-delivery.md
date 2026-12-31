# Delivery — evidence, and the report that carries it

**Concept.** A task is delivered when one page says so: a page someone can open
and disagree with, without redoing the work. Green gates say nothing broke; the
evidence says that what was asked for was built.

**Rules defined here:** `DLV-10` … `DLV-16` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DLV-10 | Every spec is tied to the test that proves it; no spec is unproven and no listed test is unexplained. | constitutional | `gate:spec-test-link` |
| DLV-11 | Coverage clears both floors: every business file the task changed at ≥ 85 % from its unit and database cases, one run — E2E never counts — and ≥ 90 % on the lines this task changed. | constitutional | `test:coverage-floors` |
| DLV-12 | A required capture that is missing fails the delivery. It is never rendered as an empty placeholder. | constitutional | `gate:required-captures` |
| DLV-13 | Every law the task touched and no gate checks is in the report with who checked it — the agent of the part, by name (Framer, Finisher…), or a person when it is theirs to judge — and what they looked at. | constitutional | `gate:manual-signed` |
| DLV-14 | A task is delivered as one report, whose verdict is computed from the gates and the evidence it holds, never written into it. | constitutional | `gate:report-emitted` |
| DLV-15 | Contract changes and migrations are in the report, with the breaking ones marked and the rollout that keeps both versions alive. | constitutional | `gate:contract-delta` |
| DLV-16 | Every id the task claims is in the report beside the test that proved it: a spec opens with its id. | constitutional | `gate:rule-id-coverage` |

## The evidence

Tests are tied to their ids as each slice lands. Captures and E2E come in part 5,
once, when all the code is written.

| Evidence | What counts |
|---|---|
| Specs and tests | `"SALES-AC-2 · A cancelled order cannot be cancelled again"` beside its test; a case of the board opens with its `TC-n` too |
| Phases | every phase the impact implies: `done` with a file, a test or a gate someone can open, or `n/a` with the reason |
| Coverage | per file and on the diff, never the total: a file at 20 % hides well inside 91 % |
| Captures | `success`, `empty` and `denied` of each screen; `error` and `partial` when the screen can reach them |
| Contract and data | what others now depend on, and each migration with its phase and whether it can be undone |
| Laws no gate checks | who, and what they looked at: "opened the impact read and compared it with the 3 shipments of the order" — "reviewed" is not one |

## The report

`turystack-proof run --task T-12,T-13` runs the ladder once, on what they changed, and writes, for each
task, `gate-report.json` and `gate-report.html` in
`.board/reports/<task>/`. The ids it claims are read from the
board. The runner writes `schema`, `task`, `provenance`, `ladder`, `scope`,
`structure` and `raw`; the agent writes the rest in the same file before the run, and the
runner keeps it.

```text
verdict = every rung green, or `n/a` because the change gives it nothing
          AND every required capture present
          AND every law no gate checks signed
          AND every implied phase with its evidence
```

```jsonc
{
  "schema": "turystack.gate-report/1",

  // Which task, and from which commit. A report whose commit is not the one
  // under review describes a different task.
  // `covers` is the ids this task claims — from the board task it closes,
  // which `board` points back at. They are what an audit reads.
  "task":     { "id", "title", "board", "covers", "branch", "baseline",
                "commit", "author", "finishedAt", "durationMs" },

  // Which runner, and which version of the law it ran under. Green under one
  // version of a skill is not evidence under another.
  "provenance": { "runner", "skills": [{ "name", "version" }] },

  // The rungs, in order. A rung below a red one is absent, not "skipped
  // because it passed".
  "ladder":   [{ "id", "name", "command", "state", "result", "note" }],

  // What the rungs read: the base, the changed files, the files or packages of
  // each rung. `unlinked` is what no E2E is tied to, `reach` what only the
  // pipeline reads whole.
  "scope":    { "base", "changed", "rungs", "unlinked", "reach", "outside" },

  // Every structural check the run executed, by its gate id. A phase cites a
  // gate as evidence only when it appears here, or in the ladder, as `pass`.
  "structure": [{ "id", "state", "summary", "violations" }],

  // Scope. `untested` is the number that makes a green coverage total honest.
  "changed":  { "files", "added", "removed", "untested",
                "entries": [{ "path", "added", "removed", "covered" }] },

  // The three inputs of 01-context.md, each resolved to something openable.
  // `kind` is exactly "Capability & rules", "Domain model" or "API contract".
  "context":  [{ "kind", "title", "source", "resolvedBy" }],

  // The execution phases, in the harness's fixed order: data, domain,
  // routes, async, contract, e2e. Every phase the task's impact implies
  // is `done` with evidence or `n/a` with a reason; others may be omitted.
  "phases":   [{ "phase", "state", "reason?", "evidence" }],

  // Every law this change touched, and what proved it. `detector` is the
  // proof: `biome:…`, `grit:…`, `gate:…`, `test:…` or `manual`.
  // A `manual` binding carries `reviewer` and a `note` saying what they
  // looked at — not what they concluded (DLV-13).
  "law":      { "total", "touched", "automated", "manual", "violations",
                "bindings": [{ "id", "law", "detector", "state",
                               "reviewer?", "note?" }] },

  // What others now depend on. `breaking: true` is allowed; invisible is not.
  "contractDelta": [{ "kind", "change", "name", "breaking", "note" }],

  "backend":  { "coverage", "specs", "endpoints", "migrations", "docsShot" },
  "frontend": { "coverage", "specs", "outcomes", "accessibility", "bundle",
                "screens" },

  // Verbatim tool output. A summary is where a number can be wrong.
  "raw":      { "biome", "vitest", "coverage" }
}
```

```jsonc
// phases[] — the evidence of each execution phase. `state` is "done" or
// "n/a"; an "n/a" with no `reason` is a phase nobody can tell from a
// forgotten one. Each evidence item points at something a reader can open.
// Implied phases: evidence or n/a with a reason; others may be omitted —
// the table is turystack-harness › 05-implementation.md.
{ "phase": "domain", "state": "done",
  "evidence": [{ "file?", "test?", "gate?" }] }
{ "phase": "data", "state": "n/a",
  "reason": "the order already has every field this task needs", "evidence": [] }

// backend.specs[] and frontend.specs[] — the spec↔test link of DLV-10.
// A spec with no `test` is a requirement nobody proved, and one whose `spec`
// opens with no id is a requirement no audit can find (DLV-16).
{ "spec", "test", "level", "state" }

// frontend.screens[] — the shipped screen, beside its design reference when the
// surface has one (`proposed` is absent otherwise, never a placeholder).
// A `required` state with no image fails the delivery (DLV-12); it is never
// rendered as an empty placeholder.
{ "name", "route", "proposed",
  "required": ["success", "empty", "denied"],
  "captures": [{ "state", "image" }],
  "checks":   [{ "text", "ref", "state" }],
  "tests":    [{ "test", "state" }] }
```

The canonical example is the payload inside `@turystack/proof-mode-gates` ›
`templates/report.html`, which the runner's own tests read.

The report belongs to one commit. The review by Certifier that follows, and the delivery on the
board that names both, are the harness's (`turystack-harness` ›
`05-implementation.md`).

## Never do

- Saying "done" in a message instead of showing the report (`DLV-14`).
- A spec with no id, or a test nobody can tie to one (`DLV-10`, `DLV-16`).
- Counting the E2E towards coverage, or answering with the total (`DLV-11`).
- Capturing only the state where everything worked (`DLV-12`).
- A new permission, error code or event missing from the contract delta
  (`DLV-15`).
- An `n/a` with no reason: it reads like a phase someone forgot
  (`turystack-harness` › `BRD-10`).
