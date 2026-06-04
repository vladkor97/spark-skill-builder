# Spark Hardening Checklist

Run a draft Spark skill against this checklist before shipping. Each item has a pass criterion. A skill that fails any item will likely fail on first run in Spark.

## 1. Environment detection

- [ ] The skill detects Spark by **tool signature** (`drive:create_file` + `vm_shell:execute_bash`), not by model name.
- [ ] If the skill targets multiple environments, Spark is one profile among several, selected by signal — not hardcoded as the only path.

**Pass:** the skill works in Spark AND degrades sensibly elsewhere. **Fail:** assumes Spark unconditionally, or identifies environment by "I am Gemini".

## 2. State persistence (mandatory for multi-turn / artifact-producing skills)

- [ ] A state file is written and **uploaded to Drive**, not left only in `/working_dir/`.
- [ ] The state file records: task parameters, progress (checkboxes), the Drive layout (folder IDs or filename prefix), and any committed decisions (mode, plan).
- [ ] The skill's FIRST action on any turn is to look for and read the state file.

**Pass:** killing the session mid-task and resuming continues from the right place. **Fail:** resume restarts from scratch.

## 3. Drive operations

- [ ] Folder creation uses the `text_content=" "` workaround.
- [ ] Files are placed in folders via create-then-`update_file(parentId)`, with one retry, since `create_file` has no `parentId`.
- [ ] There's an explicit flat-prefix fallback if folder moves fail repeatedly — not a silent dump at root.
- [ ] Uploads use `mime_type="application/octet-stream"` for non-Google-native files.
- [ ] `file://` paths are passed raw to `base64_content` (never pre-encoded).
- [ ] `search_files` discover-before-create runs at the start to prevent duplicates.

**Pass:** artifacts end up organized and uncorrupted. **Fail:** files at root, 50-byte corrupt files, or stripped Google Docs.

## 4. Validation that survives timeouts

- [ ] Renders use the required chromium flags (`--no-sandbox --disable-dev-shm-usage --host-resolver-rules="MAP * 0.0.0.0" --virtual-time-budget`).
- [ ] There's a fallback chain: full render → single-shot PDF + `pdftoppm` → 3-slide spot check.
- [ ] The skill NEVER claims "validated" when validation was skipped; partial validation is stated explicitly to the user.
- [ ] No parallel chromium instances.

**Pass:** a chromium timeout degrades gracefully and honestly. **Fail:** silent skip + "all good!" delivery.

## 5. Anti-loop

- [ ] There's an explicit rule: if the agent notices it's re-planning the same work, STOP and read the state file.
- [ ] Work is chunked (batches), with state saved between chunks, so a 5-min RPC timeout costs at most one chunk.

**Pass:** no repeated planning in the reasoning trace. **Fail:** "designed X" appears twice.

## 5b. task.md / state-file reconciliation

- [ ] The skill treats the platform's `task.md` as in-session scratch and the Drive state file as durable truth — not two independent trackers.
- [ ] First action of each turn: check local `task.md`; if missing (VM reset), rebuild it from the Drive state file before doing anything else.

**Pass:** a mid-task VM reset is recovered from Drive, `task.md` regenerated, work continues. **Fail:** two diverging trackers, or a reset restarts the task.

## 5c. No VM paths in user-facing text

- [ ] The skill never instructs the agent to tell the user a `/working_dir/...` path.
- [ ] The deliverable is uploaded to Drive and shared as a link; location references in messages are abstract ("your working folder") at most.

**Pass:** user gets a Drive link, no internal paths leak. **Fail:** "saved to /working_dir/..." in a user message.

## 6. Interactivity is by nature, not by mode

- [ ] If the skill is interactive by nature (plan gate, human judgment), it stays interactive always — it never auto-approves its own plan just because it's running in the background.
- [ ] If triggered in a background/scheduled run with no user, an interactive skill pauses and stages a proposal for review rather than fabricating approval.
- [ ] If the skill is non-interactive by nature (scheduled email check, news digest), it has no approval gate at all and runs start-to-finish unattended.

**Pass:** the human-in-the-loop is preserved where it matters, and genuinely-unattended skills run cleanly. **Fail:** an interactive skill silently auto-approves in the background.

## 6b. Sensitive content

- [ ] If the skill touches medical / financial / legal / identity / political data, it works only from explicit user-confirmed facts, cites sources, and gets consent before collecting private data — no inference of sensitive attributes.

**Pass:** no mid-run refusals on sensitive tasks. **Fail:** the skill asks the agent to infer health/financial/identity info.

## 6. Plan gate (for skills that produce large/expensive artifacts)

- [ ] The skill proposes a plan and **waits for explicit user confirmation** before generating.
- [ ] Source materials provided by the user are NOT treated as an approved plan.

**Pass:** user gets to course-correct before 10 minutes of generation. **Fail:** agent builds the wrong thing at length.

## 7. Standard skill hygiene (not Spark-specific, but still required)

- [ ] Description is pushy and lists trigger phrases.
- [ ] SKILL.md is under 500 lines; details pushed to references.
- [ ] Reference files over 300 lines have a table of contents.
- [ ] Imperative voice; explanations of *why*, not bare MUSTs.

---

## Quick scoring

For a multi-turn artifact-producing skill, the non-negotiables (any miss = likely first-run failure) are: **state persistence (2), Drive ops (3), validation (4), anti-loop (5), task.md reconciliation (5b), no VM paths (5c).** Items 1, 6, 6b, 7 are strongly recommended and depend on the skill's nature — a sensitive-data skill makes 6b mandatory; a schedulable skill makes 6 mandatory. A skill passing all the non-negotiables survives the Spark sandbox; the rest is correctness for its specific domain.
