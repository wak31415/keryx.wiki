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
- **Work is refused on the phone** — no PIN configured, or you have not entered it yet. With
  no `JARVIS_PIN` set, every dispatch from the phone is refused by design; see
  [[Security Model]].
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
