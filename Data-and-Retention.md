## Where Keryx keeps its files

Keryx follows the XDG directory layout on both Linux and macOS. It honors each
`XDG_*_HOME` you set, but ignores one that's empty or a relative path. To see where each
directory is on your machine, run `keryx config path`.

| Directory | What's in it |
|---|---|
| `~/.config/keryx` (`KERYX_HOME`) | `config.toml`, `secrets.toml`, the PIN, and the Google client file |
| `~/.local/share/keryx` (`DATA_DIR`) | tasks and their reports, call transcripts, the memory, sign-in tokens, and the plugins and your own tools (`tools/`) |
| `~/.local/state/keryx` (`STATE_DIR`) | logs, the restart record, and the approval bridge's socket |
| `~/.cache/keryx` (`CACHE_DIR`) | files that can be downloaded again |

Only you can read these directories. Directories use mode **0700** and files use
**0600**, and `keryx doctor` checks both. `~/.config/keryx` holds `secrets.toml` and the
PIN, so keep it out of any dotfiles repository. Data isn't encrypted at rest, and by
default nothing is deleted automatically.

## What is stored

| Path | What is in it |
|---|---|
| `KERYX_HOME/config.toml`, `secrets.toml` | your settings, and every key and token |
| `KERYX_HOME/pin` | the phone PIN, written once — see [[Security Model]] |
| `KERYX_HOME/google_client_secret.json` | your Google OAuth client, if you connected Google |
| `DATA_DIR/calls/<session_id>.log` | the full transcript of a call — every line you said and every line the assistant said, with a spoken PIN written as `[PIN]`; its first line says whether the call began authorized, and a `--- authorized` line marks the PIN being accepted part-way |
| `DATA_DIR/tasks.db` | every task: what you asked for, its status, and the spoken summary that came back |
| `DATA_DIR/tasks/<id>.log`, `.md` | a subagent's progress, tool by tool, and the written report it produced |
| `DATA_DIR/workspace/` | where a task with no project runs when `PROJECTS_ROOT` does not exist, and whatever it leaves there |
| `DATA_DIR/memory.md` | what Keryx carries between calls: a first draft from `keryx memory seed` or `keryx setup`, if you wrote one, then rewritten after each call that gave the PIN |
| `DATA_DIR/projects/<name>.md` | project summaries `keryx setup` drafted and you accepted, for repositories with no `.keryx-brief.md` of their own |
| `DATA_DIR/tools/` | the plugins you turned on — each a one-line `<name>.py` and its settings in `<name>.toml`, or `<name>.toml.off` once `keryx plugins remove` has turned it off — and your own voice tools (see [[Custom Tools]]). No secret is kept here: a plugin's token or admin key stays in `secrets.toml`, and the Gmail sign-in in its own file |
| `DATA_DIR/gmail_token.json`, `google/` | the read-only Gmail sign-in, and the agents' Google sign-in |
| `DATA_DIR/codex/` | Codex's own login, when it signs in with `CODEX_API_KEY` |
| `DATA_DIR/pin-failures.json` | wrong PINs across calls, and the lock they set — see [[Security Model]] |
| `DATA_DIR/report_secret` | the HMAC key for `/reports/{id}` links, if `REPORT_SECRET` is unset |
| `STATE_DIR/logs/*.log` | the server log, the service manager's stdout/stderr, and the restart watchdog's output |
| `STATE_DIR/restart.json`, `running-version` | restart bookkeeping |
| `STATE_DIR/approvals.sock`, `approvals/` | the approval bridge's socket, and its pending marker, kill switch and audit log |

**A PIN is never written down.** Keyed digits are never written anywhere: not to the log,
not to the transcript, and not into the model's context. A PIN you *say* is heard by the
realtime model — that is how it gets checked — but every transcript line is redacted as it
is written, whether the transcription came out as digits (`1 2 3 4 5 6`, `123-456`) or as
words (`one two three…`, with `oh` or `zero` for 0), and no log line carries it.

## What leaves the machine

Call audio and the conversation go to the **OpenAI Realtime API**, and so does the system
prompt, which is re-sent on every call and carries `memory.md` and every project's brief —
from the greeting once a PIN exists, or only after the PIN with `BRIEFING_BEFORE_PIN=false`.
Both are bounded — a call reads 4,000 characters of memory, each brief is capped at 1,500
and all of them together at 6,000, with a brief past that left out whole and named in the
log — and `keryx memory seed` says how many characters they come to on this machine. Put
nothing in either that you would not send there. The small factual questions the voice
answers itself go to the OpenAI **Responses** API. Task text and whatever a subagent reads
go to **Anthropic** through the Claude Agent SDK, or to **OpenAI** when the task runs on
Codex. Phone audio and caller ID go through **Twilio**, and so do texts, if you turned them
on with `SMS_ENABLED=true`. Gmail and Calendar work reaches **Google** through the Claude
CLI's own connectors, or `workspace-mcp` if you turned it on.

The plugins send nothing until you turn them on. `send_to_slack`, and a subagent's messages
and files through the Slack MCP server named by `mcp_server` in `send_to_slack.toml`, go to
**Slack**, but only when you ask. `check_email` reads Gmail read-only and summarises it with
the `claude` CLI, so what it reads goes to Anthropic too. `check_billing` reads the
provider's billing API. `cluster_stats` runs read-only Slurm commands on the hosts you named
in `cluster_stats.toml`, only over an ssh ControlMaster you already have open (or through a
guard script of your own), and never opens a connection itself. A tool of your own reaches
whatever its code reaches. Keryx does not send separate telemetry or analytics.

## Retention

Nothing is deleted by default. `keryx.log` rotates, but transcripts, task rows, task logs,
and task reports remain until you configure retention or delete them. Clear this data
before transferring the machine to someone else.

Two settings turn it on, independently, and `0` (the default) means *keep everything*:

| Setting | What it prunes | Default |
|---|---|---|
| `TRANSCRIPT_RETENTION_DAYS` | `calls/*.log` older than this | `0` — never |
| `TASK_RETENTION_DAYS` | finished task rows, and their `.log` and `.md`, older than this | `0` — never |

Set them with `keryx config set TRANSCRIPT_RETENTION_DAYS 30`. The prune runs once at the
top of `keryx serve`, so changing a number takes effect on the next restart. Or do it now:

```bash
uv run keryx forget --older-than 30       # asks first
uv run keryx forget --yes                 # everything eligible, no window
uv run keryx forget --transcripts-only --older-than 7
```

`--older-than 0` really does mean everything, and none of it is undoable.
`--transcripts-only` and `--tasks-only` are mutually exclusive.

Finished tasks remain until Keryx has spoken their results. The `reported_at` timestamp
records when that happened, so tasks without it are excluded from all pruning.
`keryx forget` reports how many tasks it retained for this reason. Internal housekeeping
tasks and cancelled tasks follow the normal retention schedule.

Nothing prunes `DATA_DIR/tools/`: a plugin's settings stay until you delete the files, and
`keryx plugins remove` keeps them aside for the next time you turn it on.

`memory.md` is separate: `keryx memory seed` can write a first one, a subagent rewrites it
after every authorized call, and it is bounded on disk as soon as that subagent stops, so it
does not grow without limit even though nothing prunes it. `uv run keryx memory` prints it,
and it is plain markdown you can edit by hand — the next update merges around it.

---

See the repository's `CLAUDE.md` sections *Continuity is three pieces*, *Trust has three
levels*, and *Storage follows XDG*, plus `SECURITY.md` under *Where secrets live*.
