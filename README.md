# EXEC COS — Personal AI Team

Companion to [DEV COS](../DEV%20COS/README.md). Where DEV COS is the SDLC team that delivers software, **EXEC COS is your personal AI team that runs your day** — research, thinking, communication, ops.

Inspired by the AI Daily Brief episode ["The 4 AI Team Members Execs Should Hire Right Now"](https://open.spotify.com/episode/3yr8bCxvHW761bEkrNuzeT) — research analyst, strategic thought partner, communication expert, operational powerhouse. This project starts with the **operational powerhouse** (email triage specifically) and grows as the need is real.

## Current agents

| Slug | Pillar | What it does |
|---|---|---|
| `email-triager` | operations | Triages your M365 inbox on a schedule. Categorizes (urgent / response / FYI / scheduling / junk), drafts replies for response-needed items, surfaces what matters in a brief. Runs automatically via scheduled tasks. |

## How this project relates to DEV COS

Same install pattern: source lives here, install copies in `~/.claude/skills/`. Cowork and Claude Code load from the install location.

**Use DEV COS's sync script** with `-SourceRoot` pointing here — no duplicate script needed:

```powershell
cd 'C:\Users\TimAbbs\Documents\Claude\Projects\DEV COS'
.\tools\sync-to-skills.ps1 -SourceRoot 'C:\Users\TimAbbs\Documents\Claude\Projects\EXEC COS'
```

Or stage via Claude — same Python sync logic works against either project root.

## How "always on" works

Cowork doesn't run agents continuously, but it does have scheduled tasks. EXEC COS uses them — currently four schedules for email triage:

| Cron (local time) | When | Mode |
|---|---|---|
| `30 7 * * 1-5` | 7:30am weekdays | MORNING — comprehensive triage since yesterday 5pm |
| `0 8-11,13-16,18 * * 1-5` | Hourly 8–11am, 1–4pm, 6pm weekdays | HOURLY — lightweight, urgent-only flag |
| `30 12 * * 1-5` | 12:30pm weekdays | MIDDAY — recap + new urgent + drafts |
| `0 17 * * 1-5` | 5pm weekdays | EOD — summary of day, what's open, tomorrow's queue |

Note: scheduled tasks fire only when Cowork is open. If closed at the scheduled time, they run on next launch.

## Prerequisites

1. **M365 connector authenticated** in Cowork settings → Connectors → Microsoft 365. OAuth against your AgileFleet tenant. One-time setup.
2. **Sync run** so `~/.claude/skills/email-triager/SKILL.md` exists.

## Configuration (tune the rubric)

The triager has placeholders for your VIP senders, urgent keywords, junk patterns, and reply tone. Edit `agents/operations/email-triager/SKILL.md` and look for the `## Configuration` section near the bottom of the system prompt. Re-sync after editing.

Default values are sensible starters; refine after a week of real use.

## Growing this project

When you're ready to add the other three from the podcast:
- `research-analyst` — market / competitor / trend research
- `strategic-thought-partner` — decision-framing, brainstorming, sharp questions
- `communication-expert` — drafts emails, presentations, exec messaging

Just create them under `agents/<pillar>/<slug>/SKILL.md` and re-run the sync. When the agent count justifies it, add `orchestrators/exec-cos/SKILL.md` (mirror of DEV COS's `sdlc-cos`) to orchestrate personal-productivity workflows end-to-end.

Until then, invoke specialists directly (`/email-triager` on demand) or via their scheduled tasks (automatic).
