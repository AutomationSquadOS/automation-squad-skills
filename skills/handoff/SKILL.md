---
name: handoff
description: Use when the user types /handoff or says wrap up, save state, or start a fresh session. Writes HANDOFF.md with the folder, branch, worktree path and next steps, and prints how to start the next session in the right place, in the terminal or the desktop app.
---

# Handoff

Goal: the next Claude Code session starts in the right folder, on the right branch, and knows exactly what to do first. Keep it short. A fresh agent should read it in under a minute.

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
   This folder is a linked worktree (not the main checkout) when `git rev-parse --git-dir` differs from `git rev-parse --git-common-dir`.
2. **Check which local-only files this folder needs.** List gitignored files the work depends on that a fresh folder would not have (for example `.env`, `.env.local`, `.dev.vars`, `.claude/launch.json`):
   ```bash
   git ls-files --others --ignored --exclude-standard --directory | grep -vE 'node_modules|dist|build|\.cache|\.wrangler|coverage' | head -30
   ```
   Note the names only, never their contents.
3. **Write `HANDOFF.md`** in the repo root (top of the worktree). Overwrite any old one. Fill every section; write "none" rather than leaving one blank.

   ```markdown
   # Handoff - <UTC time from `date -u`, e.g. 2026-01-15T17:05:00Z>

   ## Where
   - Folder: <full path from git rev-parse --show-toplevel>
   - Branch: <branch>
   - Worktree: <no, or yes plus the main repo path>
   - Last commit: <hash + message>
   - Uncommitted changes: <list or none>
   - Local-only files this folder has: <names from step 2, or none>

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
4. **Keep it out of git.** Add `HANDOFF.md` to the shared exclude file, which works in the main checkout and in worktrees (in a worktree `.git` is a file, so `.git/info/exclude` fails):
   ```bash
   EX="$(git rev-parse --git-common-dir)/info/exclude"
   mkdir -p "$(dirname "$EX")"
   grep -qxF HANDOFF.md "$EX" 2>/dev/null || echo HANDOFF.md >> "$EX"
   ```
   Don't commit it unless the user asks.
5. **Safety check before finishing.** Scan the file for anything that looks like an API key, token, password or .env value. Remove it and say so.
6. **Hand over how to start the next session.** Print both:
   - **Terminal:**
     ```bash
     cd "<folder>" && claude "/pickup"
     ```
   - **Desktop app (Code tab):** start a new session, choose the folder `<folder>`, leave **Worktree off**, and type `/pickup`. If the folder is hidden (for example under `.claude/worktrees/`), press Cmd+Shift+G in the folder picker and paste the path.

   Copy the terminal line to the clipboard if a clipboard tool exists: `pbcopy` (macOS), `clip.exe` (Windows/WSL), `wl-copy` or `xclip -selection clipboard` (Linux). Skip silently if none is installed.
7. **Report in 3 lines max:** where HANDOFF.md is, the branch, and Next #1. Tell the user they can close this session now. If this is a worktree, add: don't delete or archive this session's worktree until the next session is done, because the next session works in it.

## Rules
- Facts from git beat memory. If anything conflicts, trust git.
- If there are uncommitted changes, ask once whether to commit them (with a WIP message) before handing off. Default: leave them, but list them in the file.
- Under ~60 lines. Decisions need the reason, not just the outcome.
- Point the next session at the folder that already has the branch checked out. A branch can be checked out in only one folder at a time, so another folder can't switch to it.
- If the user wants future worktrees to get the local-only files automatically, suggest a `.worktreeinclude` file in the main repo root listing them (`.gitignore` syntax; only gitignored files are copied). Suggest it; don't create it without asking.
