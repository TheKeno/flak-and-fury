---
name: next
description: Pick the next suitable item from the project's roadmap backlog, suggest it, and on the owner's go rename the session and start work. Use at the start of a fresh session.
---

# /next

Picks one backlog item, suggests it, waits for a go, then renames the session and starts.

## Steps

1. **Check the repo first.** Read the project `CLAUDE.md` and the Backlog section of its roadmap file; run `git status`.
   If an earlier session left uncommitted work, say so before anything else.
2. **Pick.** Favour items that are small and clear, don't touch files other sessions are editing
   (check `list_sessions` linked/other sessions and `git status`), and don't need the owner's input
   (3-views, sound decisions, taste calls). Name the pick with a one-line reason and a runner-up.
3. **Big items.** If the pick needs a design discussion or a survey of the repo, say so and propose a
   discussion session (card, `start_session` own_initiative) instead of building.
4. **Wait for the go.** Only an explicit "go", "build" or "do it" continues. The owner may pick the
   runner-up or something else instead.
5. **Session fit.** This session should be fresh. If it already holds other work, propose a card for a
   new session with a brief pointing at the backlog item, and stop.
6. **On the go, or whenever the task is decided** (the owner says go, picks the runner-up, names
   another item, or states their own task instead). The rename comes **first, before anything else**,
   and applies to every fresh session the owner created, whatever the session's title is now (e.g.
   "Next steps" or an auto-generated name):
   - Rename the session to `Area — task` (`set_session_title`; areas are in the project's CLAUDE.md).
     Only rename when you are certain which session is this one; `list_sessions` does not say, and a
     running session in the list is not necessarily this one. If unsure, ask the owner which session
     it is (or to rename it themselves) and never guess an id. Check the call succeeded and say the new
     title in one line. If the task is not a roadmap item, skip the roadmap and commit steps below
     but still rename.
   - In the roadmap, move the item out of Backlog into an `## In progress` section (create it just above
     `## Backlog` if missing), one line, noting the session title.
   - Commit only the roadmap file and push (message `Roadmap: in progress — <title>`, with the
     Co-Authored-By trailer from the session's attribution reminder).
   - Start the work, following the project's rules (test command, muted testing, etc.).

## Rules

- Never start building before the go.
- Never leave a fresh session under its default title once its task is decided: rename it as the
  first action, not as an afterthought.
- One task per session; don't pick up a second item.
