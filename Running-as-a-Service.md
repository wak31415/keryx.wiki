# Running as a service

`uv run jarvis serve` in a terminal is fine for trying it out, and it is a supported mode
in its own right — but it dies with the terminal, it does not come back after a reboot, and
a restart refuses to work because nothing would start the process again.
For a number you actually phone, install it under the platform's service manager.

Both installers render a template from `ops/` into the user's own service directory. They
are idempotent: re-running one is how you pick up a change to the template.

Two things are taken from where you run the installer, so run it from the shell whose tools
the subagents should have:

- **`PATH`.** A service manager starts its units with a bare `PATH`, so the installer
  renders its own into them: subagents find what a terminal finds (nvm, Homebrew, conda,
  cargo, `~/.local/bin`…). **Re-run the installer after that changes.**
- **`DATA_DIR`**, read from `.env` the way the service reads it (`~/.jarvis` if unset). The
  units log to `DATA_DIR/logs/`, which is where `jarvis restart` reads them back from.
  **Re-run the installer after changing `DATA_DIR`.**

An install made before the installers did either of these has a fixed `PATH` and logs to
`~/.jarvis/logs/` whatever `DATA_DIR` says; re-running the installer brings it up to date.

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
`DATA_DIR/logs/{jarvis,cloudflared}.{out,err}.log` (and `journalctl --user -u jarvis`);
Jarvis's own log is `DATA_DIR/logs/jarvis.log` (10 MB × 5 rotated files).

The installer stops early if the named tunnel does not exist yet and prints the three
`cloudflared` commands that create it. `CLOUDFLARE_TUNNEL` names the tunnel (default
`jarvis`).

Linux serves the phone channel only. openWakeWord needs `tflite-runtime`, which has no
cp312 wheel, so there is no wake word to run and the unit passes `--no-wakeword`. A plain
`jarvis serve` on Linux does the same by itself: it says so in one line
(`the wake word needs macOS; serving the phone channel only`) and serves the phone channel
alone.

## macOS, launchd

```bash
scripts/install-launchd.sh              # render + load both agents
scripts/install-launchd.sh --uninstall  # unload + remove them
```

This renders `ops/launchd/dev.jarvis.agent.plist` (runs `uv run --project <repo> jarvis
serve`) and `ops/launchd/dev.jarvis.tunnel.plist` (`ngrok http --domain=<PUBLIC_HOST>
<PORT>`) into `~/Library/LaunchAgents/` and hands them to `launchctl bootstrap`. Both have
`RunAtLoad` and `KeepAlive`, so they start at login and restart if they die. launchd's own
stdout/stderr go to `DATA_DIR/logs/{jarvis,ngrok}.{out,err}.log`; Jarvis's own log is
`DATA_DIR/logs/jarvis.log` (10 MB × 5 rotated files). A Mac that only listens for the wake
word wants `serve --no-phone` and no tunnel agent at all.

The macOS tunnel agent runs **ngrok**, not cloudflared — a reserved ngrok domain needs no
DNS zone, which is the right trade for a laptop, while the always-on Linux host uses
cloudflared. The installer will not run without `ngrok` on `PATH`. Set it up once:

```bash
brew install ngrok
ngrok config add-authtoken <your-token>   # from the ngrok dashboard
```

then reserve a domain in the ngrok dashboard and put it in `.env` as `PUBLIC_HOST`.
`CLOUDFLARE_TUNNEL` is not used there, and `scripts/dev.sh` still runs cloudflared on
either platform. `jarvis doctor` accepts whichever tunnel binary it finds.

Set `SERVICE_UNIT` if you rename the agent label, which defaults to `dev.jarvis.agent`.
Installs made before
2026-09-02 used `com.william.jarvis` / `com.william.ngrok`; the installer boots those out
on sight, so re-running it or `--uninstall` cleans them up.

Grant the terminal (and, once installed, the launchd agent) **microphone** permission in
System Settings → Privacy & Security, or the wake word never hears anything.

## Which unit a restart talks to

`SERVICE_MANAGER` picks the manager (`auto`, `systemd`, `launchd`, `none`) and
`SERVICE_UNIT` names the unit or agent label (`jarvis.service` / `dev.jarvis.agent` by
default). `systemd` and `launchd` are taken at their word.

`auto` asks whether **this process actually runs as the unit**, not merely whether
`systemctl` or `launchctl` is on `PATH`: under systemd, its own cgroup names the unit
beneath the user manager; under launchd, `XPC_SERVICE_NAME` equals the label. A
`jarvis serve` you started in a terminal is not supervised, even on a machine where the
service is installed too, so asking *it* to restart itself ("restart yourself" on a call)
refuses — otherwise it would restart the installed copy in its place, or a unit that is
not there. `jarvis restart` and `jarvis doctor` run in a terminal and never inside the
unit, so for them the question is whether the unit is installed, and `jarvis restart`
restarts that one. Nothing to restart is the same as `none`, which is a supported mode
with one consequence, described in [[Assumptions and Deployments]].

## Related

- [[Restarting Jarvis]] — what happens when the unit is asked to restart, and why it
  phones you back.
- [[Troubleshooting]] — where the logs are and what the common failures look like.
