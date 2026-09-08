# Assumptions and supported deployments

Jarvis was built for one person on one machine, and several things that look like
oversights are that decision showing through. None of them is hard to change; all of them
are worth knowing before you deploy it.

- **One owner.** There is no multi-user model anywhere: one `ALLOWED_CALLERS` list, one
  PIN, one `~/.jarvis`, one Slack DM, one set of API keys. A second person who can call the
  number and knows the PIN is not a second user — they are you.
- **The subagents run as you**, with `permission_mode="bypassPermissions"`. "Who can reach
  Jarvis" is "who can run commands on this machine". Do not put it on a host you share.
- **Quiet hours are the host's local time.** `APPROVAL_QUIET_HOURS` is compared against a
  naive `datetime.now()`, so `23:00-07:00` means eleven at night *where the machine is*. On
  a laptop or a box at home that is what you meant. On a VPS in another region it is not,
  and there is no timezone setting — set the host's `TZ` instead.
- **`SERVICE_MANAGER=none` is a real, supported mode**, and it is also what `auto` resolves
  to when neither `systemctl` nor `launchctl` is on `PATH` — a `jarvis serve` you started
  in a terminal, for instance. Everything works except restarting: `jarvis restart` and the
  voice model's `restart_service` both refuse, deliberately, because stopping the process
  would leave nothing to start it again. The consequence worth knowing is that a subagent
  which changes Jarvis's own code then has no way to make the change take effect.
  `jarvis doctor` reports which manager it found, or that it found none.
- **`git` is optional decoration.** Version reporting (`git describe`) is how a restart
  confirmation says what was running before and after. Without `git` on `PATH`, or outside
  a checkout, that degrades to "unknown" and nothing else changes. `jarvis doctor` says so.
- **Linux runs the phone channel only.** openWakeWord needs `tflite-runtime`, which has no
  cp312 wheel, so a Linux host serves with `--no-wakeword`. macOS runs both.
- **The phone channel needs a public hostname you control** — a Cloudflare-routed name for
  `cloudflared`, or a reserved ngrok domain. Twilio has to be able to reach the webhook, and
  the webhook URL has to match `PUBLIC_HOST` exactly or signature validation fails.

## Related

- [[Security Model]] — what the single-owner assumption means for who can reach what.
- [[Running as a Service]] — the systemd and launchd units, and which one `SERVICE_MANAGER`
  is talking about.
