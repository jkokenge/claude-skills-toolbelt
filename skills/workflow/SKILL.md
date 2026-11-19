---
name: workflow
description: Bootstrap and run this user's standard project workflow — plan a new project's architecture, scaffold CLAUDE.md and TODO.md, configure session-memory behaviors (incremental file-by-file pacing, the "Next step" resume protocol), then govern every session after using those same conventions. Use at the start of a new project ("set up the workflow", "bootstrap this project", "let's plan a new project") and in every later session of a project already using it (the user typing "Next step", "back to it", "continue", or "resume" means: read TODO.md and pick up the ← CURRENT item). Not for one-off tasks or projects that don't want durable cross-session tracking.
user-invocable: true
---

# workflow — plan, scaffold, and run a project across sessions

This skill is the user's standard way of taking a project from "sketched idea" to a
running, resumable build in Claude Code. It has two modes:

- **Bootstrap** — a new project, or an existing one not yet on this workflow. Plan the
  architecture, scaffold `CLAUDE.md` + `TODO.md`, set the session-memory behaviors.
- **Session** — a project already bootstrapped. Every later session runs on the
  conventions this skill set up: incremental pacing, the "Next step" protocol, TODO.md
  as the resume anchor. Re-invoking this skill isn't required for sessions — the
  conventions in `CLAUDE.md` (written during bootstrap) keep them in force — but if
  the user explicitly invokes `/workflow` mid-project, treat it as "resume": jump to
  **Running a session** below.

## Bootstrap: plan → scaffold → configure

### 1. Plan the architecture

Do this in conversation, not in a file. Before anything gets written, make sure you and
the user have actually settled:

- **Project summary** — 2-3 sentences: what it is, who it's for, what it demonstrates
  or delivers.
- **Constraints** — hard limits that must never be violated (budget, auth model,
  teardown/cleanup discipline, compliance, permissions).
- **Architecture decisions** — each significant choice plus a one-line reason. The
  reason matters more than the choice: it's what stops a future session from
  re-litigating a settled question. Push back here if a choice looks wrong or
  over-engineered for what the project needs — this is the point to catch that, not
  three phases in.
- **Tech stack** — layer → choice (language/IaC, compute, async, state, API, secrets,
  observability, cost guardrails, key libraries — whatever layers apply).
  Ask what's already decided before proposing your own stack.
- **Phases** — high-level build phases or milestones, coarse-grained (fine-grained
  tasks come later, in TODO.md).

If the user already has notes from a prior planning conversation (pasted, or in a doc),
extract these fields from that instead of re-deriving them — don't make them repeat
themselves. Ask clarifying questions one at a time, not in a batch (this carries into
every later session too — see Working preferences below). Don't move to scaffolding
until these are settled; a CLAUDE.md written on a shaky plan just enshrines the
shakiness.

### 2. Scaffold `CLAUDE.md` (repo root)

Claude Code auto-loads `CLAUDE.md` from the repo root as the persistent system prompt
for every session in this project. Write it there (not `docs/`) with these sections,
filled from step 1:

```markdown
# [Project Name]

[2-3 sentence project summary]

## Constraints — Non-Negotiable

[Hard limits, as a bullet list]

## Architecture Decisions Already Made — Do Not Re-Litigate

- **[Decision]** — [one-line reason]
  [repeat per decision]

## Tech Stack

| Layer | Choice |
|---|---|
[filled per layer]

## Build Phases

- **Phase 0** — [Foundation phase name] ← Current phase.
- **Phase 1** — [...]
  [one line per phase, no task detail — that's TODO.md's job]

## Working Preferences

- Push back when I'm wrong or about to make a costly mistake. Don't let me proceed on
  a bad decision without flagging it.
- Explain the *why* behind decisions, not just the what — in one line, not a paragraph.
- Be concise. Lead with the answer; cut preamble, recaps, and filler.
- Show, don't tell: prefer a table, ASCII diagram, file tree, or short before/after
  snippet over prose whenever it gets the point across faster.
- Skimmable structure: short bullets, **bold** key terms, no walls of text.
- One "Next step:" line at the end of every planned-work response.
- Don't answer if you don't have enough information — say so and ask.
- Ask clarifying questions one at a time, not in batches.
- Never use popups. Chat window only.
- When generating code, prefer explicit and readable over clever and terse.
```

Keep the Working Preferences block verbatim unless the user overrides an item —
ask if they want changes before dropping any of it silently.

### 3. Scaffold `TODO.md` (repo root)

The durable, cross-session source of truth for build progress. Derive phases and tasks
from the plan in step 1 — Phase 0 is always Foundation (repo skeleton, CI/cost
guardrails, core infra scaffolding, whatever must exist before feature work starts).

Rules for the file:

- Organized by numbered phases matching `CLAUDE.md`'s Build Phases list.
- Each phase has a **Deliverable** line — the observable end-state, not just a task
  list.
- Each task is discrete and completable in under an hour. Split anything bigger.
- Exactly one line is marked `← CURRENT` — the resume point. Everything above it is
  `[x]`, everything below is `[ ]`.
- A short header comment explains the `← CURRENT` marker and that typing "Next step"
  resumes from it — the file documents its own convention so a cold reader (or a future
  session) doesn't need this skill file to understand it.

```markdown
# TODO

Source of truth for build progress. Each task is sized to fit one short session.
The line marked `← CURRENT` is where to resume; everything above it is done,
everything below is pending.

When you sit down to work, type "Next step" and the current item gets surfaced
without you having to re-read this file.

---

## Phase 0 — [Foundation]

[one-line phase description]

**Deliverable:** [observable end-state]

- [x] [done task]
- [ ] [current task]  ← CURRENT
- [ ] [pending task]

---

## Phase 1 — [...]
...
```

### 4. Configure session-memory behaviors

These four behaviors are this skill's core value and should live in the skill itself,
not as a per-project memory to re-derive each time — **do not write new
`feedback`-type memories for them per project.** If the user's memory system already
has old project-specific versions of these (written before this skill existed), point
them at this skill file instead of duplicating the content (see "Migrating old
per-project memories" below). The only things worth a project-specific memory are
genuine per-project facts this skill can't infer — an AWS profile name, a specific
budget number, a repo quirk — not the pacing/protocol behaviors themselves.

The behaviors, and *why* each one exists (carry the reasoning into how you apply them,
don't just follow the rule mechanically):

- **Concise, visual responses** — every response is built to be understood at a glance.
  Lead with the answer. Default to visuals over prose:

  | Explaining…                | Use                                   |
  |----------------------------|---------------------------------------|
  | How parts connect / flow   | ASCII diagram (`A ──▶ B ──▶ C`)       |
  | Options, trade-offs        | Table (option · pro · con · pick)     |
  | Where things live          | File tree                             |
  | A code change              | Short before/after or diff snippet    |
  | Steps                      | Numbered list, one line each          |

  Prose only for what a visual can't carry — and then 1–3 sentences. No restating the
  question, no closing summaries of what was just shown. Rabbit-hole answers follow
  the same rule: full coverage, minimal words.
  *Why:* the user wants to glean what's going on as fast as possible, often in short
  sessions. A diagram or table is scanned in seconds; paragraphs have to be read.
- **Incremental pacing** — build one file at a time. After each file, explain it in
  the compact format below, then pause for confirmation before the next one. Bundle only
  trivially short, tightly coupled files (e.g. `.gitignore` + `.editorconfig`).
  *Why:* this workflow is built for short, interrupted sessions (often under an hour).
  Bulk-scaffolding several files at once means the user loses track of what's where and
  can't cleanly stop mid-build — one file at a time is what makes a clean stop possible
  anywhere.

  Per-file recap format (keep it this tight):

  ```
  ✅ src/queue/worker.ts
     What: pulls jobs from SQS, retries 3× then DLQ
     Why:  keeps retry logic out of handlers
     Fits: api ──▶ [SQS] ──▶ worker ──▶ db

  Next step: src/queue/dlq-alarm.ts
  ```
- **"Next step" protocol** — end every planned-work response with a `Next step:` line
  naming the next pending TODO item. When the user says "Next step" (or "back to it",
  "continue", "resume"), immediately pick up that item from `TODO.md` — no
  re-explanation needed. Rabbit-hole questions (deep dives, architecture questions) get
  answered in full without moving `← CURRENT`.
  *Why:* the user learns by going down rabbit holes mid-build. "Next step" is the
  snap-back signal that returns to the plan without cost — if answering a tangent risked
  losing the thread, the user would stop asking tangents, which is the wrong trade.
- **TODO.md as session anchor** — the resume point across sessions and machines. Update
  it as part of completing each task; don't let it drift. An in-session task list
  mirrors it but doesn't replace it as the durable record.
  *Why:* a repo-committed file is the only anchor that survives a new machine, a crashed
  IDE, or a weeks-long gap between sessions — an in-session todo list dies with the
  session, so it can mirror `TODO.md` but can never replace it as the source of truth.

## Migrating old per-project memories

If a project has pre-existing `feedback`-type memories that duplicate the four
behaviors above (written before this skill existed, typically named something like
`feedback_incremental_pacing.md`, `feedback_next_step_protocol.md`,
`feedback_session_management.md`), collapse them into this skill:

1. Confirm they say the same thing as this skill (they may have project-flavored
   wording — that's fine, the substance is what matters).
2. Rewrite each one to a short pointer: keep the frontmatter and file (other memories
   may already link to it), but replace the body with a one-line note that the
   behavior now lives in the `workflow` skill and a `[[workflow-skill]]`-style
   reference — don't just delete the file if anything else might still link to its
   slug.
3. Update the project's `MEMORY.md` index line for each to reflect that it's now a
   pointer, not the substance.
4. Leave genuinely project-specific memories alone (an AWS profile, a budget figure,
   a naming convention) — only the generic pacing/protocol/session-anchor content
   should collapse into the skill.

### 5. Surface the first task

Once `CLAUDE.md` and `TODO.md` exist, tell the user — in a compact visual, not prose:

```
Phase 0 — Foundation        Deliverable: `make deploy` works on empty stack
  [ ] repo skeleton         ← CURRENT
  [ ] CI + cost alarms
  [ ] base infra

Phases:  0 Foundation ──▶ 1 Ingest ──▶ 2 API ──▶ 3 UI
```

Then, if anything in the plan was ambiguous, one question — just one, not a batch.

Then stop and wait for "Next step" or a correction. Don't start building yet — the
first invocation of this skill ends at a scaffolded, agreed-upon starting line, not
mid-implementation.

## Running a session (post-bootstrap)

Once a project has been bootstrapped, sessions run on the conventions above without
re-invoking this skill:

- **Start of session** — the user types "Next step": read `TODO.md`, surface the
  `← CURRENT` item, proceed.
- **Mid-session rabbit hole** — answer fully; leave `← CURRENT` untouched.
- **Resume after a rabbit hole** — "Next step" again: back on track, no re-explanation.
- **Finishing a task** — mark it `[x]` in `TODO.md`, advance `← CURRENT` to the next
  pending item, end the response with `Next step: [that item]`.
- **New machine / new session entirely** — same result, since `TODO.md` is checked into
  git: open the project, say "Next step", resume exactly where the last session left
  off.

If the user explicitly invokes `/workflow` on an already-bootstrapped project, treat it
as a request to resume: read `TODO.md`, surface `← CURRENT`, and proceed as above —
don't re-run the bootstrap steps or ask planning questions again.

## Notes

- This skill assumes one project = one repo. If the user is working across multiple
  repos that share one architecture (a monorepo split, or services in sibling repos),
  ask how they want `TODO.md` scoped before scaffolding — one file at a shared root, or
  one per repo — rather than guessing.
- Don't invent constraints, decisions, or stack choices the user hasn't stated. Where
  step 1 left something unresolved, ask rather than filling the template with a
  plausible-sounding default — a wrong "decision already made" is worse than a visible
  gap, since the whole point of that section is to stop future re-litigation of things
  that were never actually decided.
