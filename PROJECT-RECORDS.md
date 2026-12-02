# Project records — what each file is for

Before you start work, read Helen's one thing: ONE-THING.md in her private command center. Change it only when Helen sets or confirms it. If you cannot open it, say so.

| Job | File | One-line rule |
|---|---|---|
| Front door | `00-CODE_Brief.md` | Opens with a **Resume block**: the one next action, kept current. |
| What to do | `CODE_Workplan.md` | **Only what is not done.** |
| Why it is this way | `CODE_Decisions.md` | **Dated, sourced, says what it replaces.** |
| What happened | `CODE_Logbook.md` | **Newest first, one entry per working session.** |

Older repos may use other names for the same jobs, such as `STATUS.md`, `TASKS.md`, `DECISIONS.md` and `LOGBOOK.md`. Leave them. Do not rename them or add a second set.

## Status is a snapshot, not a history

The Resume block, or a status file where one exists, says where things stand **now**: the phase, what is in progress, what is blocked, the one next action, and the few links needed to act on it.

- **Aim for under about 50 lines.** A guide, not a limit.
- **Replace, do not append.** If something superseded is worth keeping, move it to the logbook or decisions first.
- **Prune when the project is actually updated**, not on a calendar.

## The workplan is a to-do list that empties

It holds work not yet done, with the immediate next action first. No background, no observations.

When an item is finished, strike it through with the date. When a whole section closes, delete the struck lines and put one line in the logbook. Do not keep a growing list of finished things, and do not start a separate "completed" file.

Where a stray note belongs:

- A choice or a judgement → decisions
- Something that happened → logbook
- Background on the subject → the document about that subject
- None of those → it probably does not need keeping

## The logbook is the memory

One log per repo. One entry per working session, newest first: what was done, decisions made (linked, not restated), sources used, what is still open, which tool did the work, and the confirmed commit ID.

A routine task earns one sentence. A real experiment may earn several paragraphs. Ten to twenty lines is a ceiling for an ordinary session, not a target. An agent should only ever need the recent or relevant entries.

If the file passes a few hundred lines, split it into dated files in a `Session-Logs/` folder with an index. Never run both in the same repo.

## Decisions are reasons, not a diary

Each entry: the date, Helen's own words where they exist, the choice, the reasoning, and what it replaces. Read this file before changing anything that looks wrong.

The test: if an entry could start with "we then…", it belongs in the logbook.

## Is it worth writing down?

**Would a future agent be better off knowing this, or might it otherwise repeat the work, make the same mistake, or undo a deliberate choice?** If not, leave it out.

When lasting guidance changes, edit the document that owns it instead of adding an amendment underneath. Shortening never breaks a trail: if another record points at a heading or a link, keep it working.

## `00-Inbox/` — files handed over but not yet processed

Raw material exactly as Helen gave it, before anything has been read out of it.

| Folder | Means |
|---|---|
| `00-Inbox/` | Nothing has been taken out of this yet. |
| `x-Archive/` | Processed. Kept for provenance only. |

- **Byte for byte on the way in.** Do not rename, convert or tidy.
- **A `README.md` in the folder** says what each file is, one line each.
- **Name it in the Resume block** while it has files in it.
- **Only material from outside the repo.** Not an agent's own output.
- **Nothing in it is checked.** Do not cite a number from an inbox file as fact.

A file moves to `x-Archive/` when its content has been pulled out, and not before.

## The file index

`00-CODE_Files.md` lists every document with one line on what it is for, so nobody creates a second document for a job already covered. It is worth having once a repo passes roughly a dozen files. Where two documents could be confused, say which one counts. Add a file and its index line in the same commit; an index that lags is worse than none.

## Which repos need which

| Record | Needed by |
|---|---|
| Decisions | Every repo an agent touches. Not optional. |
| Logbook | Every repo where agents do work. |
| Workplan | Every repo with queued work. |
| Brief with a Resume block | Every active project. |
| File index | Repos past roughly a dozen files. |
| `00-Inbox/` | Created when the first file arrives. |
| Pointer to these standards | Every repo an agent works in. |

A finished or parked project does not need empty records.
