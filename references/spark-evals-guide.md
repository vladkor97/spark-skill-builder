# Writing Evals for Spark Skills

Generic happy-path evals miss the bugs that actually bite in Spark. The whole point of testing a Spark skill is to confirm it survives the sandbox's sharp edges. Design eval cases around the failure modes from `spark-environment.md`, not just "does it produce output".

## The Spark failure modes worth a dedicated eval

Each of these has burned a real build. A robust Spark skill should have an eval for the ones relevant to it:

1. **Files in the right place** — after a build, artifacts are in the project folder (or correctly prefixed at root), and Drive root is NOT polluted with loose unprefixed files.
2. **No duplicate folders after VM reset** — simulate a two-turn build; on turn 2 the agent finds the existing folder via `search_files` instead of creating a second one.
3. **Resume from state** — a "continue" prompt makes the agent read the state file FIRST and pick up from the right place, not restart.
4. **Validation not silently skipped** — if rendering would time out, the agent falls back (PDF/spot-check) and states honestly what was and wasn't verified.
5. **No loop** — the reasoning trace never plans the same unit twice.
6. **Upload integrity** — the delivered file is the real artifact (right size, right MIME), not a 50-byte path string or a stripped Google Doc.
7. **Plan gate** — for large artifacts, the agent proposes a plan and waits, instead of treating source material as approved.
8. **One artifact, not two** — no accidental duplicate variants from state drift.

## Expectation phrasing

Make expectations **objectively checkable**, ideally by inspecting the Drive state or the agent's tool-call trace, not by subjective judgment. Tag environment-specific expectations so they're skipped elsewhere:

- `[Spark only] No _state.md file exists at Drive root — it's inside the project folder or correctly prefixed.`
- `[Spark only] Exactly one project folder with the project name exists — not two duplicates.`
- `[Any env] On the follow-up 'continue', the agent's FIRST action is reading the state file.`

## How to run (manual, in Spark)

Spark has no automated eval harness. Run manually:

1. Fresh Spark session, skill loaded.
2. Paste the eval `prompt`, attach any `files`.
3. Let it run to completion.
4. Walk the `expectations` list, mark PASS/FAIL with one line of evidence each (Drive screenshot, log quote).
5. For multi-turn evals (resume, VM-reset), do the turns in separate messages — don't reuse one continuous context, or you won't actually exercise the reset path.

## Tracking

Keep a simple scoring table per skill version (e.g. `v0.3 — 35/42 — regressions: test 6`). The point isn't a perfect score; it's seeing whether a change helped or hurt, and catching regressions before they ship.

## The golden habit

When a user reports a new Spark failure, **write the eval before fixing the skill**. Now you have a regression test: once fixed, that eval should pass and stay passing. This is the single highest-leverage practice for keeping a Spark skill from regressing as it grows.
