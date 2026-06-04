# The State-File Pattern for Spark

The state file is the single most important Spark adaptation. Because the VM resets between turns, the agent's only durable memory is what it has written to Drive. A state file turns an amnesiac agent into a resumable one.

## When a skill needs a state file

- The task spans more than one turn, OR
- The task produces a persistent artifact (file on Drive), OR
- The task is long enough that a 5-minute RPC timeout could interrupt it.

Almost every non-trivial Spark skill meets at least one of these. Skip the state file only for genuinely single-shot skills (one turn, no persistent artifact, finishes well under 5 minutes).

## Format

A simple Markdown file, editable with surgical string replacements. Name it descriptively (e.g. `_<task>-state.md`). Suggested structure — adapt fields to the skill's domain:

```markdown
# <Task> Build State

**Artifact:** output.html
**Status:** in-progress | complete
**Updated:** 2026-06-01 14:23

## Parameters
- (whatever the skill needs to remember: topic, mode, target size, user preferences)

## Source digest
A short compressed version of any long source material. Written once after the
first read. The agent reads THIS on later turns, not the full source — saves
context and avoids re-reading large inputs every turn.

## Progress
- [x] 01 — done
- [x] 02 — done
- [ ] 03 — IN PROGRESS — uses source §2
- [ ] 04 — pending
...

## Current step
Building unit 03. Next: 04, 05, then validate.

## Drive layout
- Layout: folders | flat-prefix
- Project folder ID: 1abc...
- working/ folder ID: 1def...
- final/ folder ID: 1ghi...
- Filename prefix: PREFIX__<task>__<date>__   (if flat-prefix)

## Decisions & notes
- Committed choices that must not drift between turns (mode, plan, layout).
```

## Lifecycle

| When | Action |
|---|---|
| Start of every turn | **Read the state file FIRST.** Before planning, before tool calls. It is the source of truth, not your memory. |
| After plan confirmed | Create the state file with the full plan, all progress boxes unchecked, layout recorded. |
| After each chunk of work | Mark boxes `[x]`, update Current step + Updated timestamp, **upload the state file to Drive**. |
| After validation of a unit | Note it in Progress. |
| On completion | Set Status: complete. |
| On a later "continue" request | Read state, resume from the first unchecked box. Never re-plan from scratch. |

The critical discipline: **the state file lives on Drive, and you re-upload it after every meaningful update.** A copy only in `/working_dir/` is worthless after a VM reset.

## Relationship to the platform's `task.md`

Spark maintains its own `task.md` checklist in the VM. Don't run it as a second independent tracker — that causes confusion and duplicated steps. The hierarchy:

- **`task.md` (VM, ephemeral):** in-session scratch for the current turn's steps.
- **Drive state file (durable):** the source of truth that outlives resets.

After each step, mirror progress from `task.md` into the Drive state file. On each new turn, **check `task.md` first; if it's gone (VM reset), rebuild it from the Drive state file** before continuing. See `spark-environment.md` → "task.md vs the Drive state file" for the full recovery algorithm.

## Anti-loop protocol

Bake this rule into the skill verbatim:

> If you notice yourself planning the same units a second time, or claiming completion of work you're still doing, STOP. Re-read the state file from Drive and `view` the actual artifact to see what really exists. Resume from the first unchecked item — not from memory.

The loop happens because a VM reset leaves the agent with no anchor; the state file IS the anchor. Reading it is the exit from the loop.

## Source digest — why it matters

Long inputs (multi-page documents, transcripts) are a second context-exhaustion risk independent of the VM reset. The pattern: read the full source ONCE, write a compressed digest into the state file, then for each work unit read the digest (or a specific source section noted in the plan) rather than reloading the whole source. This keeps per-turn context roughly constant regardless of input size.
