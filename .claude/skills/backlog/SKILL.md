---
name: backlog
description: Add a task to the project's roadmap backlog. Takes a short description, asks a few clarifying questions if needed, writes one bullet at the top of the Backlog section, commits and pushes. Never researches or builds.
---

# /backlog <short description>

Adds one line to the project's roadmap backlog and stops. This is the owner's way of parking a task.

## Steps

1. **Find the roadmap.** Read "Roadmap file" in the project's `CLAUDE.md` (default `ROADMAP.md`) and locate its `## Backlog` section.
2. **Clarify, only if needed.** Ask at most two or three short questions when the description is ambiguous
   (what is wanted, which area, what done looks like). Offer a recommended answer to each. If the description is clear, ask nothing.
3. **Check duplicates.** If a similar backlog line exists, show it and ask: add anyway, or merge into it.
4. **Write one bullet at the top of the Backlog section** (newest first):
   `- **Title** (area, if the project has areas): one sentence of context.`
   Same style as the surrounding bullets. Keep it short; wrap long lines like the rest of the file.
5. **Commit and push.** Stage only the roadmap file (other sessions share the folder; never `git add -A`).
   Message: `Roadmap: backlog — <title>`, ending with the Co-Authored-By trailer from the session's attribution reminder.
   Push to the branch the project uses (the project CLAUDE.md names it and any account to use).
6. **Say what you added**, in one line. Then stop.

## Hard rules

- **No research, no code, no tests, no building.** Words like "adjust accordingly" or "fix" in the description describe the later task, not a go.
- A task that needs real work belongs in its own session later; do not start one, and do not do it here.
- If the roadmap has no `## Backlog` section, say so and ask where to put it.
