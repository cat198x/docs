# Cat198x documentation

Documentation for [Cat198x](https://github.com/cat198x), the 198x family's binary-asset cataloguing, verification, deduplication, and reorganisation tool.

## Start here

- [`plan.md`](plan.md) — current plan and implementation notes for the docs repo.

## Scope

This repo documents Cat198x concepts and workflows that are broader than one command implementation:

- the **verification model** — how files are hashed and matched against reference DATs such as No-Intro, TOSEC, Redump, MAME, FBNeo, and related sets;
- **DAT handling** — supported DAT formats, version tracking, relinking, sorting, repair, and update workflows;
- **library-layout conventions** — how verified collections are organised on disk for the 198x asset library and project consumers;
- the **safety model** — dry runs, reviewable plans, apply/reclaim flows, superseded-file cleanup, and empty-directory pruning;
- the **agent surface** — MCP and machine-readable outputs when those workflows need automation.

## Not here

- Binary assets themselves — those live in the 198x family's private asset library.
- Hardware facts — those live in published sources, which the 198x family holds in a private reference library.
- Historical rescue/rebrand rationale — keep that in decision records or implementation logs, not this front door.

## Conventions

Plain Markdown for now. A generated docs site can follow once there is enough stable user documentation to warrant it.
