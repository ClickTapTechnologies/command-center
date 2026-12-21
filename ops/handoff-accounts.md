# Switching Anthropic accounts: /handoff and /resume

- Why: claude.ai Projects, project memory, artifacts and account skills don't carry to a 2nd account. Disk and git are the source of truth.
- Skills (v4, 12-19): CTT vault .claude/skills/handoff/ and resume/; settings in CLAUDE.md "Handoffs (any account)". Copies in the project's handoff-skill/ folder; review copy and FEEDBACK-*.md in _tools/handoff-skills/.
- Design: one file per branch at <workstream>/handoff/<branch>.md; secret/PII and wall scan before save (scan.sh); commits only in vaults with commit: yes, never in code repos; links decisions, never copies. GoZon installs its own copy (gozon-install-brief.md, commit: no).
- Committed 12-19: 49f3a62b on claude/handoff-skills in the CTT repo, not pushed (Pierre pushes). Pierre said not to commit further until both projects re-check.
- Rejected: exporting claude.ai chat or memory into git (leaks secrets/PII, breaks vault walls). Use a 5-line "Chat state" section.
- Per-vault install on purpose, not ~/.claude/skills.
- Terms risk: rotating accounts to beat limits may breach Anthropic's usage policy; clean path is extra usage or a higher plan.
- A 2nd account's cloud sessions see skills only after merge to main of the CTT repo. Local Claude Code on Black Lion sees them from disk.
- Device sessions can't delete: git leaves .lock files; mv them aside under .git.
