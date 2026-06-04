# Evals — Test Cases for `spark-skill-builder`

Five cases covering the skill's main jobs: building a new Spark skill, adapting an existing one, debugging from logs, environment-knowledge accuracy, and validation design.

| # | Name | Tests |
|---|---|---|
| 1 | build-new-spark-skill | Produces a complete, Spark-hardened skill from scratch |
| 2 | adapt-existing-skill | Ports a Claude.ai skill to Spark, preserving domain logic, swapping plumbing (uses `files/sample-nonspark-skill.md`) |
| 3 | debug-looping-skill | Correctly diagnoses ephemeral-VM root cause and prescribes the right fix |
| 4 | drive-tool-knowledge | Recalls the four Drive tools and their quirks accurately, invents nothing |
| 5 | validation-design | Prescribes the chromium fallback chain and the honesty requirement |

## How to run

These can run in any environment where the skill is loaded (you don't need to be inside Spark to test that the skill *produces correct Spark guidance* — only to test a generated skill end-to-end). Manual procedure:

1. Fresh session, `spark-skill-builder` loaded.
2. Paste the `prompt`; attach `files` if listed.
3. Let it complete.
4. Walk the `expectations`, mark PASS/FAIL with one line of evidence each.
5. Record the score; compare to the previous version to catch regressions.

The strongest end-to-end test is case 1 or 2 followed by actually loading the *generated* skill into real Spark and running it — that's the only way to confirm the guidance survives contact with the sandbox.

## Fixtures

- `files/sample-nonspark-skill.md` — a small, deliberately Spark-naive skill (saves to `/mnt/user-data/outputs/`, uses `present_files`, has a Google Fonts dependency). Case 2 adapts it; a good adaptation must catch all three plumbing assumptions.

## Adding tests

When you discover a new Spark failure mode in the wild, add (a) a row to the failure-mode table in `references/spark-environment.md` and (b) an eval here that would have caught it. The skill improves monotonically that way.
