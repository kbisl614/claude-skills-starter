# Claude Code Skills — Starter Pack

A set of general-purpose skills for Claude Code covering session continuity, daily focus, and common dev tasks.

## Installation

Copy the `skills/` and `agents/` folders into your `~/.claude/` directory:

```bash
git clone https://github.com/kbisl614/claude-skills-starter.git
cp -r claude-skills-starter/skills/* ~/.claude/skills/
cp -r claude-skills-starter/agents/* ~/.claude/agents/
```

Claude Code picks them up immediately — no restart needed.

---

## Skills Included

### Session
| Skill | Command | What It Does |
|---|---|---|
| handoff | `/handoff` | Saves session state to `~/.claude/handoffs/` before closing — cold start docs, next steps, decisions, blockers |
| resume | `/resume` | Reads the last handoff and surfaces a ready-to-go status at the start of a new session |
| focus | `/focus` | Shows today's priorities from `~/.claude/FOCUS.md`. `/focus <items>` to update. |

### Research
| Skill | Command | What It Does |
|---|---|---|
| yt-transcript | `/yt-transcript` | Pull YouTube transcripts into `~/obsidian-vault/inbox/` — single video, full channel, playlist, or batch file. Optional AI summary. |

### Dev
| Skill | Command | What It Does |
|---|---|---|
| review | `/review` | Pre-commit code check — flags issues before committing |
| audit | `/audit` | Scans project files for broken, stale, or dead items |
| git-recovery | `/git-recovery` | Recover from git disasters: lost commits, bad merge, deleted branch, pushed secrets |
| github-actions | `/github-actions` | Write CI/CD pipeline workflows for `.github/workflows/` |
| docker | `/docker` | Dockerfiles and docker-compose configs for any stack |
| env-setup | `/env-setup` | Bootstrap project env config — `.env.example`, `.gitignore`, multi-env setup |
| api-design | `/api-design` | Design REST APIs with consistent structure and OpenAPI spec |
| release-notes | `/release-notes` | Generate changelogs from git history |
| mcp-builder | `/mcp-builder` | Build a custom MCP server to connect Claude to any tool or API |

---

## Session Continuity Setup

The `handoff` and `resume` skills store files in `~/.claude/handoffs/`. No additional setup needed — the folder is created automatically on first use.

Optional: create `~/.claude/FOCUS.md` and `~/.claude/Tasks.md` for daily priority tracking that `/handoff` and `/resume` will read automatically.
