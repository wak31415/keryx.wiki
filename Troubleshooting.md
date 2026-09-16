# Troubleshooting

Start with:

```bash
uv run jarvis doctor        # add --no-mic on a machine with no microphone
```

It checks `.env`, both API keys, the `claude` CLI (bundled or on `PATH`), Twilio settings,
`PUBLIC_HOST`, a tunnel binary (`cloudflared` or `ngrok`), the caller allowlist, the PIN,
the wake-word model, the microphone, that `~/.jarvis` is writable and readable by nobody
else, which service manager it found (see [[Assumptions and Deployments]]), and whether
Google credentials exist. `✅` is fine, `⚠️` narrows what Jarvis can do (no mic, no PIN, no
Google, no `claude` CLI), `❌` means it will not work — and only `❌` makes the command exit
non-zero. It is safe to run before anything is configured; that is what it is for, and it
never prints a secret.

## Where to look

| Thing | Where |
|---|---|
| Server log | `~/.jarvis/logs/jarvis.log` (rotated, 10 MB × 5) |
| Service stdout/stderr | `~/.jarvis/logs/{jarvis,cloudflared,ngrok}.{out,err}.log` |
| Voice transcripts | `~/.jarvis/calls/<session_id>.log` |
| Subagent progress | `~/.jarvis/tasks/<id>.log` |
| Written reports | `~/.jarvis/tasks/<id>.md` |
| Task rows | `~/.jarvis/tasks.db` (or just `jarvis tasks show <id>`) |
| The last restart | `uv run jarvis restart --status` |

On Linux, `journalctl --user -u jarvis` has the unit's own view as well.

## Common cases

- **The call connects but nobody speaks** — the media socket was rejected. Check the caller
  is in `ALLOWED_CALLERS` and that the webhook URL matches `PUBLIC_HOST` exactly.
- **Twilio shows 403** — signature validation failed; the tunnel host and the configured
  webhook URL disagree.
- **"hey jarvis" does nothing** — run `jarvis download-models`, check microphone permission,
  and try lowering `WAKEWORD_THRESHOLD`. On Linux there is no wake word at all: openwakeword
  is not installable there, and `doctor` says so.
- **Tasks fail instantly** — no subagent auth (subscription login, token, or API key) or the
  `claude` CLI is missing (`jarvis doctor` says so).
- **Work is refused on the phone** — no PIN configured, or you have not entered it yet.
  Before the PIN the only tools a phone call reaches are `check_billing`, `cluster_stats`
  and `web_search` (plus giving the PIN and hanging up); with no `JARVIS_PIN` set, the rest
  stay refused for the whole call, by design. See [[Security Model]].
- **A call opens without telling you what finished** — that is the PIN, not a lost result.
  What Jarvis remembers and the results you have not heard reach a phone call only once
  the PIN is accepted; key it in at the top of the call and they follow.
- **"PIN entry is locked for now", and then it hangs up** — wrong PINs across calls reached
  `PIN_FAILURE_LIMIT` (10 in 24 hours by default), and PIN entry is locked for
  `PIN_LOCKOUT_MINUTES` (an hour): the right PIN is refused too until then. If this was not
  you, someone is guessing — change `JARVIS_PIN`. To clear the lock early, stop Jarvis,
  delete `pin-failures.json` from `DATA_DIR`, and start it again. The log line to look for
  is `PIN entry is locked on every call until …`.
- **"Sorry, this line is busy"** — `MAX_PHONE_SESSIONS` calls (two by default) were already
  in progress, or had just been answered; a dropped call's session can take a few seconds
  to say goodbye. Wait a moment and call again.
- **`jarvis serve` says `DEBUG_SKIP_TWILIO_VALIDATION is on while PUBLIC_HOST is set`** —
  that switch is for a machine nothing outside can reach, and it cannot be combined with a
  tunnel. Turn it off, or run `serve --no-phone`.
- **The approval bridge never rings** — look at `uv run jarvis approvals` first. If a
  prompt you left waiting does not appear there as `raised`, Jarvis decided it was not
  eligible, and the server log says why on a line starting `not escalating a … prompt:`.
  - `the approval hook that sent it does not say whether it trimmed the request` — the hook
    in `~/.claude/hooks/` is older than Jarvis. Re-run `scripts/install-claude-hook.sh`.
  - `the hook had to trim it` — the command, or the content of the file write, is longer
    than 4096 characters. That is deliberate; it waits on screen.
  - `is not an option a keypad may approve`, `is not the name of a remote`,
    `the command is not on the shell allowlist`, `means something to the shell`,
    `cannot be said whole`, `it writes into .git` — all deliberate. See
    [[The Approval Bridge]] for what the policy allows and why.
- **Google tools fail in a task** — run `jarvis setup-google` again; the stored credentials
  may have expired. That is only relevant with `GOOGLE_WORKSPACE_MCP=true` — see
  [[Google Workspace MCP]].
- **Jarvis cuts you off while you are thinking** — that is turn detection, not a fault.
  `VAD_EAGERNESS=low` is more patient than the `medium` default; `VAD_MODE=server` with
  `VAD_SILENCE_MS` goes back to a fixed timer you can tune directly.
- **A restart "failed" with exit code -15** — it did not. `systemctl` is inside the cgroup
  it tears down, so it is killed handing over. See [[Restarting Jarvis]].
- **The service never came back and nothing said so** — `systemctl --user status jarvis` and
  `~/.jarvis/logs/jarvis.log`. `uv run jarvis restart --status` says what the logs held at
  the time.

## Related

- [[Command Line Reference]] — every command, and which ones work while the server is down.
- [[Running as a Service]] — the units, and where each one writes.
