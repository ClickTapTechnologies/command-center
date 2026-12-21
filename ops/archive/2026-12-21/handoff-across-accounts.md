---
name: handoff-across-accounts
description: File-based /handoff + /resume skills for switching Anthropic accounts; read before handoff work
---
- Why: claude.ai Projects, project memory, artifacts and account skills don't carry to Pierre's 2nd account. Disk/git = source of truth.
- Skills (rev 2, 2026-12-19, after GoZon + Calorie Gusto reviews): CTT vault .claude/skills/handoff/ and resume/; settings in CLAUDE.md "Handoffs (any account)" (commit yes|no, wall terms, log). Copies in /mnt/project-files/handoff-skill/.
- Design: one file per branch at <workstream>/handoff/<branch>.md; runs after Load Order; secret/PII + wall scan before save; commits only in vaults with commit: yes, never in code repos or local-only (FIG) branches (those get .git/info/exclude); appends log.md; links decisions, never copies.
- v3 (12-19, after 2nd review round): scan.sh (BLOCK secrets/phone/wall, REVIEW 6-digit/Route53/email; empty wall = stop); git-common-dir exclude for worktrees; multi-repo rows; version line + /resume mismatch warning; .gitattributes log.md merge=union. GoZon installs its own copy via gozon-install-brief.md (rules file + CLAUDE.md Handoffs, commit: no). Pierre said: don't commit until both projects re-check.
- v4 (12-19): Gusto verdict yes on v3; GoZon gaps fixed (AWS acct/E.164 BLOCK, base64-40/base58-44 REVIEW, VERSION checksum, resume walks up to settings folder, primary branch defined, queue/merge-gate lines). Review copy + FEEDBACK-*.md in _tools/handoff-skills/. Duet per-account kill switch/caps = Gusto's own QUEUE.md work, not the skill.
- Committed 12-19: 49f3a62b on claude/handoff-skills (from origin/main 1b7a2358), not pushed (VM can't SSH to GitHub; Pierre pushes). e01d63c4 removed from claude/gusto-pbxproj-sync. Working-tree copies remain untracked there.
- REJECTED: exporting claude.ai project chat/memory into git (leaks secrets/PII, breaks vault walls). Use a 5-line "Chat state" section instead.
- Per-vault install on purpose, NOT ~/.claude/skills (walls differ per vault).
- Both reviewers flagged Anthropic terms risk of rotating accounts to beat limits (AUP multiple-accounts / bypass-restrictions clauses); clean path = extra usage / higher plan.
- 2nd account's cloud sessions see skills only after merge to main of ClickTapTechnologies/ctt. Local Claude Code on Black Lion sees them from disk.
- CTT git identity: Pierre Rivera <[CTT business email redacted]>. Device sessions can't delete: git leaves .lock files; mv them aside under .git.
