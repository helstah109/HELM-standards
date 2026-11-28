# Starting a new repo

Helen creates the empty repository herself. An agent then sets it up in one sitting, in this order.

1. **Look before adding anything.** If the repo already has files, read them first and keep its existing names and conventions. This checklist is for empty repos; an existing one is brought into line gradually, never by adding a second set of files.
2. **Agree the project code.** A short code in capitals, used as the prefix on the project's files. Ask Helen if it is not obvious. See [FILE-NAMING.md](FILE-NAMING.md).
3. **Copy the [starter/](starter/) files** into the repo root and replace `CODE` in the file names and contents with the project code.
4. **Fill in the brief**: what the project is, in a few lines, and the Resume block with the one next action.
5. **Fill in the local rules in `AGENTS.md`**: anything specific to this project, any exception to these standards with its reason, and the Git author details Helen requires.
6. **Record the first decision**: that the repo exists, what it is the home for and what it is not.
7. **Write the first logbook entry.**
8. **Commit, push, and read the commit back from GitHub.** Report the commit ID.
9. **Tell Helen it is ready to register** in her private command center, or register it yourself if you have access to it.

## What not to create yet

- **No workplan** until there is queued work.
- **No file index** until the repo passes roughly a dozen files.
- **No `00-Inbox/`** until Helen hands over a file.

Empty files that nobody updates teach everyone to distrust the full ones.

## Upkeep, every working session

- **Before editing:** check which branch you are on and whether anything is unsaved or unpublished. If the copy is messy or out of step with GitHub, stop and report it; do not tidy it yourself.
- **While working:** put each thing in the one file that owns it. See the table in [PROJECT-RECORDS.md](PROJECT-RECORDS.md).
- **Before finishing:** take finished items out of the workplan, write the logbook entry, update the Resume block with the next action, commit, push, and confirm the commit on GitHub. These routine records go straight to main; the project's `AGENTS.md` says what needs review first.
- **Say what you could not do.** Work that only exists in your workspace is not done.
