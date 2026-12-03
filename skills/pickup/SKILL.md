---
name: pickup
description: Use at the start of a session when the user types /pickup or says continue where we left off. Reads HANDOFF.md, checks the folder and branch still match and what changed since, then starts on the first next step.
---

# Pickup

Goal: resume from the last session's HANDOFF.md safely, without the user re-explaining anything.

## Steps

1. **Find it.** Look for `HANDOFF.md` at the repo root (`git rev-parse --show-toplevel`). If it's missing, run `git worktree list` and check each worktree for one. If you find it in another folder, tell the user to start the session in that folder (terminal: `cd "<folder>" && claude "/pickup"`; desktop app: choose that folder with Worktree off and type `/pickup`). If none exists, say so in one line and ask what to work on.
2. **Read it fully** before doing anything.
3. **Verify location:**
   ```bash
   pwd
   git branch --show-current
   git status --short
   git worktree list
   ```
   If the folder or branch doesn't match the handoff, stop and give the exact fix:
   - If `git worktree list` shows the handoff's branch checked out in another folder, the fix is to open that folder. `git switch` will fail there, because a branch can be checked out in only one folder at a time.
   - Otherwise give the exact `cd` or `git switch`. Don't switch branches yourself if there are uncommitted changes.
4. **Check local-only files.** If the handoff lists local-only files (such as `.env.local`), check they exist here by name. If any are missing, say which ones before starting work that needs them. Never print their contents.
5. **Freshness check** (what changed since the handoff was written), using the handoff's UTC time:
   ```bash
   git log --oneline --since="<handoff UTC time, e.g. 2026-01-15T17:05:00Z>"
   ```
   - **Fresh:** same branch, no new commits, under 2 days old. Go.
   - **Stale:** new commits, files in Key files changed, or over 2 days old. List what changed in 2-3 lines, then continue unless something contradicts Next #1.
6. **Confirm in 3 lines max:** branch, the goal, and "Starting on: <Next #1>". Then start it. Don't ask permission for Next #1 unless the check above flagged a conflict.
7. **Keep it current as you go.** When a Next item is finished, tick it in HANDOFF.md. The next `/handoff` overwrites the file anyway.

## Rules
- Git is the source of truth; the handoff is notes. If they disagree, say so and go with git.
- Respect the Gotchas section: don't retry something it says already failed without a new reason.
- Starting Next #1 without asking never overrides the user's standing rules (CLAUDE.md, project instructions). Still ask before committing, pushing, deploying or anything else those rules say to confirm.
