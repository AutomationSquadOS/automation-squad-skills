# Automation Squad Skills

Free, open-source Claude Code skills for running AI work like an operator: fewer wasted tokens, less re-explaining, nothing half-done.

Starts with a pair that fixes a common pain: long Claude Code sessions burn tokens, but a fresh session loses track of which branch and worktree you were on.

## The skills

| Skill | What it does |
|---|---|
| [handoff](skills/handoff/SKILL.md) | `/handoff` writes HANDOFF.md (folder, branch, **worktree path**, done, next, decisions, gotchas), keeps it out of git, scrubs secrets, and prints the one command to start the next session in the right place |
| [pickup](skills/pickup/SKILL.md) | `/pickup` reads HANDOFF.md, checks you're in the right folder and branch, flags anything committed since, then starts on the next step |

## How it works

```
long session  ->  /handoff  ->  close it
                      |
                      v
cd "<folder>" && claude "/pickup"   ->  fresh context, same place, next step
```

**In the Claude desktop app:** start a new session, choose the folder `/handoff` printed, leave **Worktree** off, and type `/pickup`. Worktrees often live in hidden folders; press Cmd+Shift+G in the folder picker and paste the path.

Both skills work in git worktrees, and the handoff lists the local-only files (like `.env.local`) a fresh folder would be missing.

Why not just `claude --resume`? Resume reloads the whole old conversation, so it saves nothing on tokens. `/clear` works if you never left the folder; this pair works across worktrees, branches and days.

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/AutomationSquadOS/automation-squad-skills
cp -r automation-squad-skills/skills/* ~/.claude/skills/
```

**Claude app:** zip a skill folder (for example `skills/handoff`) and upload it under Settings > Capabilities > Skills.

## Join the community
Get new skills and workflow breakdowns first:
- **Free community:** https://www.skool.com/automationsquad
- **Website:** https://automationsquad.com

## Contributing
Issues and pull requests welcome. Keep skills short, plain-English and tool-agnostic where possible.

## License
MIT. See [LICENSE](LICENSE).
