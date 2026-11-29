# Set up a fleet host

Use the sections needed for this host. Apply the roster's channel and
per-machine settings before installing or upgrading T3.

## Linux T3 service

Use a supported Node version for the chosen T3 release. When the host needs
a user-local Node, install the matching platform build from nodejs.org under
`~/.local/share/t3-node` and put its `bin` on `PATH`. The fleet has used
Node 24 for this layout.

For a new service, install the exact fleet release with
`env -u T3_SERVICE_LAUNCHER_CONTEXT npx -y t3@<version> service install`.
For an existing service, back up its SQLite state with SQLite's `.backup`
command and copy its settings before upgrading. Check systemd drop-ins for an
old launcher override if the service starts looping after a runtime upgrade.

On a host that needs its existing Tailscale Serve exposure configured, add
`Environment=T3CODE_TAILSCALE_SERVE=true` under `[Service]` in a user-unit
drop-in. Inspect existing drop-ins first and preserve unrelated settings.
Reload the user units and apply the change when the service is idle. Enable
linger for a host that must serve while the user is logged out.

## macOS T3 desktop

Use the desktop app and channel recorded in the roster. Launch the app in
the logged-in GUI session and verify its local listener. When setting up the
fleet's Tailscale Serve mount, point it at the app's local HTTP listener,
normally `http://127.0.0.1:3773`. If the host's Tailscale name has changed,
check the roster and the current Serve mount before making changes. Keep
existing Connect links in place.

## Providers and workspace

Enable and configure only the requested instances using the host's documented
auth and proxy setup. A CLI install or successful version check alone does not
verify authentication. Confirm an onboarding turn through T3 succeeds and
add the requested workspace as a T3 project if it is missing.

## Scheduled skill sync

From the directory containing the loaded `SKILL.md`, use the files under
`scripts/`. Install the sync entrypoint at `~/.local/bin/claude-skills-sync`
with executable permissions. It needs Python 3 and handles Codex marketplace
setup and refresh. To bootstrap Claude, use the HTTPS marketplace URL:

```sh
claude plugin marketplace add https://github.com/BlaiseBaptist/blaise-skills.git
claude plugin install t3-fleet@blaise-skills --scope user
```

Install the `desktop` plugin on boxes with a display, if part of the setup.

- **Linux:** Install `claude-skills-sync.service` and
  `claude-skills-sync.timer` under `~/.config/systemd/user/`. Run
  `systemctl --user daemon-reload` and
  `systemctl --user enable --now claude-skills-sync.timer`. Check a service
  run in the user journal.
- **macOS:** Install `com.blaise.claude-skills-sync.plist` under
  `~/Library/LaunchAgents/`, substituting the target user's absolute home
  directory for `HOME_DIR`. Bootstrap it in the logged-in user's GUI domain
  with `launchctl bootstrap gui/$(id -u) <plist-path>`. Check
  `~/Library/Logs/claude-skills-sync.log` after it runs.
