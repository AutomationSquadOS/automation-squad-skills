---
name: handoff
description: Use when the user types /handoff or says wrap up, save state, or start a fresh session. Writes HANDOFF.md with the folder, branch and next steps, moves finished worktree work back to the main project folder so the next session opens the usual folder, and prints how to start it in the terminal or the desktop app.
---

# Handoff

Goal: the next Claude Code session opens the user's usual project folder, on the right branch, and knows exactly what to do first. Keep it short. A fresh agent should read it in under a minute.

## Steps

1. **Grab the facts with git, don't guess them:**
   ```bash
   pwd
   git rev-parse --show-toplevel
   git branch --show-current
   git worktree list
   git status --short
   git log --oneline -5
   date -u +%Y-%m-%dT%H:%M:%SZ
   ```
   This folder is a linked worktree (not the main project folder) when `git rev-parse --git-dir` differs from `git rev-parse --git-common-dir`. The main folder is the first path in `git worktree list`.
2. **Check which local-only files this folder needs.** List gitignored files the work depends on that a fresh folder would not have (for example `.env`, `.env.local`, `.dev.vars`, `.claude/launch.json`, deploy state folders):
   ```bash
   git ls-files --others --ignored --exclude-standard --directory | grep -vE 'node_modules|dist|build|\.cache|\.wrangler|coverage' | head -30
   ```
   Note the names only, never their contents.
3. **If this is a linked worktree, move the work home to the main folder.** The next session should open the folder the user always uses, not a hidden worktree path. A branch can be checked out in only one folder at a time, so the worktree has to let go of it first.

   Do it only when all of these are true; otherwise skip this step and hand off in the worktree:
   - this worktree has no uncommitted changes to tracked files (`git status --porcelain --untracked-files=no` is empty);
   - the main folder has none either (`git -C "<main>" status --porcelain --untracked-files=no` is empty);
   - no other session is working in the main folder (ask the user if unsure).

   ```bash
   MAIN="$(git worktree list --porcelain | sed -n '1s/^worktree //p')"
   BRANCH="$(git branch --show-current)"
   PREV="$(git -C "$MAIN" branch --show-current)"
   git switch --detach
   git -C "$MAIN" switch "$BRANCH" || git switch "$BRANCH"   # on failure, give the branch back and skip
   ```
   Then copy each local-only file from step 2 into the main folder if it isn't already there. Never overwrite an existing file:
   ```bash
   [ -e "$MAIN/<name>" ] || cp -R "<name>" "$MAIN/<name>"
   ```
   From here on, `<folder>` means the main folder. Record `$PREV` (the main folder's old branch) in the handoff. Stop any dev server still running from the worktree.
4. **Write `HANDOFF.md`** at the top of `<folder>`. Overwrite any old one. Fill every section; write "none" rather than leaving one blank.

   ```markdown
   # Handoff - <UTC time from `date -u`, e.g. 2026-01-15T17:05:00Z>

   ## Where
   - Folder: <full path>
   - Branch: <branch>
   - Worktree: <no; or "moved home from <worktree path>, main folder was on <PREV>"; or yes plus why it stayed>
   - Last commit: <hash + message>
   - Uncommitted changes: <list or none>
   - Local-only files this folder has: <names, or none>

   ## Goal
   <one or two sentences: what we're building and why>

   ## Done
   - <bullets>

   ## Next (do #1 first)
   1. <first concrete action>
   2. ...

   ## Decisions (and why)
   - <choice> - <reason>

   ## Gotchas / what failed
   - <things tried that didn't work, traps, env quirks>

   ## Key files
   - <path> - <why it matters>
   ```
5. **Keep it out of git.** Add `HANDOFF.md` to the shared exclude file, which works in the main folder and in worktrees (in a worktree `.git` is a file, so `.git/info/exclude` fails):
   ```bash
   EX="$(git rev-parse --git-common-dir)/info/exclude"
   mkdir -p "$(dirname "$EX")"
   grep -qxF HANDOFF.md "$EX" 2>/dev/null || echo HANDOFF.md >> "$EX"
   ```
   Don't commit it unless the user asks.
6. **Safety check before finishing.** Scan the file for anything that looks like an API key, token, password or .env value. Remove it and say so.
7. **Hand over how to start the next session.** Print both:
   - **Terminal:**
     ```bash
     cd "<folder>" && claude "/pickup"
     ```
   - **Desktop app (Code tab):** start a new session in the usual project folder (`<folder>`), leave **Worktree off**, and type `/pickup`. Only if the work stayed in a hidden worktree: press Cmd+Shift+G in the folder picker and paste the path.

   Copy the terminal line to the clipboard if a clipboard tool exists: `pbcopy` (macOS), `clip.exe` (Windows/WSL), `wl-copy` or `xclip -selection clipboard` (Linux). Skip silently if none is installed.
8. **Report in 3 lines max:** where HANDOFF.md is, the branch, and Next #1. Tell the user they can close this session now. If the work moved home, add that the old worktree is now unused and can be removed. If it stayed in a worktree, add: don't delete or archive this session's worktree until the next session is done.

## Rules
- Facts from git beat memory. If anything conflicts, trust git.
- If there are uncommitted changes, ask once whether to commit them (with a WIP message) before handing off. Committing first lets step 3 move the work home. Default: leave them, hand off in place, and list them in the file.
- Under ~60 lines. Decisions need the reason, not just the outcome.
- Never force a branch switch, discard changes, or overwrite files in the main folder. If anything in step 3 fails, put things back and hand off in the worktree.
- If the user wants future worktrees to get the local-only files automatically, suggest a `.worktreeinclude` file in the main folder listing them (`.gitignore` syntax; only gitignored files are copied). Suggest it; don't create it without asking.
