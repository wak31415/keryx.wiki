# Running as a service

`uv run jarvis serve` in a terminal is fine for trying it out, and it is a supported mode
in its own right — but it dies with the terminal, it does not come back after a reboot, and
`jarvis restart` refuses to work because nothing would start the process again. For a
number you actually phone, install it under the platform's service manager.

Both installers render a template from `ops/` into the user's own service directory. They
are idempotent: re-running one is how you pick up a change to the template.

## Linux, systemd

```bash
scripts/install-systemd.sh              # render + start both units
scripts/install-systemd.sh --uninstall  # stop + remove them
```

This renders `ops/systemd/jarvis.service` (runs `uv run --project <repo> jarvis serve
--no-wakeword`) and `ops/systemd/cloudflared.service` (the tunnel to `localhost:$PORT`)
into `~/.config/systemd/user/`, enables both, and turns on lingering with `loginctl
enable-linger` so they keep running with nobody logged in and come back after a reboot.
Both restart on failure. Unit stdout/stderr go to
`~/.jarvis/logs/{jarvis,cloudflared}.{out,err}.log` (and `journalctl --user -u jarvis`);
Jarvis's own log is `~/.jarvis/logs/jarvis.log` (10 MB × 5 rotated files).

The installer stops early if the named tunnel does not exist yet and prints the three
`cloudflared` commands that create it.

Linux serves the phone channel only. openWakeWord needs `tflite-runtime`, which has no
cp312 wheel, so there is no wake word to run and the unit passes `--no-wakeword`.

## macOS, launchd

```bash
scripts/install-launchd.sh              # render + load both agents
scripts/install-launchd.sh --uninstall  # unload + remove them
```

This renders `ops/launchd/dev.jarvis.agent.plist` (runs `uv run --project <repo> jarvis
serve`) and `ops/launchd/dev.jarvis.tunnel.plist` (a tunnel on `PUBLIC_HOST`) into
`~/Library/LaunchAgents/` and hands them to `launchctl bootstrap`. Both have `RunAtLoad`
and `KeepAlive`, so they start at login and restart if they die. launchd's own
stdout/stderr go to `~/.jarvis/logs/{jarvis,ngrok}.{out,err}.log`; Jarvis's own log is
`~/.jarvis/logs/jarvis.log` (10 MB × 5 rotated files). A Mac that only listens for the wake
word wants `serve --no-phone` and no tunnel agent at all.

The macOS tunnel agent runs **ngrok**, not cloudflared — a reserved ngrok domain needs no
DNS zone, which is the right trade for a laptop, while the always-on Linux host uses
cloudflared. Either is fine; `jarvis doctor` accepts whichever it finds. Set `SERVICE_UNIT`
if you rename the agent label, which defaults to `dev.jarvis.agent`. Installs made before
2026-09-02 used `com.william.jarvis` / `com.william.ngrok`; the installer boots those out
on sight, so re-running it or `--uninstall` cleans them up.

Grant the terminal (and, once installed, the launchd agent) **microphone** permission in
System Settings → Privacy & Security, or the wake word never hears anything.

## Which unit a restart talks to

`SERVICE_MANAGER` picks the manager (`auto`, `systemd`, `launchd`, `none`) and
`SERVICE_UNIT` names the unit or agent label. `auto` resolves by looking for `systemctl`
and `launchctl` on `PATH`, and resolves to `none` when it finds neither — which is a
supported mode with one consequence, described in [[Assumptions and Deployments]].

## Related

- [[Restarting Jarvis]] — what happens when the unit is asked to restart, and why it
  phones you back.
- [[Troubleshooting]] — where the logs are and what the common failures look like.
