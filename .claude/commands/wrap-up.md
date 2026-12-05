---
description: Finish the current task: tests, roadmap, commit, push, then say whether the session is safe to archive
---

Wrap up this session's task. Use the "Project facts" in this project's `CLAUDE.md` for the test
command, roadmap file and repo rules.

1. Run `git status` and summarise what changed in this session.
2. Run the project's test command. If anything fails, stop and report the failure; don't continue.
3. Update the roadmap: move finished work to Done, and write anything settled into Decisions. Update
   any other doc the change touches (for example a tuning or data reference).
4. If this session did **bulk moves, renames or deletes**, show a summary and wait for the owner's go
   before pushing.
5. Commit with a message in the style of the repo's recent commits, then push following the project's
   account rules.
6. Report: the commit hash, what was done, anything left undone or unverified, and **"safe to
   archive"** only when everything is committed and pushed. If a real follow-up remains, offer it as a
   one-click card for a new session. If this session got long, recommend a fresh one for the next task.

If the work is unfinished and the owner wants to stop, pause instead: add `(paused)` to the session
title, write `notes/<task>.md` (done, next, where the files are), add one roadmap line, commit and push.
