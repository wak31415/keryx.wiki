# Restarting Jarvis

A `.py` change does not take effect until the process restarts — and the process is usually
the thing that just made the change. So restarting is a first-class operation rather than
an afterthought, and it reports back on itself.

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

## Nothing rings while you are already talking

A confirmation that lands during a call is spoken into that call if the call has proved
something — the PIN, or a call Jarvis placed to your own number; otherwise it waits for the line to clear before it calls, and a line that stays
busy is treated like a call that cannot be placed. If the call cannot be placed at all —
Twilio down, no `PUBLIC_HOST`, the phone channel not running — the summary goes out as a
text, but only with `SMS_ENABLED=true` (texting is off by default). If that fails, or
texting is off, the attempt is left on the record for `jarvis restart --status` to read
back. Every failure path lands somewhere a human can find it.

Nothing supervising the process means a restart refuses in one sentence: stopping would
leave nothing to start it again. That includes a `jarvis serve` you started in a terminal
on a machine where the service is installed too — "restart yourself" on a call to that
copy refuses rather than restart the installed one in its place. `jarvis doctor` says which
case you are in; [[Running as a Service]] has how the unit is found, and
[[Assumptions and Deployments]] what running without one costs.

## "Did it load the change" is answered from a stamp, not from `git`

The confirmation reads the running version out of `STATE_DIR/running-version`, stamped at
the top of `jarvis serve`, rather than asking `git describe` at the moment the restart is
requested. The checkout moves under a running process, and the normal order — edit, commit,
ask for the restart — puts the new commit on disk before the question is put, so a
request-time read would compare the new commit with itself and report that nothing loaded.
Process start is the only moment the checkout and the running code are the same thing.

"Back up" is also not the same as "working": the service's log files are marked by byte
offset before the restart and read back afterwards, so the confirmation can say what broke.
Those errors are spoken *before* the housekeeping.

## The failure it cannot see, and the watchdog for it

The one thing an ordinary restart cannot tell you is that the service never came back —
nothing of Jarvis's would be left running to notice, and silence reads exactly like success.
That case matters most when the restart is loading a change Jarvis just made to its own
code, because a change that will not import means there is no new process at all.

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

## A restart command that "fails" with -15

A **negative** exit code from the restart command is the restart working: `systemctl` is
inside the cgroup it tears down, so it is killed handing over and returns `-15`. It looks
like a bug and is not.

---

Held in the design spec, §3.3, at
`docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in the repository.
