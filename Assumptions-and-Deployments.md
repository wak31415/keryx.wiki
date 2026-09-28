# Assumptions and supported deployments

Jarvis was built for one person on one machine, and several things that look like
oversights are that decision showing through. None of them is hard to change; all of them
are worth knowing before you deploy it.

- **One owner.** There is no multi-user model anywhere: one `OWNER_NAME` (what the prompts
  call you; blank is "the owner"), one `ALLOWED_CALLERS` list, one PIN, one `~/.config/jarvis`, one
  memory, one Slack DM, one set of API keys. A second person who can call the number and
  knows the PIN is not a second user — they are you.
- **The subagents run as you**, with Claude's `bypassPermissions` or Codex's sandbox off. "Who can reach
  Jarvis" is "who can run commands on this machine". Do not put it on a host you share.
- **Quiet hours are the host's local time.** `APPROVAL_QUIET_HOURS` is compared against a
  naive `datetime.now()`, so `23:00-07:00` means eleven at night *where the machine is*. On
  a laptop or a box at home that is what you meant. On a VPS in another region it is not,
  and there is no timezone setting — set the host's `TZ` instead.
- **`SERVICE_MANAGER=none` is a real, supported mode**, and it is also what `auto` comes to
  when the process is not running as the installed unit — a `jarvis serve` you started in a
  terminal, for instance, even on a machine where the service is installed too. `auto` asks
  the process itself (its cgroup under systemd, `XPC_SERVICE_NAME` under launchd), not
  whether `systemctl` or `launchctl` happens to be on `PATH`. Everything works except
  restarting: the voice model's `restart_service` refuses, deliberately, because stopping
  the process would leave nothing to start it again, and `jarvis restart` refuses too when
  no unit is installed. The consequence worth knowing is that a subagent which changes
  Jarvis's own code then has no way to make the change take effect. `jarvis doctor` reports
  which manager it found, or that it found none.
- **`PROJECTS_ROOT` is `~/projects` unless you set it, and Jarvis never creates it.** Its
  subdirectories are the projects a task can be pointed at by name, and a task with no
  project starts there. When it is not a directory — a machine that keeps its code
  somewhere else — such a task starts in `DATA_DIR/workspace` instead, owner-only; so does a
  task whose project directory has gone since it was queued. `jarvis doctor` warns while the
  root does not exist.
- **`git` is optional decoration.** Version reporting (`git describe`) is how a restart
  confirmation says what was running before and after. Without `git` on `PATH`, or outside
  a checkout, that degrades to "unknown" and nothing else changes. `jarvis doctor` says so.
- **The phone is the only channel on `main`**, on macOS and Linux alike. Talking to Jarvis
  locally on a Mac is in development on
  [`feat/local-wakeword`](https://github.com/wak31415/jarvis-voice-agent/tree/feat/local-wakeword)
  and is not part of `main`.
- **The service sees the `PATH` of the shell you installed it from.** A service manager
  starts units with a bare `PATH`, so the installers render the installing shell's into
  them, with the directories Jarvis resolves, and log under `STATE_DIR`. Install from the
  shell whose tools the subagents should have, and re-run the installer after either
  changes. See [[Running as a Service]].
- **The phone channel needs a public hostname you control** — a Cloudflare-routed name for
  `cloudflared` (the Linux installer and `scripts/dev.sh`), or a reserved ngrok domain (the
  macOS installer). Twilio has to be able to reach the webhook, and the webhook URL has to
  match `PUBLIC_HOST` exactly or signature validation fails.
- **Jarvis does not text unless you turn it on.** `SMS_ENABLED` is `false` by default: many
  Twilio accounts have no SMS permission for their region, and every send would fail. With
  it off, a finished task reaches you by announcement, call-back or the digest at the top
  of your next call, and the written channel is Slack when you ask for it. The voice prompt
  follows the setting, so Jarvis never promises a text it cannot send: if you would rather
  not be called back, it says the answer will be at the top of your next call, and a
  restart that never comes back is reported by a call. Outbound *calls* are unaffected —
  the restart watchdog's alert is a call, and it is the last thing working when Jarvis
  itself is down.

## Related

- [[Security Model]] — what the single-owner assumption means for who can reach what.
- [[Running as a Service]] — the systemd and launchd units, and which one `SERVICE_MANAGER`
  is talking about.
