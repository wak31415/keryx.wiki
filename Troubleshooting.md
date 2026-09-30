# Troubleshooting

Start with:

```bash
uv run keryx doctor        # --json for machine-readable output
```

This checks the configuration location, migration status, OpenAI key, coding-agent
sign-ins, Twilio settings and signature validation, `PUBLIC_HOST`, tunnel software,
caller allowlist, PIN, service manager, and whether `DATA_DIR` is writable. It also checks
that secrets are readable only by you, stored outside a Git working tree, and absent from
`config.toml`. The `--fix` option only tightens secret-file permissions.

Additional checks cover your name, memory, `PROJECTS_ROOT`, Google integration, each of
the four plugins (`send_to_slack`, `check_email`, `check_billing`, `cluster_stats`: on, off,
or on but refused, and why), and any settings left in `config.toml` from before they were
plugins. For partially configured features, `doctor` identifies what is missing.

`✅` is fine, `○` is optional and not set up, `⚠️` narrows what Keryx can do, `❌` means it
will not work — and only `❌` makes the command exit non-zero. It is safe to run before
anything is configured, and it never prints a secret. `keryx setup` reads the same checks
to decide what to ask you.

## Where to look

| Thing | Where |
|---|---|
| Server log | `STATE_DIR/logs/keryx.log` (rotated, 10 MB × 5) |
| Service stdout/stderr | `STATE_DIR/logs/{keryx,cloudflared,ngrok}.{out,err}.log` |
| The restart watchdog | `STATE_DIR/logs/restart-watch.log` |
| Voice transcripts | `DATA_DIR/calls/<session_id>.log` |
| Subagent progress | `DATA_DIR/tasks/<id>.log` |
| Written reports | `DATA_DIR/tasks/<id>.md` |
| Task rows | `DATA_DIR/tasks.db` (or just `keryx tasks show <id>`) |
| Plugins and your own tools | `DATA_DIR/tools/` (or `keryx plugins` and `keryx tools`) |
| The last restart | `uv run keryx restart --status` |

`STATE_DIR` is `~/.local/state/keryx` and `DATA_DIR` `~/.local/share/keryx` unless you
set them; `keryx config path` prints every directory. See [[Data and Retention]].

On Linux, `journalctl --user -u keryx` has the unit's own view as well.

## Common cases

- **`keryx serve` refuses: "still holds Keryx's files from when it was Jarvis"** — the
  service was called Jarvis until 2026-09-29, and its files are still in `~/.config/jarvis`
  and its siblings. `uv run keryx migrate --dry-run` shows the move; without `--dry-run` it
  stops `jarvis.service`, moves everything, and starts `keryx.service` in its place. A
  `jarvis` command left over says the same. `JARVIS_HOME` set in your environment is
  refused too: rename it to `KERYX_HOME`.
- **The call connects but nobody speaks** — the media socket was rejected. Check the caller
  is in `ALLOWED_CALLERS` and that the webhook URL matches `PUBLIC_HOST` exactly.
- **Twilio shows 403** — signature validation failed; the tunnel host and the configured
  webhook URL disagree.
- **Tasks fail instantly** — the coding agent is not signed in (subscription login, token,
  or API key) or its SDK is not installed. `keryx auth status` and `keryx doctor` say
  which; `keryx auth login claude` (or `codex`) signs in.
- **A task with no project ran in `DATA_DIR/workspace`, not among your repositories** —
  `PROJECTS_ROOT` does not exist on this machine (the default is `~/projects`, and Keryx
  never creates it). Set it to where your code lives; `keryx doctor` says which it found.
- **A task under the service cannot find a tool that works in your terminal** (`npx`,
  `conda`, `cargo`…) — the service runs with the `PATH` of the shell you installed it from.
  Re-run `scripts/install-systemd.sh` or `scripts/install-launchd.sh` from a shell that has
  it. See [[Running as a Service]].
- **No text ever arrives** — texting is off by default. `keryx config set SMS_ENABLED true`
  if your Twilio account can send SMS to your number; calls are unaffected either way.
- **Keryx calls you "the owner", or talks as if it has never met you** — `OWNER_NAME` is
  blank, or there is no memory yet. `keryx setup`'s *About you* section sets both, or
  `keryx config set OWNER_NAME …` and `keryx memory seed`; see [[Command Line Reference]].
- **A project's brief never makes it into a call** — briefs are capped at 1,500 characters
  each and 6,000 in all, and a brief that would go past the total is left out whole. The log
  names it: `left N project brief(s) out of the prompt, past 6000 characters in all: …`.
  Shorten the briefs; configured projects in `PROJECTS` are taken first.
- **Slack, email, billing or cluster stats is never offered** — these four are plugins, and
  none is offered until you turn it on: `keryx setup` → Plugins, or
  `keryx plugins install NAME`. `keryx plugins` says which are on. Each call reads them
  afresh, so turning one on or editing its `.toml` needs no restart.
- **`keryx plugins` says a plugin is `refused`** — its files are there but the next call
  would not load it, and the line under it says why:
  - `no bot token and channel` (`send_to_slack`) — `keryx config set SLACK_BOT_TOKEN
    --stdin`, and `channel_id` in `send_to_slack.toml`, or an `mcp_server` whose config
    carries both.
  - `not signed in to Gmail` or `the claude CLI is not installed` (`check_email`) —
    `keryx auth login gmail`, or `uv sync --extra claude`.
  - `[clusters] in cluster_stats.toml names no host`, or `the guard … is not a file` —
    add a host (`keryx plugins hosts` lists the ones it could ask), or blank `guard` to
    use the built-in one.
  - `does not parse`, or a value that does not validate — fix the `.toml` by hand, or walk
    `keryx setup` → Plugins again, which rewrites it.
  - `writable by other users (chmod go-w)` or `owned by another user` — the file, or
    `DATA_DIR/tools` itself, could have been written by someone else, so it is refused
    unread. Make it yours and `chmod go-w` it.

  `keryx plugins install` exits 1 and says the same when what it just turned on is
  refused. A secret is never taken on its command line: it points you at
  `keryx config set KEY --stdin` or `keryx auth login gmail`.
- **`keryx plugins install` says `only the owner may install a plugin`** — it was run
  inside a Keryx task. Installing and removing plugins is for you at your own terminal.
- **Slack, billing or cluster stats stopped after an upgrade** — they were settings before
  they were plugins (`SLACK_CHANNEL_ID`, `BILLING_MONTHLY_BUDGET`, `CLUSTERS`, …), and
  nothing reads those now. `keryx doctor` names any still in `config.toml` under
  *retired settings*, and `keryx serve` logs them at startup. `keryx plugins install
  --from-settings` moves them into the plugins' files and turns on every one that was
  offered before.
- **`cluster_stats` says the login has expired** — it only asks over an ssh ControlMaster
  you already have open, and never opens a connection of its own. Log in to that host in a
  terminal to bring the master up; `keryx plugins hosts` shows whose master is up now.
- **A tool of your own is never offered** — `keryx tools` lists what `DATA_DIR/tools`
  holds and why a file is refused (it will not import, defines no tool, takes a built-in's
  name, or is writable by someone else), and exits 1 while anything is. A file whose name
  starts with `_` is skipped on purpose. See [[Custom Tools]].
- **A setting you changed has no effect** — `keryx config list` shows where each value
  comes from. The process environment (a unit's `Environment=`, say) wins over the store.
- **Work is refused on the phone** — you have not given the PIN on this call. Before it, a
  call can hear what Keryx knows but not act on it. See [[Security Model]].
- **A call opens without telling you what finished** — there is no PIN yet (nothing of
  yours is read out until one exists: set it in `keryx setup`, or key one in on the first
  call), or `BRIEFING_BEFORE_PIN` is off and the results follow once the PIN is in.
- **"PIN entry is locked for now", and then it hangs up** — wrong PINs across calls reached
  `PIN_FAILURE_LIMIT` (10 in 24 hours by default), and PIN entry is locked for
  `PIN_LOCKOUT_MINUTES` (an hour): the right PIN is refused too until then. If this was not
  you, someone is guessing — change the PIN in `keryx setup`. To clear the lock early, stop Keryx,
  delete `DATA_DIR/pin-failures.json`, and start it again. The log line to look for
  is `PIN entry is locked on every call until …`.
- **"Sorry, this line is busy"** — `MAX_PHONE_SESSIONS` calls (two by default) were already
  in progress, or had just been answered; a dropped call's session can take a few seconds
  to say goodbye. Wait a moment and call again.
- **`keryx serve` says `DEBUG_SKIP_TWILIO_VALIDATION is on while PUBLIC_HOST is set`** —
  that switch is for a machine nothing outside can reach, and it cannot be combined with a
  tunnel. Turn it off: `keryx config set DEBUG_SKIP_TWILIO_VALIDATION false`.
- **The approval bridge never rings** — look at `uv run keryx approvals` first. If a
  prompt you left waiting does not appear there as `raised`, Keryx decided it was not
  eligible, and the server log says why on a line starting `not escalating a … prompt:`.
  - `the approval hook that sent it does not say whether it trimmed the request` — the hook
    in `~/.claude/hooks/` is older than Keryx. Re-run `scripts/install-claude-hook.sh`.
  - `the hook had to trim it` — the command, or the content of the file write, is longer
    than 4096 characters. That is deliberate; it waits on screen.
  - `is not an option a keypad may approve`, `is not the name of a remote`,
    `the command is not on the shell allowlist`, `means something to the shell`,
    `cannot be said whole`, `it writes into .git` — all deliberate. See
    [[The Approval Bridge]] for what the policy allows and why.
- **Google tools fail in a task** — run `keryx auth login google-workspace` again; the
  stored credentials may have expired. That is only relevant with `GOOGLE_WORKSPACE_MCP` on
  — see [[Google Workspace MCP]].
- **Keryx cuts you off while you are thinking** — that is turn detection, not a fault.
  `VAD_EAGERNESS=low` is more patient than the `medium` default; `VAD_MODE=server` with
  `VAD_SILENCE_MS` goes back to a fixed timer you can tune directly.
- **"Restart yourself" refuses, or `keryx restart` says there is no installed service** —
  nothing supervises the process that was asked. A `keryx serve` started in a terminal
  cannot restart itself, even where the service is installed too; `keryx doctor` says
  which unit it found. See [[Running as a Service]].
- **A restart "failed" with exit code -15** — it did not. `systemctl` is inside the cgroup
  it tears down, so it is killed handing over. See [[Restarting Keryx]].
- **The service never came back and nothing said so** — `systemctl --user status keryx` and
  `STATE_DIR/logs/keryx.log`. `uv run keryx restart --status` says what the logs held at
  the time.

## Related

- [[Command Line Reference]] — every command, and which ones work while the server is down.
- [[Running as a Service]] — the units, and where each one writes.
