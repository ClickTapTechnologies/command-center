# Meta Questions on Anthropic / Claude Usage
- Goal: help Pierre keep up with how best to use Claude; project = his dashboard across HVRA, HVRA litigation, Gozon, 6250 Hollywood, All American II, CTT, plus best-practice Q&A.
- Vaults: /Volumes/BlackLionExtHD/claude-workspace/<vault> on "Black Lion" (24 GB RAM). Approve each vault individually, NOT the claude-workspace parent. A session at workspace root bypasses gozonme vault-wall + hvra-litigation rules.
- Disk: reuse ~/.local/bin/dev-prune.sh + LaunchAgent com.pierre.dev-prune (Sun 3:17 AM). Don't move/symlink caches to external; never delete files on external; confirm before simulator deletes. Big builds/containers go on external.
- HOA docs: OCR'd copies exist in hvra-records; reuse. HOA/Box record contents must NOT go to Anthropic; offer local processing (OCR, Ollama). Routing: HOA/board -> hvra-ops; claims/counsel/evidence -> hvra-litigation (findings via hvra-litigation/inbox on Pierre's yes).
- Standing rule: apply best-practice/config recs without asking, EXCEPT hvra-litigation (discuss first). Always ask before commit/push.
- Unattended/overnight work: isolated container/VM on external, no prod/push creds, red-teamed first. Auto mode blocks self-granted permissions; give Pierre a terminal command.
- Artifacts: setup audit https://claude.ai/artifact/9WiY2DMg73Qu25syR2yreL ; usage review https://claude.ai/artifact/27kjDmJ1MG7LaWPMSXjQZD ; Solo Segment Scorecard https://claude.ai/artifact/MJyShWwdoghtrMPBrHMwBx ; Trades Deep Dive https://claude.ai/artifact/6VXJae3rSWEBwStMsRHzsV ; Clio + Construction Data Models (incl. CA GC rules, form options, field-logic tabs; 268 fields, 233 vendor-verified) https://claude.ai/artifact/1UCnZC1ckrNu6Si3up9Vig ; Photographer Niches (incl. all-in-one shortfalls + incumbent revenue + sales-tax models) https://claude.ai/artifact/5TK5qSwHGicwyfHp3Md1Cp ; Token plan approvals (12-06 reset; answers in db collection "answers", docs item1-7 + general; read with db_list slug 3e9d23f2-4f23-4f59-a228-410fc3186899) https://claude.ai/artifact/8jSrNvEd8KRXanjdogfeZ6.

- Pierre 2026-12-05: GoZon and Calorie Gusto are separate claude.ai Projects that run their own work; this project = cross-project usage tracker/coordinator. Can't message other projects; proposed shared status file /Volumes/BlackLionExtHD/claude-workspace/_tools/usage-board.md (paste-in instruction on token plan page). Gozon ClickUp: open work = 4 Stripe bugs in testing (Dev List), no FRG task.

[WITHHELD from repo: 2026-12-04 line about Box access loss for HOA records (HOA content; stays in project memory).]

## How Pierre wants to work
- RULE (Pierre 2026-12-06): reset sprint over; maximize token efficiency. New task = new thread; resolve finished threads; keep architecture/decisions in memory (concise, pointers to files) so threads don't rediscover. Prefer coordinator answers/subagents for lookups over new threads; default no overnight/parallel runs.
- RULE (Pierre 2026-12-05): multiple questions/approvals = persistent HTML artifact with per-item answers, NOT a text list in chat.
- RULE (Pierre 2026-12-05): code changes = give the ENTIRE file, never piecemeal snippets.
[WITHHELD from repo: HOA Email Bouncer line (contains email addresses; stays in project memory).]
- RULE (Pierre 2026-11-26): deliverables/research as beautifully designed HTML (color, visual hierarchy), NOT markdown files. Great design is part of his philosophy and should permeate research and interactions. Confirmed 2026-11-27: charts/graphs convey info far better to him; visualize data, not just tables; filters should be independent and multi-select.
- Terse, actionable, no filler. One decision per post ("N of M"). Don't explain obvious product/UX principles (condescending).
- Aim top-decile, never medians; his edge: ex-Disney, Amazon, McKinsey; enterprise process engineering; trainer + psych grad. Flag strategy gaps proactively. Cite verified sources, don't assert.
- RULE (Pierre 2026-11-27): STOP flagging when he switches ideas ("no longer helpful"). Supersedes his earlier invitation to push back on idea-switching.
- Pierre 2026-11-27: construction insiders available: a GC friend, and an architect turned construction PM at a management consulting firm (can test the app and fill gaps).
- Research reference products first (incl. visuals); don't take his examples literally; don't jump to tests/execution before method is credible; finish desk research (wait for fetch quota) before proposing tests. Concurrent research agents OK, no page budget.
- RULE (Pierre 2026-11-26, strong): on app-idea/strategy work, do NOT make judgment calls for him. Iterate together: lay out options/dimensions with evidence, he makes each narrowing call. Claude's preference judgment isn't aligned with his.
- RULE (Pierre 2026-11-26): FINISH WHAT YOU START; no rabbit holes. Park new follow-up questions in a list and do them only after the original planned set is complete.
- Pierre 2026-11-26: NOT afraid of competing with big incumbents (he built apps for them; their quality is his bar). What he hates is SALES; he's OK with marketing. Don't frame incumbents as a scare factor.
- Pierre 2026-11-27: learns a domain from its data model; after seeing the Clio vs construction models he said business logic matters more than he thought. Likes ideas like "feed public study guides/codes into Claude to derive business rules"; suggest such shortcuts.
- Pierre runs Reddit Answers searches manually (blocked for Claude); give him queries phrased for Reddit's AI search (not as posts to humans); ask for pasted results/screenshots + links.
- Source tiers: verified = TrustMRR/CatMRR, acquisitions; aggregate = RevenueCat SOSA; estimates = Appfigures/Sensor Tower; self-reported = Starter Story, IndieHackers, X, Acquire listings.

## App ideas (research files in /mnt/project-files/first-app/ and calorie-mojo/; handoff in CTT vault revenue/handoff-app-ideas-2026-11.md, commit fd637b2, pushed)
- CURRENT THESIS (Pierre 2026-11-26): sell professional tools to solo business owners (not consumers, not Fortune 500). Thread "Find an app for solo contractors" (formerly "Find apps solo business owners will pay for"). Criteria: tool SPEND + painful underserved need + learnable. Invite app #2.
- CONSTRUCTION (Pierre 2026-11-27): GCs/remodelers, chosen on business-logic grounds. Data model 44 entities, 27 CA rules (B&P 7159 etc.), NAHB cost codes, 38 option lists (26 proposed defaults pending insider review). Buildertrend $449-1,099/mo; CoConstruct closed to new customers.
- PHOTOGRAPHERS (Pierre 2026-11-27): excited about "Shopify for photographers" all-in-one (site + CRM + galleries + booking); incumbents Pixieset, Zenfolio/ShootProof, Sprout Studio. Focus between construction and photographers not settled; Pierre decides. Theme building = effort concern (lowered desirability). Pierre prefers photographer-as-seller tax model (photographer's own Stripe/Square; app only calculates tax, like Pixieset/HoneyBook), not platform-as-seller (ShootProof/Zenfolio/Pic-Time).
- Calorie Mojo (CTT vault, start revenue/CONTEXT.md; check decisions/): native iOS first; price locked $9.99/mo or $59.99/yr; v1 no lessons; Plus = AI photos + keep-it-off tools + adaptive calorie target; 4-arm pay test planned; creator rev-share partner lead strategy. Parked.
- B2B/enterprise rejected 11-22 (no network, custom work doesn't productize). Verdicts: US Shopify->QBO sync no-go; France Shopify e-invoicing via PDP = go-to-test; gov bids wedge unproven; Joist challenger no-go; hypnosis no-go; realtor portraits no-go; custom gifts no-go; vault app parked; laser-engraving photo prep was a strong pick; glow-up app PAUSED; HOA board app + data products researched; solo lawyers secondary.

## Other
- RULE (Pierre 12-09, strong): NEVER call Marriott just "Management". Use "Marriott", "Residential Services Team", or "Property Management" (Association employs them, not vice versa). Applies to drafts, portal copy, minutes, everything.
- RULE (Pierre 12-09, strong): never call Marriott just "Management" (implies the Board works for them). Say "Marriott", "Residential Services Team" or "Property Management", in UI copy, data, texts and replies.
- RULE (Pierre 12-09, strong): NEVER give naked file paths. Attach screenshots/files to posts; otherwise give a clickable file:// link with full path (Mac vaults = /Volumes/BlackLionExtHD/claude-workspace/...).
- RULE (Pierre 12-07): anticipate needs; give the how/where details unprompted. Before saying "no thread did X", also search his Claude Code sessions (claude-code-remote list_sessions), not just project threads.
[WITHHELD from repo: Voice Memos archive line (personal recordings; stays in project memory).]
- HVRA Board Requests tracker state + questions artifact: see hvra-board-requests.md
- Board app POC screen designs (canvas link, open picks): see hvra-board-app-design.md
- Amenity outage calendar (data files, mailbox coverage gaps): see hvra-amenity-outages.md
- LA Decks rooftop deck contract state + signed-version check: see la-decks-rooftop-deck.md
- Board meetings (Dec 9 agenda, runoff, dossier path): see hvra-board-meetings.md
- Switching Anthropic accounts (/handoff, /resume, project snapshot): see handoff-across-accounts.md
- Gozon FRG: Cameo-style card hold, charge on delivery; server 27/28 tests (Deliver untested, no devnet SOL). Pierre wants it moved to GoZon App project (he'll start a thread there).
- Design-skill stack: ui-ux-pro-max -> frontend-design -> impeccable -> vercel web-design-guidelines -> webapp-testing (mobile: HIG/Material audits + simulator; needs macOS).
- Phone shell (12-11, working): Termius on iPhone -> SSH to black-lion via Tailscale ([IP redacted], user pierre, key only, tailnet-only). Tools + how-to: _tools/remote-shell/ (setup.sh check|addkey|harden|awake-on|awake-off). Use when Remote Control can't run a command (sudo etc.).
- Vault git needs -c user.name/email (Pierre Rivera); pushes over SSH = Pierre runs git push on Black Lion.

## Open questions for Pierre
1. Audit decision 5 of 5: commits per vault.
2. Dashboard content choice (Reminders only / + vaults / calendar).
- CalBuddy correction 2026-11-26: TrustMRR shows 9,586 active subs; own MRR not shown. Calorie localization: Mahlzait (DE) $2.7K MRR verified; most indie calorie clones ~$0; Mexico top-5 diet apps ~$2M/yr (Sensor Tower est). File calorie-language-markets.md.
