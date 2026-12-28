<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/proof-mode</h1>
  <p>An agent skill that says how one task is built and proved, with a verdict that is computed instead of declared.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/proof-mode"><img src="https://img.shields.io/npm/v/@turystack/proof-mode" alt="npm version" /></a>
    <a href="https://github.com/turystack/proof-mode-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/proof-mode-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/proof-mode-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/proof-mode">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/proof-mode">npm</a> ·
    <a href="https://github.com/turystack/proof-mode-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Proof-mode skill — how one task is built and proved: it resolves what the task is built on, cuts its cases into slices, runs the gate ladder on each one, and closes with a report whose verdict is computed from the gates and the evidence. `turystack-harness` decides the path and hands the task over. Installed into .claude/skills and/or .codex/skills via the turystack CLI.

- **Context first:** what the task is built on, and what it has to prove.
- **Slices:** the cases are cut into small ones, each run through the gate ladder.
- **Evidence:** the task closes with a report computed from the gates.

## Installation

```bash
pnpm add -D @turystack/proof-mode
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills proof-mode --claude --yes   # .claude/skills
npx @turystack/cli skills --skills proof-mode --codex --yes    # .codex/skills
```

It lands as `turystack-proof-mode` and is rewritten on every install: a project reads it and never edits it. `turystack create` installs it into `.claude/skills` by itself.

## Contents

- [Context — what the task is built on, and what it has to prove](01-context.md)
- [Build — one slice, one ladder](02-build.md)
- [Delivery — evidence, and the report that carries it](03-delivery.md)
- [Skill manifest](SKILL.md)

## Where it sits

```text
turystack-harness                 which path, who does which part, what is delivered
└── turystack-proof-mode          ← this skill: when, and what proves it
    └── turystack-*-pattern       how each part's code is written
```

`@turystack/proof-mode-gates` runs the checks the ladder names.

## Documentation

**https://tury.dev/libs/proof-mode**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/proof-mode-skill/blob/main/LICENSE) © Turystack
