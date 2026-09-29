# Assumptions and supported deployments

Jarvis is designed for one person on one machine. Review these limitations before choosing
where and how to run it.

- **One owner.** There is no multi-user model anywhere: one `OWNER_NAME` (what the prompts
  call you; blank is "the owner"), one `ALLOWED_CALLERS` list, one PIN, one `~/.config/jarvis`, one
  memory, one Slack DM, one set of API keys. A second person who can call the number and
  knows the PIN is not a second user — they are you.
- **The subagents run as you**, with Claude's `bypassPermissions` or Codex's sandbox off. "Who can reach
  Jarvis" is "who can run commands on this machine". Do not put it on a host you share.
- **Quiet hours are the host's local time.** `APPROVAL_QUIET_HOURS` is compared against a
  naive `datetime.now()`, so `23:00-07:00` uses the machine's local time. If the host is
  in another region, set its `TZ`; Jarvis has no separate timezone setting.
- **`SERVICE_MANAGER=none` is a real, supported mode**, and it is also what `auto` comes to
  when the process is not running as the installed unit — a `jarvis serve` you started in a
  terminal, for instance, even on a machine where the service is installed too. `auto` asks
  the process itself (its cgroup under systemd, `XPC_SERVICE_NAME` under launchd), not
  whether `systemctl` or `launchctl` happens to be on `PATH`. Everything works except
  restarting: the voice model's `restart_service` refuses, deliberately, because stopping
  the process would leave nothing to start it again, and `jarvis restart` refuses too when
  no unit is installed. In this mode, a subagent that changes Jarvis's code cannot activate
  the change by restarting the service. `jarvis doctor` reports
  which manager it found, or that it found none.
- **`PROJECTS_ROOT` is `~/projects` unless you set it, and Jarvis never creates it.** Its
  subdirectories are the projects a task can be pointed at by name, and a task with no
  project starts there. When it is not a directory — a machine that keeps its code
  somewhere else — such a task starts in `DATA_DIR/workspace` instead, owner-only; so does a
  task whose project directory has gone since it was queued. `jarvis doctor` warns while the
  root does not exist.
- **`git` is optional.** Version reporting (`git describe`) is how a restart
  confirmation says what was running before and after. Without `git` on `PATH`, or outside
  a checkout, the version appears as "unknown"; other features continue to work.
- **The phone is the only channel on `main`**, on macOS and Linux alike. Talking to Jarvis
  locally on a Mac is in development on
  [`feat/local-wakeword`](https://github.com/wak31415/jarvis-voice-agent/tree/feat/local-wakeword)
  and is not part of `main`.
- **The service sees the `PATH` of the shell you installed it from.** A service manager
  starts units with a bare `PATH`, so the installers render the installing shell's into
  them, with the directories Jarvis resolves, and log under `STATE_DIR`. Install from the
  shell whose tools the subagents should have, and re-run the installer after either
  changes. See [[Running as a Service]].
- **The optional voice tools are yours to turn on.** Slack, email answers, billing and
  cluster stats are plugins, off until you install them (`jarvis setup` → Plugins, or
  `jarvis plugins install NAME`), and they live with your own tools in `DATA_DIR/tools`,
  outside the repository. Everything there runs inside the service, as you. `cluster_stats`
  assumes you log in to each cluster through an ssh ControlMaster, and asks only while that
  login is open. See [[Custom Tools]].
- **The phone channel needs a public hostname you control** — a Cloudflare-routed name for
  `cloudflared` (the Linux installer and `scripts/dev.sh`), or a reserved ngrok domain (the
  macOS installer). Twilio has to be able to reach the webhook, and the webhook URL has to
  match `PUBLIC_HOST` exactly or signature validation fails.
- **Jarvis does not text unless you turn it on.** `SMS_ENABLED` is `false` by default: many
  Twilio accounts have no SMS permission for their region, and every send would fail. With
  it off, a finished task reaches you by announcement, call-back or the digest at the top
  of your next call. Slack, if you turned the `send_to_slack` plugin on, is there when you
  ask for it. Jarvis adjusts its responses
  to this setting: if you decline a call-back, it tells you the answer will be included in
  your next call. Outbound calls are unaffected, including alerts from the restart
  watchdog.

## Related

- [[Security Model]] — what the single-owner assumption means for who can reach what.
- [[Running as a Service]] — the systemd and launchd units, and which one `SERVICE_MANAGER`
  is talking about.
