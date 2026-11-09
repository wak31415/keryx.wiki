For regular use, install Keryx as a background service. `keryx serve` is fine for local
testing, but it stops with the terminal and doesn't come back after a reboot. Without a
service manager, it also can't restart itself.

```bash
keryx service install     # write the units and start them
keryx service uninstall   # stop them and delete the units
```

`keryx setup` offers to run the install for you as its last section. It's safe to run
`keryx service install` again to apply changes. It runs `systemctl` or `launchctl` for
you and builds the units itself, so there are no scripts or templates to edit. The units
carry a line saying so: run the command again rather than editing them by hand.

The install takes two things from the shell you run it in, so run it from the shell whose
tools the tasks should have:

- **`PATH`.** A service manager starts its units with a bare `PATH`, so the install writes
  its own `PATH` into them. Tasks then find what a terminal finds (nvm, Homebrew, conda,
  cargo, `~/.local/bin`…). **Run `keryx service install` again after your `PATH`
  changes.**
- **Where things are.** The install resolves the directories itself, the same way
  `keryx config path` does, so it sees them exactly as the service will. It writes
  `KERYX_HOME` and the four `XDG_*_HOME` variables into the units. The units log to
  `STATE_DIR/logs/` (`~/.local/state/keryx/logs/` by default), where `keryx restart`
  reads them back. **Run `keryx service install` again after you move any of those
  directories.**

`CLAUDE_CONFIG_DIR` isn't one of them. Keryx honors it wherever it reads the Claude CLI's
files: the stored login, `CLAUDE.md`, the skills, and the Slack MCP server's config. But
the units don't include it, so the service and its tasks use `~/.claude` unless the
service's own environment sets it.

What the unit runs depends on how you installed Keryx. An installed copy runs
`<python> -m keryx serve`, with the Python that installed it. That keeps working after
`keryx upgrade` and needs nothing on `PATH`. A clone runs
`uv run --project <clone> keryx serve`, so a pull that changed the dependencies is synced
on the next restart. A clone needs `uv` on `PATH` for this.

The install stops early, before it writes any unit, if:

- `PUBLIC_HOST` isn't set. Run `keryx setup`, or `keryx config set PUBLIC_HOST <host>`;
- the platform is neither Linux nor macOS.

It ends by printing the two Twilio webhook addresses to point your number at.
`keryx service uninstall` stops and removes the units. It leaves the logs and everything
else Keryx keeps.

## Linux: systemd

This writes two units into `~/.config/systemd/user/`:

- `keryx.service`, which runs Keryx as described above;
- `cloudflared.service`, the tunnel to `localhost:$PORT`.

It enables both, and turns on lingering with `loginctl enable-linger`, so they keep
running when nobody is logged in and come back after a reboot. If lingering can't be
turned on, it prints the `sudo loginctl enable-linger` command to run. Both units use
`Restart=always`. The units' stdout and stderr go to
`STATE_DIR/logs/{keryx,cloudflared}.{out,err}.log`, not to the journal, which only has
systemd's own start and stop lines. Keryx's own log is `STATE_DIR/logs/keryx.log`
(10 MB × 5 rotated files).

The install also stops early if `cloudflared` isn't on `PATH`, or if the named tunnel
doesn't exist yet. For the missing tunnel it prints the three `cloudflared` commands that
create it. `CLOUDFLARE_TUNNEL` names the tunnel (default `keryx`).

## macOS: launchd

This writes two agents into `~/Library/LaunchAgents/` and hands them to
`launchctl bootstrap`:

- `dev.keryx.agent.plist`, which runs Keryx as described above;
- `dev.keryx.tunnel.plist`, which runs `ngrok http --domain=<PUBLIC_HOST> <PORT>`.

Both have `RunAtLoad` and `KeepAlive`, so they start at login and restart if they die.
launchd's own stdout and stderr go to `STATE_DIR/logs/{keryx,ngrok}.{out,err}.log`.
Keryx's own log is `STATE_DIR/logs/keryx.log` (10 MB × 5 rotated files).

On macOS the tunnel uses **ngrok**, where Linux uses cloudflared. A reserved ngrok domain
doesn't need a DNS zone, which makes setup simpler on a laptop. The install stops early
if `ngrok` isn't on `PATH`. To set it up once:

1. Install ngrok and add your token from the ngrok dashboard:

   ```bash
   brew install ngrok
   ngrok config add-authtoken <your-token>
   ```

2. Reserve a domain in the ngrok dashboard.
3. Set it with `keryx config set PUBLIC_HOST <that-domain>`, or in the phone
   section of `keryx setup`.

`CLOUDFLARE_TUNNEL` isn't used on macOS. In a clone, `scripts/dev.sh` still runs
cloudflared on either platform. `keryx doctor` accepts whichever tunnel program it finds.

If you rename the agent label, set `SERVICE_UNIT`. It defaults to `dev.keryx.agent`.

## Which unit a restart talks to

`SERVICE_MANAGER` picks the service manager: `auto`, `systemd`, `launchd`, or `none`.
`SERVICE_UNIT` names the unit or agent label (by default `keryx.service` or
`dev.keryx.agent`). If you set `systemd` or `launchd`, Keryx uses it as given.

With `auto`, Keryx checks whether **this process actually runs as the unit**, not just
whether `systemctl` or `launchctl` is on `PATH`. Under systemd, it checks the process's
own cgroup. Under launchd, it checks whether `XPC_SERVICE_NAME` equals the label.

A `keryx serve` you started in a terminal isn't supervised, even on a machine where the
service is installed too. So if you ask it on a call to restart itself, it refuses.
Otherwise it would restart the installed copy in its place, or a unit that isn't there.

`keryx restart` and `keryx doctor` always run in a terminal, never inside the unit. For
them, the question is whether the unit is installed, and `keryx restart` restarts that
unit. If there's nothing to restart, that's the same as `none`. That's a supported mode
with one consequence, described in [[Assumptions and Deployments]].

## Related

- [[Restarting Keryx]] — what happens when the unit is asked to restart, and why Keryx
  phones you back.
- [[Troubleshooting]] — where the logs are, and what the common failures look like.
