# Artifacts and dashboards

Artifacts (claude.ai/artifact/<id>):
- Setup audit 9WiY2DMg73Qu25syR2yreL; usage review 27kjDmJ1MG7LaWPMSXjQZD (both closed 11-20; only U1 partly and A1 unchecked remain).
- Solo Segment Scorecard MJyShWwdoghtrMPBrHMwBx; Trades Deep Dive 6VXJae3rSWEBwStMsRHzsV.
- Clio + Construction Data Models 1UCnZC1ckrNu6Si3up9Vig (268 fields, 233 vendor-verified).
- Photographer Niches 5TK5qSwHGicwyfHp3Md1Cp.
- Token plan approvals 8jSrNvEd8KRXanjdogfeZ6 (12-06 reset; answers in db collection "answers", docs item1-7 + general; db_list slug 3e9d23f2-4f23-4f59-a228-410fc3186899).
- Today dashboard S9irdaUuqzb7oa1o954a97.

Today dashboard: source _tools/dashboard/today.html plus snapshot.py; live Reminders via the host:reminders MCP (~/.local/bin/reminders mcp), only inside the Claude desktop app on the Mac; skill ~/.claude/skills/today-dashboard. Weakness found 11-20: read ~299 auto-written to-dos and refreshed only on request.

Reading another session: ~/.claude/projects can't be granted as a folder. Use claude-code-remote get_session and list_events (kinds user, assistant) by session id; parse the saved output with jq or python.
