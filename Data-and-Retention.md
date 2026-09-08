# Data and retention

## What is stored

Everything Jarvis keeps lives under `DATA_DIR` (default `~/.jarvis`), which is created
**mode 0700**, with the files below **0600**. `jarvis doctor` warns if something has
loosened that. Nothing here is encrypted at rest, and nothing is deleted unless you ask.

| Path | What is in it |
|---|---|
| `calls/<session_id>.log` | the full transcript of a call — every line you said and every line Jarvis said |
| `tasks.db` | every task: what you asked for, its status, and the spoken summary that came back |
| `tasks/<id>.log` | a subagent's progress, tool by tool |
| `tasks/<id>.md` | the written report a task produced |
| `memory.md` | what Jarvis carries between calls, rewritten after each one |
| `logs/*.log` | the server log and the service manager's stdout/stderr |
| `report_secret` | the HMAC key for `/reports/{id}` links, if `REPORT_SECRET` is unset |
| `restart.json`, `running-version`, `approvals/` | restart bookkeeping and the approval socket |

Keyed PIN digits are never written anywhere: not to the log, not to the transcript, and not
into the model's context.

## What leaves the machine

Call audio and the conversation go to the **OpenAI Realtime API**; the small factual
questions the voice answers itself go to the OpenAI **Responses** API. Task text and
whatever a subagent reads go to **Anthropic** through the Claude Agent SDK. Phone audio,
caller ID and SMS go through **Twilio**. `send_to_slack` and a subagent's files go to
**Slack**, but only when you ask. Gmail and Calendar work reaches **Google** through the
Claude CLI's own connectors. `check_billing` and `cluster_stats` talk to the provider's
billing API and to the cluster over ssh. That is the whole list: there is no telemetry and
no analytics of ours.

## Retention

Nothing is deleted by default. `jarvis.log` rotates; transcripts, task rows, task logs and
task reports accumulate for as long as the install lives, which is the right default for a
personal assistant and the wrong one for a machine you are about to hand on.

Two settings turn it on, independently, and `0` (the default) means *keep everything*:

| Env | What it prunes | Default |
|---|---|---|
| `TRANSCRIPT_RETENTION_DAYS` | `calls/*.log` older than this | `0` — never |
| `TASK_RETENTION_DAYS` | finished task rows, and their `.log` and `.md`, older than this | `0` — never |

The prune runs once at the top of `jarvis serve`, so changing a number takes effect on the
next restart. Or do it now:

```bash
uv run jarvis forget --older-than 30       # asks first
uv run jarvis forget --yes                 # everything eligible, no window
uv run jarvis forget --transcripts-only --older-than 7
```

`--older-than 0` really does mean everything, and none of it is undoable.
`--transcripts-only` and `--tasks-only` are mutually exclusive.

**One thing is never deleted, by either path: a finished task you have not been told about
yet.** `reported_at` — stamped only when Jarvis has actually *said* the result out loud —
is the only record that you heard it, so an unreported task survives any prune however old
it is, and `jarvis forget` reports how many it kept for that reason. Hearing something late
is recoverable; never hearing it is not. Internal housekeeping tasks and ones you cancelled
are owed to nobody and go on schedule.

`memory.md` is separate: it is rewritten by a subagent after every call and bounded on disk
as soon as that subagent stops, so it does not grow without limit even though nothing
prunes it. `uv run jarvis memory` prints it, and it is plain markdown you can edit by hand
— the next update merges around whatever is there.

---

Held in the design spec, §5, under *Retention* and *At rest*, at
`docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in the repository.
