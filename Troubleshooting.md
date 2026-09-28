# Troubleshooting

Start with:

```bash
uv run jarvis doctor        # --json for machine-readable output
```

It checks where the configuration lives (and whether an older install awaits `jarvis migrate`),
the OpenAI key, each enabled coding agent and its sign-in, the Twilio settings, that Twilio
signatures are validated, `PUBLIC_HOST`, a tunnel binary (`cloudflared` or `ngrok`), the
caller allowlist, the PIN and where it came from, which service unit supervises Jarvis (see
[[Assumptions and Deployments]]), and that `DATA_DIR` is writable. The security checks look
at where secrets live: that they are readable by you alone (`--fix` tightens them and does
nothing else), outside a git work tree, not written into `config.toml` by hand, and that no
protected setting has been unlocked. The rest are about what Jarvis knows and offers: your
name, the memory, `PROJECTS_ROOT`, Google, `check_email`, `cluster_stats` and
`send_to_slack` — and, when one is half-configured, which half is missing.

`✅` is fine, `○` is optional and not set up, `⚠️` narrows what Jarvis can do, `❌` means it
will not work — and only `❌` makes the command exit non-zero. It is safe to run before
anything is configured, and it never prints a secret. `jarvis setup` reads the same checks
to decide what to ask you.

## Where to look

| Thing | Where |
|---|---|
| Server log | `STATE_DIR/logs/jarvis.log` (rotated, 10 MB × 5) |
| Service stdout/stderr | `STATE_DIR/logs/{jarvis,cloudflared,ngrok}.{out,err}.log` |
| The restart watchdog | `STATE_DIR/logs/restart-watch.log` |
| Voice transcripts | `DATA_DIR/calls/<session_id>.log` |
| Subagent progress | `DATA_DIR/tasks/<id>.log` |
| Written reports | `DATA_DIR/tasks/<id>.md` |
| Task rows | `DATA_DIR/tasks.db` (or just `jarvis tasks show <id>`) |
| The last restart | `uv run jarvis restart --status` |

`STATE_DIR` is `~/.local/state/jarvis` and `DATA_DIR` `~/.local/share/jarvis` unless you
set them; `jarvis config path` prints every directory. See [[Data and Retention]].

On Linux, `journalctl --user -u jarvis` has the unit's own view as well.

## Common cases

- **The call connects but nobody speaks** — the media socket was rejected. Check the caller
  is in `ALLOWED_CALLERS` and that the webhook URL matches `PUBLIC_HOST` exactly.
- **Twilio shows 403** — signature validation failed; the tunnel host and the configured
  webhook URL disagree.
- **Tasks fail instantly** — the coding agent is not signed in (subscription login, token,
  or API key) or its SDK is not installed. `jarvis auth status` and `jarvis doctor` say
  which; `jarvis auth login claude` (or `codex`) signs in.
- **A task with no project ran in `DATA_DIR/workspace`, not among your repositories** —
  `PROJECTS_ROOT` does not exist on this machine (the default is `~/projects`, and Jarvis
  never creates it). Set it to where your code lives; `jarvis doctor` says which it found.
- **A task under the service cannot find a tool that works in your terminal** (`npx`,
  `conda`, `cargo`…) — the service runs with the `PATH` of the shell you installed it from.
  Re-run `scripts/install-systemd.sh` or `scripts/install-launchd.sh` from a shell that has
  it. See [[Running as a Service]].
- **No text ever arrives** — texting is off by default. `jarvis config set SMS_ENABLED true`
  if your Twilio account can send SMS to your number; calls are unaffected either way.
- **Jarvis calls you "the owner", or talks as if it has never met you** — `OWNER_NAME` is
  blank, or there is no memory yet. `jarvis setup`'s *About you* section sets both, or
  `jarvis config set OWNER_NAME …` and `jarvis memory seed`; see [[Command Line Reference]].
- **A project's brief never makes it into a call** — briefs are capped at 1,500 characters
  each and 6,000 in all, and a brief that would go past the total is left out whole. The log
  names it: `left N project brief(s) out of the prompt, past 6000 characters in all: …`.
  Shorten the briefs; configured projects in `PROJECTS` are taken first.
- **`cluster_stats` or `send_to_slack` is never offered** — neither exists until it is
  configured. `jarvis doctor` says which setting is missing: `CLUSTERS` and
  `CLUSTER_SSH_GUARD` (with the guard on disk) for one, `SLACK_BOT_TOKEN` and
  `SLACK_CHANNEL_ID`, or a `SLACK_MCP_SERVER` whose own config carries them, for the other.
  Settings are read at startup, so restart after changing them.
- **`jarvis serve` refuses: `~/.jarvis still holds Jarvis's files`, or a `.env` "is
  configuration Jarvis no longer reads"** — an install from before the XDG layout. Run
  `uv run jarvis migrate --dry-run` to see the plan, then `uv run jarvis migrate` once.
- **A setting you changed has no effect** — `jarvis config list` shows where each value
  comes from. The process environment (a unit's `Environment=`, say) wins over the store.
- **Work is refused on the phone** — you have not given the PIN on this call. Before it, a
  call can hear what Jarvis knows but not act on it. See [[Security Model]].
- **A call opens without telling you what finished** — there is no PIN yet (nothing of
  yours is read out until one exists: set it in `jarvis setup`, or key one in on the first
  call), or `BRIEFING_BEFORE_PIN` is off and the results follow once the PIN is in.
- **"PIN entry is locked for now", and then it hangs up** — wrong PINs across calls reached
  `PIN_FAILURE_LIMIT` (10 in 24 hours by default), and PIN entry is locked for
  `PIN_LOCKOUT_MINUTES` (an hour): the right PIN is refused too until then. If this was not
  you, someone is guessing — change the PIN in `jarvis setup`. To clear the lock early, stop Jarvis,
  delete `DATA_DIR/pin-failures.json`, and start it again. The log line to look for
  is `PIN entry is locked on every call until …`.
- **"Sorry, this line is busy"** — `MAX_PHONE_SESSIONS` calls (two by default) were already
  in progress, or had just been answered; a dropped call's session can take a few seconds
  to say goodbye. Wait a moment and call again.
- **`jarvis serve` says `DEBUG_SKIP_TWILIO_VALIDATION is on while PUBLIC_HOST is set`** —
  that switch is for a machine nothing outside can reach, and it cannot be combined with a
  tunnel. Turn it off: `jarvis config set DEBUG_SKIP_TWILIO_VALIDATION false`.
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
- **Google tools fail in a task** — run `jarvis auth login google-workspace` again; the
  stored credentials may have expired. That is only relevant with `GOOGLE_WORKSPACE_MCP` on
  — see [[Google Workspace MCP]].
- **Jarvis cuts you off while you are thinking** — that is turn detection, not a fault.
  `VAD_EAGERNESS=low` is more patient than the `medium` default; `VAD_MODE=server` with
  `VAD_SILENCE_MS` goes back to a fixed timer you can tune directly.
- **"Restart yourself" refuses, or `jarvis restart` says there is no installed service** —
  nothing supervises the process that was asked. A `jarvis serve` started in a terminal
  cannot restart itself, even where the service is installed too; `jarvis doctor` says
  which unit it found. See [[Running as a Service]].
- **A restart "failed" with exit code -15** — it did not. `systemctl` is inside the cgroup
  it tears down, so it is killed handing over. See [[Restarting Jarvis]].
- **The service never came back and nothing said so** — `systemctl --user status jarvis` and
  `STATE_DIR/logs/jarvis.log`. `uv run jarvis restart --status` says what the logs held at
  the time.

## Related

- [[Command Line Reference]] — every command, and which ones work while the server is down.
- [[Running as a Service]] — the units, and where each one writes.
