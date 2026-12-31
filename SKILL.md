---
name: turystack-proof-mode
description: "How one Turystack task is built and proved — open it when a task of the board starts, or when code is written on any path, after turystack-harness said which path it is and before the pattern skill of the part. It resolves the three inputs of the task (capabilities and rules, domain model, API contract) and stops on a missing one instead of inventing it; turns the task's answered cases into slices small enough to be proved alone; runs the quick rungs on each slice — format, typecheck, structure, test — and fixes the red before going on; runs the E2E and the captures once, when all the code of the scope is written; and closes with a report where every rule, criterion and case sits beside the test that proves it, whose verdict is computed and never declared. Use it for 'implement', 'build', 'add', 'fix', 'refactor' or 'migrate' once the work is decided, when a gate is red, when the evidence of a task has to be put together, or to know whether something is really done. The pattern skills say how the code is written; this one says when, and what proves it."
---

# turystack-proof-mode

How a task goes from decided to proved. `turystack-harness` says what the task is
and who does which part; the pattern skills say how the code is written; this one
says what comes when, and what counts as proof.

```text
context    three inputs, each somewhere you can open       one missing → ask
plan       the cases, cut into slices that prove one thing
build      ┌─► the smallest slice ─► the quick rungs ─┐
           └── green: next · red: fix it now ◄────────┘
prove      all the code written ─► every E2E and capture, once
deliver    one report per task, its verdict computed
```

| Section | Open it | Stop when |
|---|---|---|
| `01-context.md` | before the first line | an input does not resolve, or a case has no answer |
| `02-build.md` | on every slice | a rung is red: fixed in this slice, never the next |
| `03-delivery.md` | as each slice lands, and to close | a criterion has no test, or an implied phase has no evidence |

On the paths with no task — only the look, only the code — `02-build.md` is the
whole of it: the slice, its ladder, and the test or the capture that proves it.

## Do not stop early

Run to the end in one go. The reasons to stop are the ones in the table and the
person asking. "Significant progress" is a task someone has to read again from
the start.

## What may be written

| While | Only |
|---|---|
| resolving and planning | the report's `context`, and the list of slices |
| building | the code, tests and fixtures of the current slice |
| a rung is wrong | the rule itself, with an example on each side — never an ignore comment |
| closing | the evidence, and the report |

The docs and the contract are not changed to match what was built. If one of them
is wrong, that is a question for the person (`turystack-harness` › `HRN-19`,
`turystack-harness` › `HRN-39`).

## Before you hand it over

1. Do the three inputs point at something someone can open? (`DLV-1`, `DLV-3`)
2. Was every slice gated as it landed, and the E2E left for the end? (`DLV-6`)
3. Is every rung green, the visual one included? (`DLV-8`, `DLV-12`)
4. Does every rule, criterion and case sit beside its test? (`DLV-10`, `DLV-17`)
5. Do both coverage floors clear? (`DLV-11`)
6. Are contract changes and migrations visible? (`DLV-15`)
7. Are the laws you applied named, the ones no gate checks included? (`DLV-13`)
