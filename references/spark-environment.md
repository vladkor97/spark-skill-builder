# The Gemini Spark Environment

Everything known about the Spark sandbox as of testing in May–June 2026. Spark is Google's 24/7 cloud agent, launched at I/O 2026, running on the Antigravity harness with native Gemini multimodal vision. It connects to Google Workspace (Gmail, Drive, Docs, Slides, Sheets) and to third-party apps via MCP.

This file is the reference every Spark skill is designed against. Read it fully before authoring.

## Contents

- [Identifying Spark](#identifying-spark)
- [The ephemeral VM — the single biggest gotcha](#the-ephemeral-vm--the-single-biggest-gotcha)
- [task.md vs the Drive state file](#taskmd-vs-the-drive-state-file)
- [The Drive tools](#the-drive-tools)
- [Creating folders](#creating-folders)
- [Placing files into folders](#placing-files-into-folders)
- [Uploading files without corruption](#uploading-files-without-corruption)
- [Sharing results — never expose VM paths](#sharing-results--never-expose-vm-paths)
- [Shell, rendering, and the RPC timeout](#shell-rendering-and-the-rpc-timeout)
- [Workspace isolation](#workspace-isolation)
- [Semantic search before strict filters](#semantic-search-before-strict-filters)
- [Scheduled (background) runs and interactivity](#scheduled-background-runs-and-interactivity)
- [Sensitive content policy](#sensitive-content-policy)
- [Other tool limits](#other-tool-limits)
- [Known failure modes — symptom → cause → fix](#known-failure-modes)

---

## Identifying Spark

Identify Spark by **tool signature**, never by model name. The unmistakable combination:

- The Drive tool family (`drive:create_file`, `drive:update_file`, `drive:copy_file`, `drive:search_files`, `drive:read_file_content`, and more — see The Drive tools below)
- `vm_shell:execute_bash` (the shell)
- a writable `/working_dir/` that resets between turns

If you see those, you're in Spark, regardless of which model is driving. Identifying by "I am Gemini, so I'm in Spark" is wrong reasoning — the harness is the environment, not the model.

---

## The ephemeral VM — the single biggest gotcha

**`/working_dir/` is NOT persistent across conversational turns.** A directory or file created on turn 1 may be gone on turn 2. The agent gets no error — it just finds an empty filesystem and, lacking any other anchor, tends to start the whole task over.

This is the root cause of the majority of Spark skill failures: build-from-scratch loops, duplicate Drive folders, lost progress.

Two consequences every Spark skill must design around:

1. **Treat the VM filesystem as scratch only.** Anything that must survive across turns belongs on Google Drive. After each meaningful unit of work, upload the current artifact AND the state file to Drive.
2. **Keep related file operations in a single `vm_shell:execute_bash` call.** Don't create a directory in one shell call expecting to write into it in a later call. Combine: `mkdir -p X && cat << 'EOF' > X/file ... EOF`.

The general cure: **externalize state to Drive, make the skill resumable, detect-before-create.**

---

## task.md vs the Drive state file

Spark's platform maintains its own system checklist — `task.md` in a hidden planner directory — and expects the agent to keep it updated as it works. A custom skill that also keeps a `_state.md` on Drive creates **two trackers**, which can cause confusion, duplicated steps in the thinking trace, or update errors if the skill treats them as independent.

They are not independent — and the relationship is dictated by one hard fact: **`task.md` lives in the VM and dies on reset, exactly like everything else in `/working_dir/`.** The Drive state file is the only thing that survives.

So the correct model is a hierarchy, not two parallel trackers:

- **`task.md` (VM)** — the live, in-session scratch tracker. Use it for the current turn's step-by-step. It's ephemeral; don't rely on it across turns.
- **Drive state file** — the durable source of truth. Mirror `task.md`'s progress into it after each meaningful step, and treat it as authoritative whenever the two disagree.

**Recovery algorithm after any turn boundary (and especially after a VM reset):**

1. **First action of the turn: check for the local `task.md`.** If it exists and looks complete, the VM survived — continue from it.
2. **If `task.md` is missing** (VM was reset), search Drive for the state file (`drive:search_files`), read it with `drive:read_file_content`, and learn: which step failed, which files already exist and their Drive IDs (so you don't recreate them), which subtasks are done.
3. **Regenerate `task.md`** in the fresh VM from the Drive state (marking completed steps as done) and continue seamlessly from the interruption point.

This is the precise mechanism that breaks the reset-induced loop: the agent wakes in a clean system, finds no `task.md`, and instead of assuming "nothing started" it reconstructs from Drive. **A skill that doesn't encode "check local task.md → fall back to Drive state" will loop on every reset.**

---

## The Drive tools

Spark exposes a Drive tool family. The **write/organize** tools (the ones with quirks):

| Tool | Required | Optional |
|---|---|---|
| `drive:create_file` | `mime_type`, `title` | `text_content`, `base64_content` |
| `drive:update_file` | `fileId` | `title`, `parentId` |
| `drive:copy_file` | `fileId` | `parentId`, `title` |
| `drive:search_files` | `query` | `page_size`, `page_token` |

And the **read/inspect** tools:

| Tool | Purpose |
|---|---|
| `drive:read_file_content` | Read a file's text content directly. **This is the supported way to read Drive files** — use it to pull source material into the VM (the shell has no OAuth, so it can't fetch Drive files itself). |
| `drive:get_file_metadata` | Get a file's metadata (name, MIME, size, timestamps). |
| `drive:get_file_permissions` | Check who has access. |
| `drive:list_recent_files` | List recently touched files. |

Note what's NOT in `create_file`: **no `parentId`**. New files always land at Drive root; to nest them you create first, then move with `drive:update_file`.

**Reading non-text artifacts (e.g. an uploaded `.html` to edit):** `drive:read_file_content` works for text. If it ever returns an "unsupported mime type" error that suggests a tool not in your list, that suggested tool is a red herring — instead, the file was likely uploaded with a binary MIME. Re-read it, or ask the user to paste the content inline, or read a copy you re-create as text. Don't chase a tool name from an error message — use the read tools you actually have.

---

## Creating folders

`drive:create_file` with a folder MIME and no body fails with a misleading validator error claiming folders aren't supported. The fix is a one-character workaround:

```
drive:create_file(
  mime_type="application/vnd.google-apps.folder",
  title="My Project Folder",
  text_content=" "          # <-- single space; without this it fails
)
```

The returned `fileId` is the folder ID. Save it to the state file immediately — you need it for every nested operation, and the VM may reset before you use it.

---

## Placing files into folders

The Drive v3 API treats parent management differently for create vs update. Observed behaviour in Spark:

- **`drive:create_file` cannot set a parent** (no param). Files are born at root.
- **`drive:update_file(fileId, parentId)` moves a file**, but is sometimes flaky — may return `invalid argument` intermittently. Retry once before giving up. (Drive API needs `addParents`/`removeParents` query params for moves; the tool's reliability depends on how it forms them.)
- **`drive:copy_file(fileId, parentId)` is the most reliable** way to land a copy in a specific folder — useful for promoting a deliverable from a working folder to a final folder.

**Recommended clean-build order:**

```
1. search_files(query="name contains '<project-name>'")  → resume if found
2. create_file(folder, title="<project>", text_content=" ")  → PROJECT_ID
3. create_file(folder, title="working", text_content=" ")    → WORKING_ID
   update_file(fileId=WORKING_ID, parentId=PROJECT_ID)        → move into project
4. create_file(folder, title="final", text_content=" ")       → FINAL_ID, move likewise
5. record all IDs in the state file
6. during work: create_file at root, then update_file(parentId=WORKING_ID) to move; retry once on failure
7. on completion: copy_file(fileId=workingFileId, parentId=FINAL_ID) for the deliverable
```

**If moves fail repeatedly (2+ retries):** fall back to flat root storage with a structured prefix instead of half-broken folders:

```
PREFIX__<project>__<date>__state.md
PREFIX__<project>__<date>__output.html
```

A constant prefix lets the user filter/sort; `__` double underscores keep names scannable; the user can drag files into a folder manually later. **State which layout you used in the delivery message, and record it in the state file** so a resume continues with the same convention instead of mixing.

---

## Uploading files without corruption

Two independent gotchas, both have bitten real builds:

**1. MIME type.** Upload HTML/CSV/code with `mime_type="application/octet-stream"`, NOT `text/html`. With `text/html`, Drive auto-imports the file as a Google Doc and strips all styling — the artifact is destroyed on upload.

**2. The `base64_content` parameter is misnamed.** When you pass a `file://` URI, the system reads the file from disk and encodes it for you. **Do not Base64-encode the string yourself first** — that uploads the literal path string as text, producing a corrupt ~50-byte file whose content is the path.

```
drive:create_file(
  mime_type="application/octet-stream",
  title="output.html",
  base64_content="file:///working_dir/output.html"   # raw path, system handles encoding
)
```

---

## Sharing results — never expose VM paths

The user has **no access** to `/working_dir/` — it's inside the VM, and Spark's system rules explicitly forbid showing internal VM paths (like `/working_dir/c_9401.../output.html`) to the user.

Two consequences for every skill:

1. **The deliverable must end up on Drive**, not just in `/working_dir/`. A file in the VM is invisible and impermanent.
2. **Final messages must never quote a VM path.** Don't say "I saved it to `/working_dir/report.html`." Either give the **Drive share link**, or, if you must refer to location at all, say "in your working folder" abstractly. The preferred form is always: upload to Drive → share the link.

A skill template that instructs "save to `/working_dir/X` and tell the user" is wrong on both counts — fix it to "upload to Drive and share the link."

---

## Shell, rendering, and the RPC timeout

- **Shell:** `vm_shell:execute_bash`. Full bash. But there is a hard **~5-minute RPC timeout per shell call** — chunk long-running work across calls and persist progress to the state file (and Drive) between chunks, so a timeout doesn't cost the whole task.

- **No outbound network** from inside the shell. No `pip install`, `curl`, `wget`, or external API calls. Rely only on what's pre-installed. (`chromium`, `pdftoppm`, python3 with stdlib are present.)

- **Headless chromium hangs without network blocking.** If the artifact references external CDNs (fonts, icon libraries, JS), headless Chromium waits indefinitely on DNS for those hosts and hits the 5-min timeout. Required flags for any render:

  ```bash
  chromium --headless --no-sandbox --disable-dev-shm-usage \
           --hide-scrollbars --window-size=<W>,<H> \
           --virtual-time-budget=2000 \
           --host-resolver-rules="MAP * 0.0.0.0" \
           --screenshot=/working_dir/out.png \
           file:///working_dir/input.html
  ```

  `--host-resolver-rules="MAP * 0.0.0.0"` makes external DNS fail instantly instead of hanging. The render uses fallback fonts and shows broken external icons — **fine for layout/structure verification**; the user's real browser loads everything when they open the file.

- **CDN deps in screenshots are expected — don't "fix" them.** Self-verify screenshots show system fonts and broken icon glyphs. That's correct in the sandbox. Grade structure, alignment, overflow — not typography or icons. The delivered file is unchanged.

- **No parallel browser automation.** Spawning multiple Chromium instances crashes the container. Render sequentially, or prefer a single `--print-to-pdf` for the whole document then split pages with `pdftoppm` (one invocation, much faster than one-per-page).

- **Native vision** is available — the agent can `view` PNG/PDF pages it generated in `/working_dir/` and actually inspect them.

---

## Workspace isolation

The shell inside `vm_shell:execute_bash` has **no Google OAuth tokens**. You cannot run a Python script in the VM that calls the Drive/Gmail/Docs API directly. Only the top-level agent tools (`drive:read_file_content`, `drive:create_file`, etc.) are authenticated.

Practical consequence: to get a Drive file's content into the VM, use `drive:read_file_content` and pipe the text in; you can't `gdown` it. To get a VM file onto Drive, use `drive:create_file` with a `file://` path.

---

## Semantic search before strict filters

Spark has `context_service_agent:get_context` — a semantic search across Gmail, Drive, Calendar, and Chat. For "find the thing about X" tasks, this is usually better than guessing exact filenames.

Order of preference for retrieval:
1. **`context_service_agent:get_context`** — semantic, cross-surface. Start here when you need to *find* relevant context.
2. **`drive:search_files` / `gmail:search_threads`** — strict filters. Use once you know the specific file/thread and need exact metadata or IDs.

A skill that always reaches for `drive:search_files` with a guessed filename will miss things a semantic query would catch.

---

## Scheduled (background) runs and interactivity

Spark can run tasks in the background on a schedule: `schedules:create_time_based`, `schedules:create_email_based`, `schedules:create_conditional`. During a scheduled run, **the user is not in the chat** — there's no one to answer a question or approve a plan.

This creates a design fork that every skill author must resolve deliberately. **Interactivity is a property of the skill's nature, not a runtime mode to toggle off.** Two cases:

- **Skills that are interactive by nature** (building a presentation, drafting a document the user will review, anything with a plan-confirmation gate or human judgment in the loop) stay interactive **always**. If such a skill is somehow triggered in a background context with no user present, it must **not** auto-approve its own plan to push through — that defeats the human-in-the-loop safeguard. It should instead do the safe non-destructive prep it can (gather inputs, draft a plan, stage a proposal) and **stop, leaving the decision for when the user returns** — e.g. save a draft + a "needs your review" note, or surface the pending decision in the run's output. Never fabricate the user's approval.
- **Skills that are non-interactive by nature** (checking email, collecting news, summarizing a feed, monitoring a metric on a schedule) have **no approval gate to begin with**. Design these to run start-to-finish without any human input, because that's their whole point. They should still write results to Drive and report via the run's output channel.

The rule of thumb: **don't convert an interactive skill into a silent auto-approver just because it's running in the background.** Either the skill is genuinely safe to run unattended (then it has no gate), or it isn't (then a background trigger pauses for the human, it doesn't bulldoze through).

---

## Sensitive content policy

Spark enforces strict limits on processing, outputting, or *inferring* sensitive personal information — medical data, financial records, government IDs, political views, and similar. A custom skill that asks the agent to draw conclusions about someone's health, or to collect private data without explicit step-by-step user consent, can trip the safety system and cause a refusal mid-run.

For skills that touch these categories (medical, legal, financial assistants), bake in:
- Work only from **explicit, user-confirmed facts** — never hypothesize or infer sensitive attributes.
- Cite sources for any sensitive claim rather than asserting it.
- Get explicit consent before collecting or storing private data.

This keeps the skill on the right side of the policy and avoids surprise refusals partway through a task.

---

## Other tool limits

- **Gmail attachments unsupported.** `gmail:send_message` and `gmail:create_draft` cannot attach files. To "email a file", upload to Drive, make it shareable, paste the link into the body. **Body field rules are strict:** the plain `body` field renders Markdown as literal characters (`*`, `#`, `-` come through as text and break the layout). For any formatting, put **real HTML tags in the `html_body` field** — never Markdown anywhere. A skill that emails formatted content must generate HTML, not Markdown.

- **Google Slides generator can't edit existing decks.** `slides_planner_agent_wrapper:call_deckgen` (if present) only populates newly created files; it can't open and append to an existing presentation. To "update" a Slides deck, generate a fresh copy.

- **Sheets agent is network-isolated.** `sheets_agent:call` (if present) can't fetch external CSV/JSON by URL. The main agent must gather all data first (via search or Drive reads) and pass it in explicitly.

---

## Known failure modes

The table maps real symptoms (seen in Spark logs) to root cause and the skill fix. When debugging a failing Spark skill, match the symptom here first.

| Symptom in logs | Root cause | Fix in the skill |
|---|---|---|
| Agent re-plans the same work twice ("designed slides 6-10" appears twice); runs 10+ minutes | VM reset wiped state; agent had no anchor and restarted | State file on Drive + "read state FIRST" + anti-loop rule |
| Two empty folders with identical names, minutes apart | VM reset; agent forgot it already created the folder | `search_files` discover-before-create at the start of every run |
| State file / artifacts land at Drive root, not in the project folder | `create_file` has no `parentId`; the move step was skipped or failed silently | Documented create-then-`update_file(parentId)` move, with retry; never skip the move |
| Empty 50-byte file on Drive whose content is a `file://` path | The path was manually Base64-encoded before passing to `base64_content` | Pass the raw `file://` path; the system encodes it |
| Uploaded HTML opens as a stripped Google Doc | Uploaded with `text/html` MIME → auto-conversion | Upload with `application/octet-stream` |
| `chromium` call times out, validation silently skipped, broken artifact delivered | External CDN DNS hang + no fallback | `--host-resolver-rules` flag; single-shot PDF fallback; never claim "validated" if it wasn't |
| Agent says "drive tools lack folder creation, creating at root against guidance" | Folder creation failed without the `text_content=" "` workaround | Document the space workaround; flat-prefix as explicit last resort |
| Edit task fails: "unsupported mime type" error mentioning a read tool you don't have | The file was uploaded with a binary MIME; the suggested tool name is a red herring | Use `drive:read_file_content` on a text copy, or ask the user to paste content inline — don't chase a tool name from an error |
| Agent tells the user "saved to /working_dir/output.html" | VM paths exposed; user can't access them and it violates Spark's path-masking rule | Upload to Drive, share the link; never quote a VM path in user-facing text |
| Background/scheduled run hangs on a plan-confirmation prompt | An interactive skill ran with no user present | Interactive skills pause and stage a proposal for later; only nature-non-interactive skills run unattended (see Scheduled runs) |
| Email arrives with literal `*` and `#` characters | Markdown put in the plain `body` field | Generate HTML in `html_body`; never Markdown |
| Skill keeps two trackers and duplicates steps | Custom `_state.md` treated as independent of platform `task.md` | Hierarchy: `task.md` = in-session scratch, Drive state = durable truth; mirror one into the other |
| Mid-run refusal on a medical/financial/legal task | Skill asked the agent to infer sensitive data | Work only from explicit user-confirmed facts, cite sources, get consent (see Sensitive content policy) |
| Two variants of an artifact delivered when one was asked for | State drift between turns; mode/plan re-derived and diverged | Commit the plan/mode to the state file once; treat it as source of truth, never re-derive |
| Agent never confirmed the plan, built the wrong structure for 10 min | No plan-confirmation gate; agent treated source material as approved plan | Require an explicit "propose plan → wait for OK" gate before generating |

When you add a new failure mode from a fresh log, append a row here so the next skill benefits.
