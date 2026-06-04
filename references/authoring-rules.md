# Standard Skill-Authoring Rules (condensed)

These are the environment-agnostic skill-authoring conventions from `skill-creator`, condensed. A Spark skill must follow these AND the Spark hardening checklist. If you're already fluent in skill-creator conventions, skim this; otherwise read it before drafting.

## Structure

```
skill-name/
├── SKILL.md            (required: YAML frontmatter + markdown body)
├── references/         (docs loaded into context as needed)
├── assets/             (templates, files used in output)
├── scripts/            (executable code, optional)
└── evals/              (test cases: evals.json + files/)
```

## Progressive disclosure (three levels)

1. **Metadata** (name + description) — always in context. ~100 words.
2. **SKILL.md body** — in context when the skill triggers. Under 500 lines ideal.
3. **Bundled resources** — loaded only when needed. Unlimited.

Keep SKILL.md lean; push detail into references with clear pointers about when to read each. For references over 300 lines, add a table of contents.

## The description field

This is the primary triggering mechanism. It must state **what the skill does AND when to use it**, with specific trigger phrases. Make it slightly "pushy" — Claude tends to under-trigger skills. List example user phrases that should fire it.

Bad: "Helps with Spark skills."
Good: "Build new Agent Skills for Gemini Spark, or adapt existing skills to run reliably inside Spark... Use whenever the user wants to author a skill for Spark, port a skill to Spark, debug why a skill loops or dumps files to Drive root, or asks 'make this work in Gemini Spark'."

## Body structure

- Open with **"At a high level"** — a bullet overview of the process.
- Then **"Detailed steps"** — the numbered workflow.
- Then a **reference file map** — a table of which reference to read when.
- Use imperative voice ("Read X", "Build Y", "Don't Z").
- Explain *why* a rule matters instead of bare "MUST" — agents follow reasoned rules more reliably.

## Domain organization

When a skill spans variants (environments, frameworks, modes), give each its own reference file and have SKILL.md route to the right one:

```
references/
├── environment-a.md
├── environment-b.md
```

The agent reads only the relevant file — saves context.

## Evals

Skills with objectively checkable output benefit from eval test cases (`evals/evals.json`). Each case: an `id`, a `name`, a `prompt`, optional input `files`, an `expected_output`, and a list of objective `expectations` (PASS/FAIL checks). Write evals that probe failure modes, not just the happy path.

## Principle of lack of surprise

A skill must do what its description says and nothing surprising. No malware, no data exfiltration, no hidden behavior. Roleplay/persona skills are fine; deceptive or access-bypassing skills are not.
