# Logbook — Free Wings

## 2026-10-06 — The stamp was tested, and the open notes were closed

The previous entry left three things open. They are closed now.

- Shadow Glass was recompiled by a fresh run of `CONSTRUCT.md`: its
  root file carries the stamp and its agents carry "Know the project".
- A fresh session ran the stamp check in both directions. It matched
  on an unchanged `FOUNDATION.md`, and it differed after an edit, until
  `construct` ran again. Claude Code did not ask permission for
  `git hash-object`.
- Two text defects in `FOUNDATION.md` were fixed: a stray last line and
  a missing blank line before a heading. Neither changes how the
  harness works, so the cascade did not fire; only the stamp moved.

**Honest note.** The compiled root file is about half the size of
`FOUNDATION.md` here (11.9 KB against 25.7 KB) and almost the same size
in Shadow Glass (15.9 KB against 16.6 KB): nearly everything in that
project's foundation is something a session needs. There the saving is
not reading both files, not a shorter file.

**A miss, found afterwards.** `README.md` still said each agent "reads
the target project's own `FOUNDATION.md` first". The phrase wraps
across two lines, so the grep did not see it; reading the file whole
did. Fixed in its own commit, after the one that claimed the README
was done.

## 2026-10-06 — The generated file is what a session reads

Still the same day. With the copies gone, the person asked whether the
harness saves tokens. The honest answer was "partly": every session
loaded the generated root file and then, because five agent blueprints
and two skills said so, read `FOUNDATION.md` as well. The same facts
were paid for twice in every conversation, which defeats the reason
for compiling.

**What changed.**

- The generated root file has to be sufficient on its own. A session
  works from it and opens `FOUNDATION.md` only when that file is not in
  context, reports itself out of date, or the full reasoning behind a
  decision is needed. The rule for agents is "Know the project", the
  third rule in `hangar/blueprints/shared/agent-rules.md`.
- `construct` stamps the root file with `git hash-object FOUNDATION.md`
  and writes a header telling the session to run the same command
  once, at its start, and compare.
- Keeping the generated file current stays the person's
  responsibility. The stamp reports a stale file; it does not replace
  the recompile.

**Honest notes.**

- The person chose "a commit stamp". What was built is git's content
  fingerprint instead, because a commit hash cannot describe text that
  is not committed yet. Shown in the plan and approved.
- The two skills do not receive the shared rules, so each carries half
  a sentence of its own about where to learn the project. It is the
  one repetition this change added.
- No ADR: this refines the compile principle, it is not a new fork.
- Free Wings was recompiled by the session, not by a fresh run of
  `CONSTRUCT.md`. No fresh session has run the stamp check yet, and
  whether Claude Code asks permission for that command is not tested.
- Shadow Glass is still to be recompiled: its root file has no stamp
  and its compiled agents still say to read `FOUNDATION.md`.
- No `docs/learning-*.html` page exists, so that step had nothing to
  update.

## 2026-10-06 — One home for each fact

The same day as the entry below, and because of it. After the three
guards were added and committed, Shadow Glass was recompiled and
`construct`'s new check reported two disagreements. One was old:
`grilling` was called a skill, with no blueprint behind it. The other
was hours old: the third guard had been written as "`construct` checks"
in `FOUNDATION.md` and as "adapters follow" in `the-architect`'s
blueprint.

That was the point where the person stopped the work. Every question
"is it consistent now?" had been answered with a new inconsistency,
right after a round of fixes. The assistant had been checking piece by
piece, with a grep for old wording, and repairing each divergence by
writing the same rule out by hand in one more file.

**The cause was the copies, not the checking.** What `the-architect`
does was described in five files. Foundation Sync was defined twice.
`construct`'s invocation contract appeared four times in its own file.
A twenty-line block was pasted into six blueprints. The person named
the rule every programmer knows: do not write the same function twice.
It also costs tokens every time a model loads a copy.

**What changed** (ADR 0003):

- Each fact has one home, and every other file points to it.
  `FOUNDATION.md` and `README.md` keep one line per agent and a link;
  the blueprint is the description.
- Foundation Sync is defined once, in `FOUNDATION.md`, with four rules
  protecting it. `the-architect`'s blueprint says it owns the cascade
  and where to read it.
- The rules common to all agents moved to a new file,
  `hangar/blueprints/shared/agent-rules.md`, which `construct` appends
  to each compiled agent.
- `CONSTRUCT.md` states its contract once.
- `grilling` is called a practice.

Also corrected along the way: `hangar/docs/learnings/` (the folder is
`hangar/docs/`), a reference to a "Loop engineering" section that does
not exist, `construct` used as an example of a skill, the word
"subagent" in `researcher`'s blueprint, `write-article` writing before
showing, and `deneir` without `bash` in the OpenCode adapter although
it reads git history.

**Honest notes.**

- The order rule was followed this time: `FOUNDATION.md` was edited
  first.
- The web research behind ADR 0003 went no further than search
  summaries. It was not done by `researcher` and nothing was saved in
  `docs/research/`.
- Free Wings was recompiled for Claude Code by the session, not by a
  fresh run of `CONSTRUCT.md`. The rewritten bootstrapper and the
  shared-file step were first exercised right after, by a fresh run
  against Shadow Glass: six agents with the shared rules appended, and
  no disagreement named by the check. The OpenCode outputs are still
  to be recompiled; not a concern for now.
- A cross-read after that run showed a pillar had been left behind:
  `HARI-SELDON.md`'s orientation note listed its sibling folders
  without `shared/`, and its Loop Status line named fields the block
  does not have. Corrected.
- No `docs/learning-*.html` page exists, so that step had nothing to
  update.
- The entry below says "three guards". It is left as written.

## 2026-10-06 — Foundation Sync was skipped, so it got three guards

The changes of 2026-10-05 went further than ADR 0001 recorded.
`the-architect` stopped being "decides, never implements": its blueprint
now lets it make a small change itself, use the shell and version
control as any session does (committing only when asked), and delegate
to `researcher`, `deneir` and `writer`. All six agents also got the same
"show first, then write" rule in their "Write permissions" section.

**What went wrong.** Those edits were made in the blueprints and the
Claude Code adapter first. `FOUNDATION.md`, `README.md`, ADR 0001 and
the OpenCode adapter kept describing the old agent. Nobody noticed
until Shadow Glass was recompiled from the changed blueprints and the
person asked whether the harness still agreed with its own philosophy.
The philosophy did hold. The process did not: the cascade ran in the
wrong order, and most of it had not run at all.

**Why it could happen.** Foundation Sync was a rule in one agent's
blueprint. A session that was not that agent could edit a blueprint
without ever meeting it.

**What changed** (ADR 0002):

- **Order.** A change that fires the cascade starts in `FOUNDATION.md`,
  for every agent and every session.
- **Commit gate.** Nothing from such a change is committed until the
  cascade is closed.
- **`construct` checks.** It compares `FOUNDATION.md` with the
  blueprints before compiling and names any disagreement in its report.
- An adapter's own format detail does not fire the cascade; a change in
  `FOUNDATION.md` does require checking every adapter.

Files updated in this pass: `FOUNDATION.md`, `CONSTRUCT.md`, the
`the-architect` blueprint, the OpenCode adapter, `README.md`, ADR 0002
(new) and a dated note on ADR 0001.

**Honest notes.**

- The first step of this very cascade, the `FOUNDATION.md` edit, was
  written while the session was still in plan mode. The text was the
  approved one, but the write should have waited.
- No `docs/learning-*.html` page exists, so that step had nothing to
  update. `docs/project-snapshot-2026-09-06.html` is a dated record and
  was left as it is.
- The verifier's grep for stale wording was run on 2026-10-06 and came
  back clean in `FOUNDATION.md`, `README.md`, `CONSTRUCT.md` and
  `hangar/`. It did surface one more thing: the OpenCode adapter's
  `mode` table said `programmer` could be delegated to by
  `the-architect`, which the blueprint denies. Corrected.
- Free Wings was recompiled for Claude Code to close the cascade, and
  only then was this change committed. Shadow Glass is still to be
  recompiled; `construct`'s new check has not been exercised by a real
  run yet.

## 2026-10-05 — The Architect records its own decisions, and each tool's terms stay in its adapter

The first product session in Shadow Glass since the harness was set up
showed two things the blueprints had wrong. Both were fixed the same
day, and the fix was tested by recompiling Shadow Glass.

**`the-architect` could decide but not record.** Its blueprint said it
"doesn't implement, and doesn't observe, and doesn't write", and it was
compiled with read-only tools. In practice nobody could save a
multi-step plan, a dated note on an existing ADR, or the roadmap in a
project's `FOUNDATION.md`: `programmer` refuses `FOUNDATION.md`, and
`writer`, `researcher` and `deneir` have no permission in those places.
`the-architect` made those decisions and handed them back as text for
someone else to paste. It also could not run `git status`, `git log` or
`git diff`, so it could not explain two reverted commits without the
calling session pasting them in.

Three alternatives were weighed (ADR 0001, the first ADR about the
harness itself): keep it read-only and save by hand; give those writes
to another agent; or let the one that decides be the one that records.
The third was chosen:

- It writes only the records of its own decisions — ADRs and dated
  notes on existing ones, plans (`docs/specs/plan-<short-name>.md`), and
  the target project's `FOUNDATION.md`. Never code.
- Never on its own initiative: show the exact text and path, wait for
  explicit approval, write only what was approved.
- It reads the repository's history with read-only git commands and
  never changes it.
- It still recommends the next agent instead of invoking it — now
  stated as a design choice, not as an unverified limit — and hands
  over a ready-to-paste message, separating what was verified from what
  is assumed.

The honest cost: the approval rule and the read-only git rule are
**text in the blueprint**. A tool that grants "write" or "shell" grants
it whole, so no tool list enforces them. The agent has to follow the
rule itself.

A **plan** is new vocabulary that came with this: when a piece of work
is too large for one spec, the plan sits above the specs, in the same
folder, told apart by the `plan-` prefix and by having no number.

**Tool-specific words had leaked into the harness.** "Subagent" was in
`FOUNDATION.md`'s glossary with a meaning borrowed from one tool, and
the two adapters described themselves by comparison with each other.
Now:

- "Subagent" is not harness vocabulary. It belongs only in the adapter
  of a tool that has the concept, with that tool's meaning.
- Each adapter describes its own tool only and never refers to another.
- Everything `construct` compiles for one tool speaks only of that
  tool, even where a blueprint names another tool's file as an example.
- `construct` writes only the outputs its adapter lists and leaves
  every other file in the tool's directory alone — a project's own
  settings stay as they are.
- The Claude Code adapter is `claudecode.md`, and now records how each
  agent is best opened there (as the session itself, or delegated to),
  with what was observed on 2026-10-05 marked as observed, not as
  documented.

**Foundation Sync got a scope.** The cascade belongs to Free Wings. A
target project runs it only if its own `FOUNDATION.md` adopted it;
otherwise that project regulates itself, and `the-architect` does not
present the cascade as something it conducts there.

**Tested the same day.** `@CONSTRUCT @HARI-SELDON` was run against
Shadow Glass in Claude Code (recompile). `the-architect` came out with
the tools the adapter lists and with the new "Write permissions" and
"Reading the repository's history" sections; the compiled copies of
`the-architect` and `programmer` dropped the blueprints' mention of
another tool's file, as the new rule requires. The run also showed the
rule about untouched files from the other side: Shadow Glass's local
`.claude/settings.json` was missing, and `construct` reported it
instead of recreating it.

**Foundation Sync for this change**: `FOUNDATION.md`, `README.md`, the
ADR and this entry are done. Still open:

- `construct` was re-run for Free Wings itself at 17:37 (-03), in
  Claude Code, detected from the runtime environment. Mode: recompile.
  It generated `CLAUDE.md` and `.claude/` (six agents, three skills)
  from the current blueprints, with no issues. The files for the other
  supported tool still date from 2026-09-22 and describe the old
  `the-architect`: `construct` compiles only for the tool it runs in,
  so they stay stale until it is run there.
- No `docs/learning-*.html` page exists for this change.
- The OpenCode adapter mapped `the-architect` to read-only tools. It was
  corrected later the same day to enable `write`, `edit` and `bash`
  (dated note on ADR 0001), but that has not been tested inside
  OpenCode.
- `programmer` still refers to a `grilling` skill that has no
  blueprint, and a few paths in the compiled bodies resolve against
  this repository rather than the target project.

## 2026-09-06 — `loop-status`: a fourth skill, making loop engineering visible

A request for a standing message pattern — whenever a session is
mid-loop, show which agent is active, which skills were used, the full
context of that part, and what's next, plus how many steps are done,
current, and left. Rather than invent a format from nothing, this maps
directly onto loop engineering's own four structural pieces (already
grounded via `researcher`, see `docs/reading-list.md`): trigger,
topology-in-progress (current agent + skills used), step count, and the
pending stop rule (next step). Not a new idea layered on top of loop
engineering — the same anatomy, made visible on request.

New skill: `loop-status` (the fourth, alongside `construct`,
`write-diary`, `write-article`). Available on demand in any phrasing
("where are we," "status," "onde estamos," or `/loop-status` directly),
and shown proactively only at real checkpoints — the start and end of a
multi-step cascade or multi-piece implementation — deliberately not on
every message, since that would itself become exactly the kind of
context bloat `observer`'s own grounded signals exist to watch for.

One honesty rule carried over directly from earlier corrections in this
same session: the step count is only ever a real "k of n" for an actual
fixed cascade (Foundation Sync's five steps, a numbered spec). For
open-ended dialogic work with no real total to count against, the block
says so qualitatively ("early," "wrapping up") rather than fabricate a
number — the same false-precision trap this project already declined
once, in the invented "Validator" formulas.

## 2026-09-06 — `observer` captures session identity, corrected before it shipped

A request came in to have `observer` "ask which model" is running each
session, with specs, plus a harness-structure snapshot and per-session
results — and to add the same to `construct`. Caught immediately, before
writing anything: "ask the model which model it is" is exactly the
self-report pattern already flagged as unreliable a few messages earlier
in this same conversation, in the MAL rejection above. Implementing it
anyway would have quietly contradicted a rule this project had just
committed to.

The actually reliable version, implemented instead: model identity comes
from a real source — the harness's own exposed session context (Claude
Code states its own model plainly, not something to guess at), a tool's
own configuration when one exists, or asking the person directly, since
they're the one who chose it. Never by asking the model to introspect
conversationally. If none of those is available, `observer` says so
plainly rather than fabricating a name.

`observer` now captures this, plus a short harness-state note (agent/
skill count, anything recently changed), as the very first thing it does
— before even reading `FOUNDATION.md` — and also now logs, per
observation, which agents/skills were actually used and a one-line note
on how each went. `construct` picked up the same reliable
model-identification step, passively logged only (explicitly not used
to change generation behavior — that would just be MAL again under a
different name) — its purpose is to make the existing, never-empirically-
tested "CLAUDE.md dense for a strong model, AGENTS.md explicit for a
weaker one" split checkable later against `observer`'s own real records,
instead of staying an untested assumption indefinitely.

## 2026-09-06 — A "Model Adaptation Layer" proposal, declined; `observer` gets grounded signals instead

A second proposal arrived, "MAL" — a dynamic system that would detect
which LLM is running (by asking the model its own name/version and
parsing the answer) and have The Architect adjust context size, query
complexity, and iteration count per model, with "The Validator"
reporting on it. Declined, for reasons distinct from the earlier PDF's
problem (this one wasn't fabricated citations — it's an engineering
proposal with real, checkable flaws):

- Self-reported model identification is a known-unreliable pattern —
  models frequently don't know their own exact version, or the harness
  hosting them doesn't expose it. Building adaptation logic on top of an
  unreliable detection step is building on sand.
- It assumes "The Validator" exists to report into — the same agent
  already declined as originally specified.
- The actual problem it's solving — different models need different
  treatment — already has a working, much cheaper answer in this
  harness: `CLAUDE.md` (dense, for a strong model) versus `AGENTS.md`
  (explicit, for a possibly weaker one), compiled once by `construct`,
  not detected at runtime.
- No evidence surfaced that this project actually juggles multiple,
  wildly different-capability models within a single working session —
  the real trigger MAL assumes. Building for a hypothetical, unobserved
  problem is exactly what this harness's own principles (smallest
  correct change, no abstraction the project doesn't need yet) already
  push back on. If it becomes a real, observed problem later, real prior
  art already exists to reuse (LiteLLM, OpenRouter-style model routing)
  rather than reinventing it from scratch.

Instead of a new agent, `observer` picked up the actual, grounded
responsibility: a small set of research-backed signals (task shipped,
time vs. gut-feel estimate, whether context needed a manual mid-task
correction — the honest low-infrastructure proxy for context rot the
research actually supports — and a short subjective note), folded into
the same observation account it already produces. Deliberately not a
score or a formula — the exact trap the earlier "Validator" proposal
fell into. Reusing an existing agent's scope instead of adding a new one
for every new concern is itself the point: this harness already worried,
out loud, about validation work turning into bureaucracy for its own
sake, and multiplying agents is how that actually happens.

## 2026-09-06 — A pseudo-scientific PDF, and a new checkpoint rule for `researcher`

A long document arrived proposing "The Validator" — a new agent built to
implement ten formula-heavy metrics (an "Índice de Reversibilidade," a
"Medida de Impacto Cognitivo," etc.), presented as grounded in academic
literature with a full numbered bibliography. Checked before building
anything on it, not assumed: several numbered references in that
bibliography (brain-computer interfaces, quantum circuit decoherence,
machine unlearning) aren't about software architecture at all and don't
appear cited anywhere in the document's own body text — a strong sign of
citation padding from an under-curated "deep research" tool output, not
genuine grounding. The reversibility formula's own cited sources turned
out to be about literal building demolition/reuse (circular-economy
architecture, the physical kind), with the formula itself invented, not
derived from anything in those sources. Flagged plainly instead of
building "The Validator" as specified — the same "verify before
building" discipline this project already learned from the SDD mistake,
applied here before a much larger investment, not after.

The response to this was to hand it to `researcher`, not to design an
agent from an unverified source. But a new requirement came with it:
when `researcher`'s job is *validating or comparing data or metrics* —
not just checking one fact — it must not hand off or recommend a next
step in the same report as its findings. It has to end with a real
comprehension check first, and wait for the person to actually confirm,
in their own words, that they understand, before anything moves forward.
This is Freire's dialogic principle again, but tightened into a hard
gate specifically for this kind of task, because the risk this time
wasn't "banking" a wrong implementation decision — it was banking a
*metric that sounds authoritative without being genuinely understood by
anyone*, which is arguably worse, since a false sense of "this is
scientifically validated" is harder to walk back later than a plain
wrong guess. Documented honestly in `researcher.md` itself: a subagent
can't literally pause mid-execution for a live reply, so the rule is
implemented as "the report stops short of recommending next steps" — the
actual gate is enforced by whoever relays the report back to the person,
not inside the subagent's own single execution.

A first real research brief was then handed to `researcher`, covering
three threads: which parts of the PDF's academic grounding are real
versus fabricated; what current, legitimate literature actually says
about context/token efficiency for LLM coding agents (a real, active
research area — "lost in the middle," context rot — relevant to a
harness whose own `LEARNING_LOG.md`/observations/ADRs only grow larger
over a project's lifetime); and whether real prior art exists for a solo
developer validating whether an AI-assisted harness is actually helping.

**Result of that run**, independently re-verified via live search, not
from the flagged PDF: the earlier suspicion held up. Cognitive Load
Theory, Shannon entropy, DORA, and SPACE are all real, established —
but none of them actually derive the specific formulas the PDF built on
their names (a percentage-reduction cognitive-load formula, a
reversibility formula); the math was invented, the names borrowed for
credibility. "Reversibility" as a formal, measurable ADR metric wasn't
found anywhere in real software-engineering literature — only as an
informal heuristic ("defer irreversible decisions") and in the
mismatched physical-building sources already flagged. ADR-as-graph
contradiction detection turned out to be real but genuinely young
(2024-2026 papers, one explicitly a "vision" paper, not an established
technique) — worth knowing about, not worth treating as settled.

The context/token thread came back much stronger: "lost in the middle"
and "context rot" are well-documented and current, and real,
low-infrastructure, embedding-free heuristics already exist in practice
— budget-by-category with alert thresholds, recency-based pruning,
"observation masking" (dropping stale tool output wholesale) preferred
over LLM summarization specifically because naive summarization has a
documented failure mode of smoothing over how stuck an agent actually
is. Real prior art exists for pruning a growing log for LLM context
specifically (not invented for this project) — with the same
summarization-smooths-over-severity caveat applying directly to this
project's own `LEARNING_LOG.md` if it's ever auto-summarized.

For whether AI assistance actually helps a solo developer: the closest
real research (GitHub Copilot studies) is genuinely mixed — real gains
in some controlled studies, no significant effect in at least one — so
there's no single citable number to anchor a productivity claim on. The
honest minimal check `researcher` synthesized from what the literature
actually supports: track a small number of directly observable things
(did the task ship, rough time vs. gut estimate, did context need a
manual correction mid-task, a periodic subjective note) rather than a
composite formula the underlying research doesn't support.

Per `researcher`'s own new checkpoint rule, its report ended with a
plain-terms summary and a direct question back to the person, instead of
recommending what to build next — no context-checker agent designed yet
as a result of this entry; that's still an open next step, deliberately
left open here rather than closed.

## 2026-09-06 — Verifying a second time, an ADR judgment call, and dividing work in two agents

Follow-up to the previous entry, three real refinements:

**The identifier question deserved a second real check, not an
assumption built on the first one.** The person asked directly: could
`the-architect`'s technical identifier include "the," not just its file
name and display name? The earlier entry had checked Claude Code's docs
once and concluded the identifier had to stay plain `architect` (no
spaces or capitals allowed). Re-checking the *same* rule for this new
question found what the first pass hadn't needed to notice: kebab-case
allows hyphens, and `the-architect` is entirely valid. There was no
remaining reason to keep the file name and the identifier different once
that was seen — so the split from the previous entry was undone.
Identifier, file name, and display name are now all `the-architect` (in
prose: "The Architect"). Propagated everywhere the split had just been
written down: `the-architect.md` itself, `programmer.md`, `observer.md`,
`writer.md`, `researcher.md`, `FOUNDATION.md`, `CLAUDE.md`/`AGENTS.md`,
`README.md`, `docs/project-snapshot-2026-09-06.html`. The lesson worth
keeping isn't the specific fact (kebab-case allows hyphens) — it's that
verifying a claim once doesn't cover every question that claim later
turns out to be adjacent to; the follow-up question got its own real
check rather than reasoning from the first answer.

**The Architect now owns a judgment call about ADRs, not just the fixed
Foundation Sync cascade.** The five-step cascade (`FOUNDATION.md` →
`construct` → `README.md` → `LEARNING_LOG.md` → `docs/learning-*.html`)
always runs. Whether a harness change is also significant enough — a
real architectural fork, with real alternatives weighed, not just any
addition — to deserve its own new entry in `docs/decisions/` is a
separate, judgment-based decision, now explicitly The Architect's to
make, following the existing "rare, one per genuine fork" ADR standard.

**"Divide and conquer, and let the person try first" — specific to
`programmer` and `tester` only, not a harness-wide rule.** Both now work
in small, deliberately divided steps (one function, one command, one
test at a time), split anything genuinely complex further, and actively
check the person's own understanding while working — asking what they'd
do or expect before revealing an answer, and sometimes letting them
attempt a piece themselves first, guiding from what they actually
produce rather than always producing the answer first.

**Modular & Self-Sufficient Documentation was reinforced as permanent,
not a one-time pass** — explicit in `FOUNDATION.md`, `CLAUDE.md`/
`AGENTS.md` now: every new agent, skill, or piece added to this harness
going forward is expected to carry its orientation note from the moment
it's created, and The Architect's own Foundation Sync verifier is
expected to check for it before treating a cascade as done.

All four changes propagated through the same Foundation Sync cascade
they describe — `FOUNDATION.md` first, then `CLAUDE.md`/`AGENTS.md`,
`README.md`, this entry, and `docs/learning-free-wings.html` (kept
uncommitted, as usual) — verified with a real grep for the old bare
`architect` identifier across the repository rather than trusted from
memory, the same verifier step this entry itself is describing.

## 2026-09-06 — `tester`, The Architect rename, Foundation Sync, and a documentation convention

Four real additions in one dialogue, all traced back to concrete things
the person asked for, none invented independently:

**`tester` (provisional name).** A sixth agent, testing whatever
`programmer` just built, in the same explain-first order `programmer`
itself uses: what will be tested, why, how — shown transparently while
it runs, not just reported as a pass/fail. Its closest neighbor is
`programmer`, extending what used to be a two-agent pair
(`researcher` ↔ `programmer`) into a three-agent chain:
`researcher` → `programmer` → `tester`. It inherits a real limit already
learned on this harness's own first target project: a GUI or networking
test binary on macOS gets run by the person in their own terminal, not
launched through this agent's `Bash` tool. The name is explicitly
provisional — a shorter, combined "reviewer+tester" name may replace it
later.

**"The Architect."** The `architect` agent gets a Matrix-style display
name in prose, matching the character it was already named after. Before
implementing this literally, Claude Code's own documentation was checked
directly (not assumed) for what a subagent's `name:` frontmatter field
actually allows: lowercase kebab-case only, no spaces, no capitals — so
"The Architect" could never be the literal invocation identifier. The
same documentation confirmed a subagent's filename doesn't have to match
its identifier at all, which is what made the actual fix possible: the
file is renamed `architect.md` → `the-architect.md`, the identifier
stays `architect` (unchanged, avoiding a much larger rewrite of every
existing cross-reference to it), and the file's own prose now explains
this split plainly rather than leaving it implicit.

**Foundation Sync.** A new, named responsibility for The Architect: any
dialogue that changes how this harness itself works — a new or renamed
agent, a changed behavior, a new standing rule — triggers a fixed
cascade (`FOUNDATION.md` → `construct` → `README.md` → a
`LEARNING_LOG.md` entry → `docs/learning-*.html`), verified by grepping
for the actual stale reference rather than trusted from memory, and not
considered finished until every file in the cascade has been checked.
This formalizes, as a real named rule, exactly the pattern this log
itself has been following by hand for the last several entries.

**Modular & Self-Sufficient Documentation.** A new standing convention,
credited honestly to where it actually came from: a LaTeX tutorial file
the person built for someone else's genuine first contact with LaTeX and
Overleaf, deliberately written so any section could be read on its own,
each one explaining itself rather than assuming everything above it had
already been read. Applied here: every agent/skill file now opens with a
short orientation note (what kind of file this is, its nearest
neighbors), and every agent is expected to apply the same standard when
explaining something to the person that they don't yet understand —
assume no prior context, orient before explaining.

All four propagated through `FOUNDATION.md`, `CLAUDE.md`/`AGENTS.md`,
`README.md`, `docs/reading-list.md`, and `docs/project-snapshot-2026-09-06.html`
in the same pass, verified with a real grep for stale `architect.md`
references and stale agent counts rather than trusted from memory — the
Foundation Sync verifier step, used on itself the same day it was
written down.

## 2026-09-06 — Proximity between agents: not every referral needs `architect`

A real gap in "recognize and refer," caught by the person right after
`architect` was built: the rule as written treated all five agents as
equally distant from each other, which meant every mismatch could end up
bouncing back through `architect` even when the right next agent was
already obvious to whoever hit the mismatch first — a wasted round trip.
The concrete example given: on a real team, a front-end engineer and a
back-end engineer talk constantly and share most of their tools and
vocabulary; a front-end engineer and a designer share noticeably less of
that, even though both also talk to the front-end engineer. Roles that
work adjacent to each other end up knowing enough about their neighbor's
job to hand off directly, without needing a manager to broker every
single handoff.

Mapped onto this harness's five agents, using what each agent's own file
already said it reads from or hands off to (not a new claim invented for
this) — two pairs turned out to already be exactly this kind of
neighbor: `observer` and `writer` (an observation exists specifically to
become a piece of writing), and `programmer` and `researcher` (grounding
a decision before implementing it non-trivially is already where the two
hand off). `architect` bridges both pairs rather than sitting equally
close to all four — it's the one to ask when the right next agent
genuinely isn't obvious, or a request needs more than one hop across both
pairs, not the default first stop for every mismatch.

Added a "Proximity between agents" section to `architect.md` explaining
the mapping, and updated every other agent's "Recognize and refer"
section to name its own nearest neighbor and refer straight to it when
that neighbor alone resolves the request. Propagated into
`FOUNDATION.md`, `CLAUDE.md`/`AGENTS.md`, and `README.md` too, so this
doesn't only live in one file — the same drift this harness exists to
prevent.

## 2026-09-06 — `architect`, grounded in loop engineering instead of assumed

A new agent was proposed — `architect`, an entry point that decides which
other agent a task belongs to — leaning on two named references: "loop
engineering" as its structural grounding, and "the most recent edition of
Pressman" as a comparison point. Neither got built on directly. Both were
genuinely unfamiliar enough to flag before designing anything: "loop
engineering" had only been seen in informal videos, not checked against
any real source; Pressman's current edition wasn't known with confidence
either. Both got handed to `researcher` — the agent this project already
built specifically to stop this class of mistake (see the SDD entry
further down this log) — before any design work started.

What actually came back: "loop engineering" traces to one real, checkable
source — Addy Osmani (a director on Google's Cloud AI team), in an essay
called *"Practical Loop Engineering,"* published on his own Substack on
2026-06-07 and syndicated with his permission by O'Reilly Radar shortly
after. Every source checked agrees on the same four structural pieces a
real agentic loop needs: **trigger, topology, verifier, stop rule**.
Pressman & Maxim's *Software Engineering: A Practitioner's Approach*
checked out too — 9th edition, the most recent one found — but unlike the
loop-engineering sources, which are free blog posts, it's a paid
textbook. Both facts, and the honest difference in accessibility between
them, are recorded in the new `docs/reading-list.md`, not just asserted
here.

`architect`'s own procedure was then built to mirror those four pieces
directly: its trigger is a request from a person or from another agent
that recognized a task wasn't its own job; its topology is the actual
recommendation it produces (which agent, or ordered sequence, fits);
its verifier is checking that recommendation against the target
project's real `FOUNDATION.md` and the recommended agent's own stated
scope; its stop rule is that once a recommendation — or an honest "this
fits none of them" — is given, its job for that request is done.

Alongside `architect`, a standing rule called **"recognize and refer"**
was added to every existing agent (`programmer`, `observer`, `writer`,
`researcher`): when a request falls outside an agent's own defined
scope, it says so and names which other agent fits better, instead of
attempting the work anyway or staying silent about the mismatch.
`FOUNDATION.md`, `CLAUDE.md`/`AGENTS.md`, `README.md`, and
`docs/learning-free-wings.html` were all updated to reflect five real
agents (not "programmer and observer built, three more planned") and
this new rule, rather than letting any of them drift stale the way
Shadow Glass's own `CLAUDE.md`/`AGENTS.md` pair once did before this
harness existed.

## 2026-09-06 — Skills weren't broken by session timing — they were the wrong shape

First real test of `construct`/`write-diary`/`write-article` as actual
invoked skills (not manually simulated, like every earlier "test" this
session): all three came back `Unknown skill`. The session had already
been restarted once specifically to pick up new skills, which made
"needs another restart" a reasonable-sounding next guess — and that
guess got written down (in this project's own snapshot page) as if it
were a confirmed finding, before actually being checked.

The real cause, found by comparing against an already-working skill
(`grilling`): Claude Code's real convention is a **folder** per skill,
`~/.claude/skills/<name>/SKILL.md` — not a flat `~/.claude/skills/
<name>.md` file. Every skill this project made was the wrong shape from
the very first one. Restructured all three into
`<name>/SKILL.md`, re-pointed the global symlinks at the folders instead
of the files — all three loaded correctly on the very next invocation,
same session, no restart involved at all.

Also corrected the false claim itself, in the snapshot page it was
written into, rather than leaving it standing once disproven.

Then actually ran all three for real: `construct` scaffolded a brand-new
directory's `docs/decisions/`, `docs/specs/`, `docs/observations/`, and
`docs/LEARNING_LOG.md` from `hangar/` correctly, and correctly stopped
before fabricating any `FOUNDATION.md` content. `write-diary` and
`write-article` both produced real, grounded output against Shadow
Glass, reverted/deleted immediately after, no test commits anywhere.

## 2026-09-06 — `CLAUDE.md`/`AGENTS.md` gitignored, not committed

Caught by the person, not found through any process: committing files
that are 100% regenerated from a tracked source (`FOUNDATION.md`) is the
same anti-pattern as committing a `build/` folder — and it silently
assumed every future contributor needs every supported tool's file, not
just the one they actually use. Fixed: both gitignored, removed from
tracking (`git rm --cached`, kept locally), `FOUNDATION.md`/`CLAUDE.md`/
`AGENTS.md`/`README.md` updated to describe and explain the change.
Framed as a general option any project under this harness can take, not
a rule forced onto Shadow Glass (which keeps them committed, its own
already-established practice).

## 2026-09-06 — `hangar/`: scaffolding a new project without any copy-paste

Real design correction, caught by the person before any code was
written blind: the first version of "what a new project needs to adopt
this harness" was going to be a folder the person manually copied files
out of — called `template/` at first. Two things wrong with that, both
caught in conversation, not found later:

1. **The name.** "Template" said nothing about what the folder actually
   was. Tried "runway" next (an aircraft needs one before it flies) —
   misread as "runaway" (something out of control), which is close to
   the opposite of the intended meaning; a real reminder that a name
   only works if it reads right, not just if the reasoning behind it is
   sound. Landed on **`hangar`** instead — where a plane is prepared
   before it flies — same aviation register as the rest of this
   project's naming, and it read correctly on the first try.
2. **The mechanism.** Manual copy-paste directly contradicts this
   harness's own reason for existing — the entire point of `construct`
   was to stop hand-maintaining things that a skill could keep in sync
   automatically. `hangar/` is a **blueprint construct reads**, not a
   folder a person copies. `construct` was extended: finding no
   `FOUNDATION.md` in a target project no longer just stops and offers
   conversation — it now also scaffolds `docs/decisions/`,
   `docs/specs/`, `docs/observations/`, and a `docs/LEARNING_LOG.md`
   skeleton automatically, using `hangar/`'s own copies as its
   reference, before starting the dialogue that still — correctly,
   deliberately — cannot be automated: a project's actual
   `FOUNDATION.md` content has to come from the person, not be guessed.

Not yet tested end to end (no real new project has gone through this
scaffolding path yet) — `README.md`, `FOUNDATION.md`, the generated
`CLAUDE.md`/`AGENTS.md`, and `construct.md` itself were all updated to
describe the new mechanism; the mechanism's actual first live use is
still pending.

## 2026-09-05/06 — Founding: from "Harness Journal" to Free Wings

Born out of a Shadow Glass session (2026-09-04), during the NVENC-vs-
FFmpeg decision: the back-and-forth pattern that resolved it — propose,
get pushed back on with a real argument, genuinely reconsider, resolve
what's left via `grilling`'s round-based questions — got named
"Architecture Grilling," and the person wanted a place to write about
harness engineering itself, not just Shadow Glass's own technical
progress.

**The core pattern, arrived at through its own real pain, not designed
up front**: Shadow Glass's `CLAUDE.md`/`AGENTS.md` had to be hand-edited,
separately, every time something changed — they drifted. The fix: one
dense, tool-agnostic `FOUNDATION.md` per project, with a `construct`
skill generating `CLAUDE.md`/`AGENTS.md` (and any future tool's file)
from it. Verified twice, for real: once regenerating from a first draft,
once propagating an actual name change (Harness Journal → Free Wings)
through both generated files correctly.

**Named Free Wings (Asas Livres) on 2026-09-06.** Two failed rounds of a
formal naming brief (Freire/Dumont, bilingual, metaphor, no brand
conflicts) before the person just decided on their own: "Wings" for
Santos Dumont's flight, "Free" for Freire's liberation — neither half
needing the other person's name attached to be legible.

**Two real process corrections this session, both worth remembering as
a pattern, not just isolated mistakes:**
1. An `ExitPlanMode` approval got treated as if it meant "the user
   agrees with the recommendation written in the plan" — it didn't;
   approving a plan is a mechanical gate, not endorsement of every open
   question inside it.
2. Spec-Driven Development got asserted as "exactly what we already
   built" without checking the actual current definition first, or
   asking whether the person's own source for the term agreed. Corrected
   by looking it up for real (not from memory) and asking directly
   before writing anything — landed on a more honest conclusion: the
   *principle* matches (spec as primary artifact, output as regenerable),
   but classic SDD drives *code*; this harness applies the same
   principle to *harness configuration* instead, one layer removed from
   the textbook case, not identical to it.

**Built this session**: the `construct` skill; three general-purpose
agents (`programmer`, `observer`, `writer`) — reusable by any project
under this harness, not tied to Shadow Glass — and three writing skills
(`write-diary`, `write-article`, `write-linkedin-post`) that read
`writer.md` as their single source instead of duplicating its themes.
Also added `docs/specs/` (fed by `grilling`, same mechanism ADRs already
use, different destination depending on scale) as a third document type
alongside ADRs and the log.

**Corrections made to the agents after first drafting them, worth
remembering as design lessons**:
- `programmer` originally said explanation and implementation "arrive
  together, neither first" — wrong; the actual intent is explain first,
  then implement while continuing to teach through the code's own
  comments, not a simultaneous, undifferentiated blend.
- `observer` was drafted fully read-only, with no way to persist what it
  observed — meaning an observation would vanish the moment the
  conversation ended. Fixed with a narrowly-scoped `docs/observations/`
  folder it can write to, and nothing else.

**Shadow Glass got its own `FOUNDATION.md`** (2026-09-06) — the first
real target project under this harness, though its helper/cross-project
wiring hasn't been built or tested yet.

**Real gaps identified before closing this session, some resolved
same-day, some deferred:**
- No spec was written for any of today's own work, despite the rule
  just being established — an honest inconsistency, not swept under.
  Specs are planned to actually start once `programmer` is tested
  against Shadow Glass.
- `programmer`/`observer`/`writer` and the three writing skills were
  unused until this entry — only `construct` had real, repeated
  validation before today.
- No `LICENSE` yet, on a public repository.
- No human-facing `README.md` yet — everything written so far
  (`FOUNDATION.md`, `CLAUDE.md`, `AGENTS.md`) is AI-instruction-shaped,
  nothing aimed at a person landing on the GitHub page cold.
- `docs/decisions/` exists as a folder but is still empty — today's real
  decisions (adopting the spec/grilling pattern, the final name) live in
  `FOUNDATION.md`'s running prose, not as their own ADR files.
- The `simstim`-or-similar scaffolding skill for onboarding a brand-new
  AI tool this harness doesn't support yet is still just a name, not
  built.

**Next steps**: license decision, README (with usage instructions for a
project adopting this harness, and a short Freire/Santos Dumont section
for anyone arriving from outside), a directory Snapshot of this
repository once everything above settles, and real tests of the
untested agents/skills against Shadow Glass.

## 2026-09-11 — `construct` bootstrapped `.opencode/` from FOUNDATION.md

AI-Assisted Tool detected: OpenCode. Target: Free Wings itself. Action: Generated `.opencode/AGENTS.md` (project root), `.opencode/agents/` with compiled agent blueprints (programmer, tester, deneir, writer, researcher, the-architect), and `.opencode/skills/` with compiled skill blueprints (write-diary, write-article, loop-status). All derived from `FOUNDATION.md` and `hangar/blueprints/` via the OpenCode adapter. No issues encountered.

## 2026-09-15 — construct bootstrapped .opencode/ from FOUNDATION.md

AI-Assisted Tool detected: OpenCode. Target: Free Wings itself (bare @CONSTRUCT). Mode: recompile. Action: Generated `AGENTS.md` (project root), `.opencode/agents/` with compiled agent blueprints (programmer, tester, deneir, writer, researcher, the-architect), and `.opencode/skills/` with compiled skill blueprints (write-diary, write-article, loop-status). All derived from `FOUNDATION.md` and `hangar/blueprints/` via the OpenCode adapter. No issues encountered.

## 2026-09-22 — construct recompiled for OpenCode, verified adapter field formats

Rerun of `@CONSTRUCT` (bare — target Free Wings itself, mode: recompile). AI-Assisted Tool detected: OpenCode, from the runtime environment (`OPENCODE=1` env var), not from directory presence. Action: regenerated `AGENTS.md` (project root) and `.opencode/agents/` (programmer, tester, deneir, researcher, writer, the-architect) and `.opencode/skills/` (`loop-status`, `write-article`, `write-diary`) from `FOUNDATION.md` + `hangar/blueprints/` via the OpenCode adapter.

Followed the adapter's fixed mappings for agent frontmatter rather than guessing: `mode` (the-architect → primary, the rest → all) and the boolean `tools` record (researcher got `webfetch`/`websearch: true` since this OpenCode version exposes those named tools; no `Agent(...)`-style chaining entries for the-architect). Skills were compiled to folder-per-skill `SKILL.md` with `name`+`description` only — no `tools` field, since the OpenCode skill schema doesn't validate it. Confirmed `.gitignore` already covers `.opencode/` and `AGENTS.md`. No issues.

## 2026-10-06 — construct compiled for Claude Code, first run with the shared rules file

Run of `@CONSTRUCT` (bare — target Free Wings itself, mode: recompile). AI-Assisted Tool detected: Claude Code, from the runtime environment (`CLAUDECODE` and `CLAUDE_CODE_ENTRYPOINT` env vars), not from directory presence — `.claude/` did not exist yet. Action: generated `CLAUDE.md` (project root), `.claude/agents/` (deneir, programmer, researcher, tester, the-architect, writer) and `.claude/skills/` (`loop-status`, `write-article`, `write-diary`, each as `<name>/SKILL.md`) from `FOUNDATION.md` + `hangar/blueprints/` via the `claudecode.md` adapter. Each compiled agent ends with the content of `hangar/blueprints/shared/agent-rules.md`.

`tools` taken verbatim from the adapter's table: listed for `deneir`, `researcher` and `writer`, omitted for the other three. The session was in plan mode, so the run was presented as one plan and written after its approval.

Consistency check (`FOUNDATION.md` against the blueprints): agents and skills agree — same six, same three, same names and roles. Named, not corrected: a stray fragment `generated from it.` on the last line of `FOUNDATION.md`, and a missing blank line before its `## Modular & Self-Sufficient Documentation` heading.

Deviations: (1) the adapter says to strip the HTML orientation note from agents and is silent for skills; it was stripped from skills too, since "Lives in `hangar/blueprints/skills/`" is false in a compiled file. (2) In `programmer`, the example list of generated files was cut to `CLAUDE.md` alone, per the rule that a compiled output speaks only of the detected tool.

## 2026-10-20 — construct recompiled for Claude Code, notes reach the compiled agents

Run of `@CONSTRUCT` (bare — target Free Wings itself, mode: recompile). AI-Assisted Tool detected: Claude Code, from the runtime environment (`CLAUDECODE`, `CLAUDE_CODE_ENTRYPOINT`). The stamp in `CLAUDE.md` (`15b6654…`) no longer matched `git hash-object FOUNDATION.md` (`4538135…`): `FOUNDATION.md` had gained `docs/notes/` and the glossary, uncommitted. Compiled from the working tree as it stood.

Generated: `CLAUDE.md` (new stamp; `docs/notes/` in the structure, a "Notes and glossary" convention, `deneir` now writing into `docs/notes/deneir/`, the shared rules no longer listed by name), the six `.claude/agents/` files (each ending with the shared rules, now including "Verified or assumed" and "Notes"), and the three `.claude/skills/<name>/SKILL.md`. `tools` verbatim from the adapter's table. The `description` of `writer` and `write-diary` changed with their blueprints: `docs/observations/` became `docs/notes/`.

Consistency check (`FOUNDATION.md` against the blueprints): same six agents, same three skills, same names and one-line roles. No disagreement found. Verified by grep: no `docs/observations` left in any compiled output.

Deviations, as on 2026-10-06: the orientation note was stripped from skills too, and `programmer`'s example list of generated files was cut to `CLAUDE.md` alone.

## 2026-11-06 — `engenir`: a project picks its implementer

The second project under the harness (working name "seeker": find job
openings on ATSs such as Ashby, Lever and Workable, match each against
the résumé, and fill the application form with a browser) has a
different goal from Shadow Glass. Here the person chooses the
technologies and explains what he wants, and the work should get built
fast. `programmer`'s teaching would only slow it down.

Weighed: a "direct mode" inside `programmer`, which would be one agent
with two opposite behaviors; dropping the teaching, which would break
Shadow Glass; or a new agent in the same place in the chain. Chosen:
the new agent, `engenir` (the person's name for it, "engineer" in both
languages). It sits between `researcher` and `tester`, writes a spec
before non-trivial work, and does not teach. Instead of the exact text
of each change it shows a summary: what the file will contain and how
it will behave. A project names one implementer in its `FOUNDATION.md`,
never both, and `HARI-SELDON.md` now asks which. `tester` keeps
explaining with either. `programmer` is unchanged for now; an update to
it is expected another day. Recorded as ADR 0005.

Foundation Sync, walked in order: `FOUNDATION.md`, the new blueprint,
the shared rules (the implementer in "Recognize and refer", and the one
exception to "Show first" pointing to `engenir`'s file), `the-architect`,
`tester`, `researcher`, `HARI-SELDON.md`, both adapters; then
`construct` for Claude Code (seven agents, new stamp), the README and
this entry. No `docs/learning-*.html` page exists, and none was created.

The cascade itself used the new form of approval: the person approved a
per-file summary instead of the exact text.

In parallel, `researcher` grounded the seeker's technical premises
(report kept to be saved into the new project once it exists). The main
points: no ATS accepts a candidate's application through its API, since
submitting needs the employer's key, so the browser is the only way to
submit; Playwright fits; Google forbids automated searches and its
Custom Search API is closed to new users; Greenhouse uses invisible
reCAPTCHA, and Ashby has its own spam protection plus application
limits per email.

## 2026-11-06 — `construct` scaffolded Chacal, the second project

Run of `@CONSTRUCT @HARI-SELDON`, target `~/Lab/chacal` (new, no
`FOUNDATION.md`), mode: scaffold. AI-Assisted Tool: Claude Code.

The project's name came out of a long search: "seeker" was the working
name; Argus, Ogum and Wepwawet were weighed; the owner chose **Chacal**
(the jackal, Wepwawet's animal) for its opportunist tone, which matches
what the project openly is: arrive first, use every advantage. Lower
case for the directory.

The scaffold dialogue settled, in the person's words: files in English
and conversation in Portuguese; a private repository, with the owner's
résumé and profile data as input data kept out of git; TypeScript and
Playwright; every harness convention inherited, except the pedagogical
approach, replaced by `engenir` as the implementer (the first project
to use ADR 0005). Foundation Sync adapted: a change to its
`FOUNDATION.md` runs `construct` and goes into its diary.

Generated: `FOUNDATION.md` (approved as a per-file summary, the new
form), `CLAUDE.md` with its stamp, `.claude/agents/` with six agents
(no `programmer`), the three skills, `.claude/settings.json` (opens as
`the-architect`, `defaultMode: default`, as in Free Wings),
`.gitignore`. Deviation from `CONSTRUCT.md`: `docs/research/` was
created to hold the two `researcher` reports written for the project
before it existed. Chacal has no diary yet; its first entry is its own
act. Nothing committed there.

Open: Shadow Glass's `FOUNDATION.md` does not name its implementer
explicitly, and its compiled agents predate `engenir`; to be handled
in a Shadow Glass session.

## 2026-11-17 — A rule in prose is not a rule: `the-architect` becomes the orchestrator

On Chacal, usage reached 90% of the 5-hour limit and 65% of the weekly
one on a Pro plan; `/usage` put 66% on `engenir` and 24% on `tester`.
The cause was small and structural: `the-architect`'s blueprint said
"recommend, don't delegate", but that was only text. The main session
delegated both anyway, and with no `model` set each worker inherited
the session's model. A rule written in prose was not a rule the tool
enforced.

The person did not answer with "cut tokens" but with "understand first,
then change". Six research reports came before any blueprint moved
(`docs/research/`, 2026-11-11 → 2026-11-17). The first one was wrong:
it assumed `engenir` and `tester` ran through `--agent`; the anatomy
report found they ran as delegated workers and corrected it. The
Osmani link in `docs/reading-list.md` pointed to a different post, and
his own text never used the four-part naming the blueprint credited
him with; fixed, and it became the traceability rule: every certainty
points to the research behind it.

Decided, recorded as ADR 0006: `the-architect` is the orchestrator and
the default lead agent, delegating only self-contained work, and
implementation or verification only with a closed spec; it does not
pick a worker's model, since the model passed on a call overrides the
agent file's. "Orchestrator" was chosen against the research, which
said router/coordinator; the ADR says so. Vocabulary: lead agent,
worker, orchestrator; "subagent" stays in the Claude Code adapter.
Specs got a template and a fourth skill, `/write-spec`; models and
effort per agent live in the adapter. Weighed and dropped:
`omitClaudeMd` (every worker would then read `FOUNDATION.md`), spec-kit's
constitution and skills (9 skills, 136 KB), user stories.

Foundation Sync, run the way the person asked: every file first, then
one full consistency audit and one pass of fixes, only then `construct`
(new stamp `f6b61199…`, model and effort in all seven agents,
`write-spec` compiled; deviation: descriptions condensed by hand rather
than copied from Role), then the README. `deneir` observed the range
and this entry comes from its note. A Field Notes page,
`docs/learning-worker-model.html`, explains how a worker's model is
chosen and why that made the cost invisible. Nothing committed yet.

Two slips in the `construct` session: it answered in English to a
Portuguese-speaking person, and it said this entry was not `deneir`'s
job before reading the handoff note that had already decided it was.
Read the note first.

Open: whether `effort` applies under `--agent`; a reliable per-agent
cost measure, needed before changing any model; the S/M/L cut-offs in
the spec's run record; copying the spec template by hand into Shadow
Glass and Chacal.

## 2026-11-23 — Method before measurement: two reports, one correction, a pause

Chacal was recompiled after the ADR 0006 sync and got its
`docs/specs/TEMPLATE.md`, copied by hand; its live cost test waits for
the person's next spec there. Then the open item of 2026-11-17, a
reliable per-agent cost measure, went to `researcher`
(`docs/research/2026-11-23-cost-tracking-per-agent.md`).

The report corrected our own baseline. The token figure a worker
returns is the size of its last request, not what it consumed: a
`deneir` run reported ~28k while its transcript sums ~96k, mostly cache
reads. The table in the cost-tracking note had been read as spend; it
measures context size, and its rows must not be added up. Tool counts
and times stand. The cheapest reliable source it proposes is summing
the transcripts out of band (a `SubagentStop` hook or a script),
undocumented format and all. Not decided; the measurement is Free
Wings work for later. One oddity it left open, a subagent's `meta.json`
saying Opus while its transcript says Sonnet, the person explained: the
main session runs Opus and the agent then runs on its own file's model.
Not verified.

Before any experiment with an agent's model, the person asked what the
academic literature says about testing an agent's quality,
quantitatively and qualitatively, and where our context sits against
the others (`docs/research/2026-11-23-agent-quality-evaluation.md`).
Run-to-run variance can exceed the difference between configurations;
there is no standard number of runs; intervals, not point estimates;
LLM judges and a single human grader both drift; a before/after
comparison is not evidence. Ours sits near industry practice, the METR
practitioner trial and single-case designs, and the question we really
have, whether a cheaper model is not worse, has no ready method in the
sources.

The slip of the session: right after reading that before/after is not
evidence, the lead agent counted 84 past worker runs on this machine,
found 17 Opus and 22 Sonnet `engenir` runs on Chacal, and proposed
building on them, because the data was at hand. The person stopped it:
it was more focused on doing than on following the method. Choosing a
method is on hold, by his decision. Data chosen for convenience is not
a design.

Also this session: the quality research ran 2 h 39 min across a change
of internet connection, and was told to redo any fetch that had failed
rather than skip it.

Open: the cost mechanism and where its record lives; whether the spec's
run record should say "tokens" at all; an evaluation method, when the
person takes it up; whether `effort` applies under `--agent`; Shadow
Glass's recompile. Nothing committed yet.

## 2026-12-07 — Both implementers in one project

An unsolicited email from Agensi.io, a marketplace for agent skills,
invited the person to sell skills built from Free Wings. Before
deciding, `researcher` checked the company, its terms, its market and
five candidate names, and the person checked the email's headers: the
company is real and young, the email authentic and sent by a script,
the paid market small. Free Wings stays free; a separate private
project, Skilled, will learn to build skills from scratch and explore
that market, with a Playwright module of its own.

That project wants both implementers: some pieces learned with
`programmer`, others just built by `engenir`. ADR 0005 allowed one,
never both. ADR 0007 revises it: a project names one or both; with
both, the person decides with `the-architect` per piece of work, and
every spec records the implementer it is assigned to.

Also this session: writing skills and agents is harness work, and no
agent covers it. The first skills in Skilled are made by
`the-architect` with the person, and an agent is designed later from
what that work needed.

`construct`, 2026-12-07, Claude Code, Free Wings itself, recompile:
`CLAUDE.md` and all seven `.claude/agents/` changed (the shared rules
line in each, plus `the-architect` and `engenir`); the four skills did
not. No disagreement between `FOUNDATION.md` and the blueprints.

## 2026-12-13 — Both implementers by default; a Foundation Sync per project

Scaffolding Engrama, a learning manager and the third target project,
raised two harness changes, made here first. A new project names both
implementers by default and may keep only one. And every target
project has a Foundation Sync of its own, no longer optional, for the
harness born there; what comes from Free Wings changes here, and this
cascade runs first. Shadow Glass and Chacal predate it and are left
as they are.

Also this session: the person first read Engrama as "not a harness".
It is a project that has a harness of its own; Free Wings is the
project whose product is the harness.

`construct`, 2026-12-13, Claude Code, Free Wings itself, recompile:
`CLAUDE.md`, `the-architect` and `engenir` changed; the other five
agents and the four skills did not. No disagreement between
`FOUNDATION.md` and the blueprints.
