# File and repository naming

## Files and folders

- **Project code first, in capitals.** A sub-project has its own code, such as `ABC-XY`.
- **Underscores separate elements; dashes separate words inside an element.** `ABC-XY_Assets_Short-Videos_2026`
- **After the code**, the next word has a capital first letter. Later elements are capitalized where it helps the eye.
- **Exact dates** use `YY-MM-DD`. A year alone is fine where that is enough.
- **`00-`** puts a file or folder at the top.
- **`x-Archive/`** is the archive folder; the `x` sorts it to the bottom.
- **`00-Inbox/`** holds files handed over and not yet processed.

Exceptions: `AGENTS.md`, `CLAUDE.md` and `README.md` keep their usual names. Short working folders such as `/raw` and `/processed` are fine where Helen asks for them. The README points to the brief.

## Repositories

**`CODE-short-name`**: code in capitals, the rest lowercase with dashes, for example `ABC-autumn-launch`. No season or date in a repo name. Repos holding only code may stay all lowercase. Older repos are left alone; renaming is not urgent.

## A typical project repo

```
ABC-autumn-launch/
├── AGENTS.md
├── CLAUDE.md            contains only @AGENTS.md
├── README.md            points at the brief
├── 00-ABC_Brief.md
├── ABC_Workplan.md
├── ABC_Decisions.md
├── ABC_Logbook.md
└── x-Archive/
```
