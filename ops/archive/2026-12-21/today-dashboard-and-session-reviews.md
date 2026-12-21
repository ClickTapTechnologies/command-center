---
name: today-dashboard-and-session-reviews
description: Pierre's existing Today dashboard (Reminders) pieces, the 2026-11-20 audit/usage-review artifacts, and how to read other sessions' transcripts
metadata:
  type: project
  modified: 2026-11-21T00:25:20.908Z
---

Today dashboard (started 2026-11-19, commit "Add Apple Reminders CLI/MCP tool and Today dashboard"):
- Artifact: https://claude.ai/artifact/S9irdaUuqzb7oa1o954a97
- Source: /Volumes/BlackLionExtHD/claude-workspace/_tools/dashboard/today.html, snapshot script snapshot.py alongside
- Live Reminders via `host:reminders` MCP (`~/.local/bin/reminders mcp`); works only when opened in the Claude desktop app on the Mac. Skill: ~/.claude/skills/today-dashboard
- 2026-11-20 usage review: it disappointed because it read ~299 auto-written to-dos from hvra-litigation hooks and only refreshed on request.

2026-11-20 reports. Both were closed the same day: all four Fix-now items done (settings.local.json went from 58 to 24 rules, backup kept, nothing committed). R1 done: litigation hooks removed, auto-notes archived, state.md cleared. H1, P1, D1, C1 also Fixed per the audit's own re-check table (confirmed 2026-12-05). Only U1 (partly) and A1 (not rechecked) remain.
- Setup audit: https://claude.ai/artifact/9WiY2DMg73Qu25syR2yreL (session_01R4TEroJNCdWh242SKvVGnf). Asks: fix S1,S2,M1,M2 or only S1,S2?
- Usage review: https://claude.ai/artifact/27kjDmJ1MG7LaWPMSXjQZD (session_01R4TErmt8QPcyhrVw5kn8XT). Asks: turn off litigation hooks (R1)?

Reading another session: ~/.claude/projects can't be granted as a folder (protected Claude data). Use claude-code-remote get_session (status, artifacts, pending question) and list_events with kinds [user, assistant] by session id; output is large, parse the saved file with jq/python.

Related: [[pierre-preferences]]
