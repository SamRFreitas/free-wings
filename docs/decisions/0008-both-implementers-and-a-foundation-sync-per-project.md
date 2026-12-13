# ADR 0008 — Both implementers by default, and a Foundation Sync per project

<!--
Lives in `docs/decisions/` of Free Wings, the folder for ADRs about the
harness itself. This one revises ADR 0001 on the scope of Foundation
Sync, and ADR 0007 on which implementers a project names. It concerns
`FOUNDATION.md`, `HARI-SELDON.md`, `the-architect.md` and `engenir.md`;
read `FOUNDATION.md` first.
-->

- **Date**: 2026-12-13
- **Status**: accepted
- **Revises**: ADR 0001, on "a project whose `FOUNDATION.md` adopted
  it"; ADR 0007, on "one implementer or both"

## Context

Scaffolding Engrama, a learning manager and the third target project,
the person asked for two standing rules. The next projects name both
implementers. And every project has a Foundation Sync of its own,
"because each one can have its own particularities in its harness".
Until now a target project ran the cascade only if it adopted it, and
named one implementer or both.

## Alternatives weighed

For the implementers:

1. **Both, always.** Simple, but takes away a choice ADR 0007 gave.
2. **Both by default, only one if the project wants.**

For Foundation Sync in a target project:

1. **Optional, as before.** A project that adds its own agents or
   rules may let its files drift apart.
2. **A default the project may refuse.** Same risk, one step later.
3. **Not optional, scoped to the harness born in the project.** What
   comes from Free Wings changes in Free Wings.

## Decision

Implementers, alternative 2. Foundation Sync, alternative 3. When a
change touches both Free Wings and a project, Free Wings' cascade runs
first. `HARI-SELDON.md` moves Foundation Sync out of the optional
conventions into a section of its own, where only the scope is asked.

## Consequences

- A new project starts with `programmer` and `engenir`; the spec still
  records which one takes each piece (ADR 0007).
- Shadow Glass and Chacal predate this: no Foundation Sync of their
  own, one implementer each. They are not changed from Free Wings;
  each project decides for itself.
- Engrama is the first project scaffolded under it.
