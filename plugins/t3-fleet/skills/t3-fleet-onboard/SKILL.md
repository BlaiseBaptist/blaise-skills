---
name: t3-fleet-onboard
description: Onboard a machine to Blaise's T3 Code fleet, or diagnose and repair a fleet host's T3 service, Tailscale access, or scheduled skill sync. Use for host operations, not general T3 product or provider feature questions.
---

# T3 fleet onboarding and repair

Read the [fleet roster](https://github.com/BlaiseBaptist/T3_code_improvements/blob/main/fleet.md)
from the local `T3_code_improvements` checkout when available. It owns host
names, current versions and channels, and per-host exceptions. Check the target
against the roster before connecting. Leave dormant hosts alone until they
return.

Run locally when already on the target. For remote work, check reachability
first with `ssh -o BatchMode=yes "blaise@$H" true`, where `$H` is the target's
Tailscale FQDN or the roster's tailnet IP. Use the roster's IP when DNS points
at a stale LAN address. If SSH fails, report the host as unreachable over SSH.
On a Mac with Remote Login off, it must be enabled locally. Use the same
BatchMode SSH path for the work, with a heredoc piped to `bash -s` for multiline
commands.

## Check the affected layer

- **Linux server:** `systemctl --user is-active t3code.service` and
  `journalctl --user -u t3code.service`. For a service-backed CLI, use the
  installed executable matching `activeVersion` in
  `~/.t3/runtime/service-state.json`. Unset `T3_SERVICE_LAUNCHER_CONTEXT` for
  your invocation if it was inherited from T3.
- **Mac server:** Check the running desktop app and its local HTTP listener.
  The expected port is 3773. If app and exposure disagree, consult the roster's
  Mac notes. Add `~/.local/bin` and `/opt/homebrew/bin` to the SSH command's
  `PATH` when needed.
- **Remote access:** Compare the local HTTP check with
  `https://<host>.tail2b35ba.ts.net/` from another reachable tailnet machine.
  Tailscale Serve, device pairing, and T3 Connect are separate. Preserve the
  host's existing Connect link. For a requested device pairing, use
  `t3 pair --tailscale` on Linux or the desktop pairing UI on macOS. Keep
  temporary pairing credentials out of logs and chat.
- **Provider setup:** Check the provider instance on the target. Follow the
  roster for its auth and proxy configuration. When onboarding or repairing
  a provider, confirm it can complete a short turn through T3. When diagnosing
  a provider feature, check whether the installed T3 version supports it.
- **Skill sync:** Check `claude-skills-sync.timer` and the user service journal
  on Linux, or `~/Library/Logs/claude-skills-sync.log` on macOS. New agent
  sessions load synced skills without restarting T3.

For fresh setup or to replace a missing component, see
[host setup](references/setup.md). Repair the affected component and verify it
through the same entry point that failed. Before an upgrade or restart, check
for active turns and follow the roster's backup and version guidance.
