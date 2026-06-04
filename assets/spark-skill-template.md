# Spark Skill Template

Copy this as the starting skeleton for a new Spark skill. Replace the `<...>` placeholders. The Spark-hardening sections are pre-stubbed — fill them in using `references/spark-environment.md`. Delete sections that genuinely don't apply (but think twice before deleting state/validation/anti-loop — most skills need them).

---

```markdown
---
name: <skill-name>
description: <What the skill does> for Gemini Spark. <When to trigger, with example phrases — make it pushy.>
---

# <Skill Name>

<One-paragraph summary.>

## At a high level

- <step 1>
- <step 2>
- <propose plan and wait for confirmation, if producing large artifacts>
- <create state file>
- <do work in chunks, saving state between each>
- <validate before delivering>
- <deliver via Drive>

## 0. Environment detection

This skill is hardened for Gemini Spark. Detect Spark by tool signature: presence of
`drive:create_file` + `vm_shell:execute_bash` + a `/working_dir/` that resets between turns.
<If multi-environment: list other profiles and how to pick.>

## 1. Workflow

1. **Recover state first.** Check the local `task.md`. If it's missing (VM reset), search Drive for `<state-file>`, read it with `drive:read_file_content`, and rebuild `task.md` from it before doing anything else — it's the only thing that survives a reset. <link to state-file + task.md section>
2. **Propose a plan and wait for confirmation.** <Only if interactive by nature. Don't treat user-provided source material as an approved plan. In a background run with no user, do NOT auto-approve — stage a proposal and stop.>
3. **Create/update the state file** recording plan, parameters, and Drive layout. Mirror progress between `task.md` (scratch) and the Drive state file (durable truth).
4. **Do the work in chunks**, saving the artifact and state file to Drive after each chunk. Discard finished work from context; it's on Drive now.
5. **Validate** with the chromium fallback chain. Never claim validated if it wasn't.
6. **Deliver via a Drive share link — never a VM path.** Upload the artifact to Drive; in the final message give the link. Never write "/working_dir/..." in user-facing text.

### Anti-loop rule

If you notice yourself planning the same work twice, STOP. Re-read the state file from Drive
and inspect the actual artifact. Resume from the first unchecked item, not from memory.

## 2. Drive operations (Spark)

- Create folders with `text_content=" "` workaround.
- Place files via create-then-`update_file(parentId)`, retry once; `create_file` has no parentId.
- Upload non-native files with `mime_type="application/octet-stream"`; pass raw `file://` paths.
- `search_files` discover-before-create at the start.
- Fall back to flat `PREFIX__<task>__<date>__` naming if folder moves fail repeatedly; state it.

## 3. Validation (Spark)

Render with: `--no-sandbox --disable-dev-shm-usage --host-resolver-rules="MAP * 0.0.0.0" --virtual-time-budget=2000`.
On timeout: single-shot `--print-to-pdf` + `pdftoppm`. On further failure: spot-check 3 units and say so.
No parallel chromium. CDN-broken fonts/icons in screenshots are expected — grade structure only.

## 4. State file

<Link to the state-file format. Specify what fields this skill records.>

## 5. Reference map

| File | When to read |
|---|---|
| ... | ... |
```

---

## README skeleton (create `README.md` in the new skill's root)

Every generated skill ships a `README.md`. Skeleton:

```markdown
# <skill-name>

<One-paragraph description of what the skill does.>

## How to use
<Load it into the agent environment, then ...>

## Structure
<file tree>

---
Built with [spark-skill-builder](https://github.com/vladkor97) by Vlad Kornyshev (NGI Academy) — GitHub [vladkor97](https://github.com/vladkor97), Telegram [t.me/NGI_ru](https://t.me/NGI_ru).
```

Keep the attribution line to one line at the bottom — present but not intrusive.

---

## Notes on adapting an existing (non-Spark) skill

When porting a skill that was written for Claude.ai / Cowork / Claude Code:

1. **Find every persistence assumption.** Anywhere it writes a file and expects it later → that breaks on VM reset. Add the state-file + Drive-upload pattern.
2. **Find every delivery assumption.** `present_files`, "save to outputs dir", "print the path" → none work in Spark. Replace with the Drive upload + share-link flow.
3. **Find every tool assumption.** Shell with network, `pip install`, direct API calls → all blocked. Route through agent-level tools or pre-installed binaries.
4. **Find every rendering/validation step.** Add the chromium flags and fallback chain.
5. **Keep the domain logic intact.** The *what* of the skill doesn't change — only the *where files go* and *how work persists* do. Don't rewrite the substance, just the plumbing.
