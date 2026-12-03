---
name: handoff
description: Use when the user types /handoff or says wrap up, save state, or start a fresh session. Writes HANDOFF.md with the folder, branch, worktree path and next steps, and prints the one command that starts the next session in the right place.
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
   ```
2. **Write `HANDOFF.md`** in the repo root (top of the worktree). Overwrite any old one. Fill every section; write "none" rather than leaving one blank.

   ```markdown
   # Handoff - <date time>

   ## Where
   - Folder: <full path from git rev-parse --show-toplevel>
   - Branch: <branch>
   - Worktree: <yes/no; if yes, the main repo path too>
   - Last commit: <hash + message>
   - Uncommitted changes: <list or none>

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
3. **Keep it out of git.** Add `HANDOFF.md` to `.git/info/exclude` (local only, so it never lands in a PR). Don't commit it unless the user asks.
4. **Safety check before finishing.** Scan the file for anything that looks like an API key, token, password or .env value. Remove it and say so.
5. **Hand over the command.** Print one copy-paste line:
   ```bash
   cd "<folder>" && claude "/pickup"
   ```
   Also copy it to the clipboard if a clipboard tool exists: `pbcopy` (macOS), `clip.exe` (Windows/WSL), `wl-copy` or `xclip -selection clipboard` (Linux). Skip silently if none is installed.
6. **Report in 3 lines max:** where HANDOFF.md is, the branch, and Next #1. Tell the user they can close this session now.

## Rules
- Facts from git beat memory. If anything conflicts, trust git.
- If there are uncommitted changes, ask once whether to commit them (with a WIP message) before handing off. Default: leave them, but list them in the file.
- Under ~60 lines. Decisions need the reason, not just the outcome.
