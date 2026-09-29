# Restarting Jarvis

Changes to Python files do not take effect until Jarvis restarts. Because Jarvis may have
made the change itself, the restart flow includes status reporting and recovery checks.

```bash
uv run jarvis restart --reason "picked up new code"
uv run jarvis restart --status     # how the last one went
```

This asks the service manager (systemd on Linux, launchd on macOS — `SERVICE_MANAGER`
overrides the guess) to restart the installed unit, and **Jarvis phones you back by itself
once it is up again**, with a one-line status: how long it was down, the version before and
after, which channels are listening, and how many tasks the restart interrupted. You can
also just ask it on the phone — "restart yourself" — and the voice model's
`restart_service` does the same thing; that restart waits until you have hung up, because a
restart drops every call in progress.

## Flags

| Flag | What it does |
|---|---|
| `--reason "…"` | a few words; you hear them back on the call |
| `--status` | print how the last restart went, and exit |
| `--force` | restart even while a call is in progress |
| `--no-callback` | restart quietly, with no call afterwards |

## Notifications during a call

If a restart finishes during a call that is yours — the PIN given, or a call Jarvis placed
to your number — Jarvis speaks the confirmation in that call. Otherwise, it waits for the
line to become available before calling. A line that remains busy is treated as a failed
call. If Jarvis cannot place the call because Twilio is unavailable, `PUBLIC_HOST` is
unset, or the phone channel is down, it sends the summary by text when `SMS_ENABLED=true`.
If texting is disabled or also fails, the result remains available through
`jarvis restart --status`.

## When the restart itself does not go through

If the restart command fails, or nothing has happened 20 seconds after it, the old process
is still running and says so: into a call that is yours if there is one, else by text when
`SMS_ENABLED=true`. With texting off or failing, and no call in progress, it **rings you
with a plain spoken alert** — the headline only, that the restart did not go through and
the old version is still running. It never rings while a call is live. `jarvis restart
--status` has the detail.

Nothing supervising the process means a restart refuses in one sentence: stopping would
leave nothing to start it again. That includes a `jarvis serve` you started in a terminal
on a machine where the service is installed too — "restart yourself" on a call to that
copy refuses rather than restart the installed one in its place. `jarvis doctor` says which
case you are in; [[Running as a Service]] has how the unit is found, and
[[Assumptions and Deployments]] what running without one costs.

## How Jarvis verifies the new version

The confirmation reads the running version out of `STATE_DIR/running-version`, stamped at
the top of `jarvis serve`, rather than asking `git describe` at the moment the restart is
requested. The checkout moves under a running process, and the normal order — edit, commit,
ask for the restart — puts the new commit on disk before the question is put, so a
request-time read would compare the new commit with itself and report that nothing loaded.
Process start is the only moment the checkout and the running code are the same thing.

Jarvis also checks whether the service is working, not just running. It records the current
positions in the service logs before restarting, then reads new entries afterward and
reports any errors before the general status information.

## Restart watchdog

Jarvis cannot report a restart failure if the service never starts again. This is
especially important after a code change that introduces an import or startup error.

So a restart arms `jarvis restart-watch` in a transient `systemd-run --user` unit (a new
session under launchd) just before handing over — outside the cgroup that is about to be torn down — and it acts only on
the case neither other half can see: a restart record still `pending` at the deadline. It
rings with a plain spoken alert, never a media stream, because the media stream is served
by the process that is not running — and with `SMS_ENABLED=true` it texts the detail first.
The call is what still works with texting off, and it is what Jarvis tells you to expect
when you ask for the restart: a text with texting on, a call with it off.

Beyond that, `Restart=always` / `KeepAlive` is what brings the service back. If the call
never comes, `systemctl --user status jarvis` and `STATE_DIR/logs/jarvis.log`
(`~/.local/state/jarvis/logs/` by default) are the place to look.

## Exit code -15

An exit code of `-15` can indicate a successful restart. `systemctl` runs inside the
cgroup being replaced, so the handoff terminates it with that code.

---

See the repository's `CLAUDE.md` section *Restarts are three halves*.
