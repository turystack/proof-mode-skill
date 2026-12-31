# Context — what the task is built on, and what it has to prove

**Concept.** Before any code, the task has three inputs, each one a place someone
can open, and a list of what it will have to prove. A missing input is a question
for a person, never a gap to fill.

**Rules defined here:** `DLV-1` … `DLV-5` · `DLV-17` — the law is the
*Invariants* table below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DLV-1 | Every one of the three inputs resolves to a real location before implementation starts. | constitutional | `gate:context-resolved` |
| DLV-2 | A missing input stops the part of the task that depends on it. It is never invented, defaulted or silently deferred. | constitutional | `manual` |
| DLV-3 | The resolved locations are recorded in the delivery report, and so is any assumption nobody could answer in time, phrased as a decision someone can reverse in one place. | constitutional | `gate:context-recorded` |
| DLV-4 | What the task must satisfy is written before the code, each line able to fail. | constitutional | `manual` |
| DLV-5 | The laws the task touches are named before the code, from the skills of its part: they are what the agent answers with at the end. | constitutional | `manual` |
| DLV-17 | The cases of the task are its spec list: every one is proved by a test and is in the report. The plan adds to the list and never drops from it; a case that turns out wrong goes back to whoever answered it. | constitutional | `gate:case-test-link` |

## The three inputs

The first column is the `kind` the report uses, word for word: the gate reads it.

| Input (`kind`) | Answers | Lives in |
|---|---|---|
| **Capability & rules** | what should happen, the unhappy paths included | the entity or flow page in `blueprint/content/domains/<d>/`: *Ações por audience*, *Regras* (`<P>-n`), *Validações*, *Critérios de aceite* (`<P>-AC-n`), *Eventos* |
| **Domain model** | the entities, their fields, states and transitions | the entity page's *Ciclo de vida*, and `blueprint/content/data-modelling/<d>/<table>.mdx` |
| **API contract** | the shape the two sides agreed on | the domains' entity schemas and each `<name>.controller.contract.ts`, frozen (`turystack-harness` › `HRN-39`), and the SDK generated from them |

Resolved means pointing at the thing itself:

```text
❌  "the docs says orders can be cancelled"
✅  blueprint/content/domains/sales/order.mdx › SALES-AC-1 … SALES-AC-4, SALES-4
```

A page that still carries `{/* turystack:unfilled */}` or a `preencher` is a
missing input, and so is an id in `blueprint/ids-retired.json`.

When something is missing, stop only what depends on it and ask the exact branch:
*"a cancelled order cancelled again: refuse, or answer as if it worked?"* — with
the recommendation. The rest goes on.

## What it has to prove

The task arrives with its cases (`turystack-harness` › `BRD-5`), each at a level.
Planning walks the branches that go missing most, and adds what it finds:

| Branch | Law |
|---|---|
| the read has no data, part of it, or fails | `ARC-ERR-8` |
| the actor is not allowed | `ARC-ERR-9` |
| the write reaches other entities | `ARC-CON-11` |
| the message arrives twice, or late | `ARC-IDM-1`, `ARC-IDM-3` |
| two people at once | `ARC-CON-4`, `ARC-CON-12` |
| a request repeated | `ARC-IDM-6` |

```text
❌  "add a cancel button"            cannot fail
✅  "a cancelled order cannot be cancelled again"
```

A new line that is a product decision is a question, not a case the agent
approves.

## Slices

A **slice** is the smallest change that can be proved on its own: it compiles, its
unit tests pass, the ladder is green on it. Slices are cut inside a phase, never across
two (`turystack-harness` › `HRN-18`), with what is most likely to be wrong first:

```text
data      1  cancelled_at and the migration                    migration test
domain    2  the entity's transition and its guard             unit
          3  the use-case, loading its own order, publishing   unit + database
routes    4  the endpoint and its permission                   typecheck + structure
async     5  the handler that releases the stock               unit
— all the code of the scope written —
e2e       6  the endpoint, the handler and the validated Cancel e2e
```

Before a use-case is written, list the ones the domain already has: a read or a
rule that exists is called, not written again (`ARC-LAY-10`).

## Never do

- Starting with an input unresolved because it will be obvious from the code
  (`DLV-1`).
- Writing a type or a payload by hand because the contract is not generated yet
  (`ARC-CTR-5`).
- Dropping the case that was hard to prove: it was worth the most (`DLV-17`).
- A slice so large that a red gate cannot say what broke it (`DLV-6`).
