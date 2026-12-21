# Vaults, devices, disk

- Vaults: /Volumes/BlackLionExtHD/claude-workspace/<vault> on "Black Lion" (24 GB RAM). Approve each vault individually. A session at the workspace root bypasses the gozonme vault wall and hvra-litigation rules.
- Disk: reuse ~/.local/bin/dev-prune.sh and LaunchAgent com.pierre.dev-prune (Sun 3:17 AM). Big builds and containers go on the external drive (BlackLionExtHD is the SanDisk drive).
- Git in vaults needs -c user.name/email (Pierre Rivera). Pushes over SSH: Pierre runs git push on Black Lion.
- Phone shell: Termius on iPhone, SSH to black-lion over Tailscale (key only, tailnet-only). Tools and how-to in _tools/remote-shell/ (setup.sh check|addkey|harden|awake-on|awake-off). Use when Remote Control can't run a command (sudo etc.).
- Design-skill stack: ui-ux-pro-max, frontend-design, impeccable, vercel web-design-guidelines, webapp-testing (mobile: HIG/Material audits plus simulator; needs macOS).
- GoZon and Calorie Gusto are separate claude.ai Projects. This project can't message them; proposed shared status file _tools/usage-board.md. GoZon FRG (Cameo-style card hold, charge on delivery; server 27/28 tests) moves to the GoZon App project.
