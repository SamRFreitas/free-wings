# ADR 0007 — A project may name both implementers

<!--
Lives in `docs/decisions/` of Free Wings, the folder for ADRs about the
harness itself. This one revises ADR 0005 on "one implementer per
project". It concerns `the-architect.md`, `engenir.md`,
`shared/spec-template.md` and `HARI-SELDON.md`; read `FOUNDATION.md`
first.
-->

- **Date**: 2026-12-07
- **Status**: accepted
- **Revises**: ADR 0005, on "one of the two, never both"

## Context

ADR 0005 created `engenir` and had each project name one implementer,
never both. Skilled, a new private project to learn to build agent
skills and to explore a market for them, wants both: some pieces to
learn with `programmer`, others just built by `engenir`. The person:
the choice of implementer "will not be a limitation anymore".

## Alternatives weighed

1. **The person picks per task**, by opening one agent or the other.
   Simple, but nothing records the choice.
2. **The spec decides.** Recorded, but someone must fill it in before
   the spec exists.
3. **`the-architect` decides alone.** Less work for the person, but it
   decides quietly, against Freire.
4. **The person decides with `the-architect`, per piece of work; the
   spec may set it in advance; every spec records it.**

## Decision

Alternative 4. A project's `FOUNDATION.md` names one implementer or
both. With both, the person and `the-architect` decide which one takes
each piece of work; a spec may set it in advance. Every spec records
the implementer it is assigned to, in the template's "Assigned to".

## Consequences

- Delegation is unchanged: `engenir` is delegable with a closed spec,
  `programmer` is not.
- The spec template gains "Assigned to". A project owns its copy of
  the template, so Chacal and Shadow Glass are not changed by this;
  each adopts it if it wants.
- In Claude Code, `Agent(engenir)` is denied only where `programmer` is
  the sole implementer.
- Shadow Glass and Chacal keep one implementer each.
