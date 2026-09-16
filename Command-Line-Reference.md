# Command line reference

`uv run jarvis --help` lists these; this page says what each one is *for*, and
`uv run jarvis --version` prints the installed version. Everything that only reads —
`tasks`, `memory`, `doctor`, `approvals`, `restart --status` — goes at the SQLite store and
the data directory directly, so it works whether or not the server is running. Those
commands print their answer and nothing else: the service's `INFO` log lines are held back
(warnings still show, and `LOG_LEVEL=DEBUG` still shows everything).

## Running the agent

```bash
uv run jarvis serve                  # phone server + "hey jarvis" listener
uv run jarvis serve --no-phone       # local wake word only
uv run jarvis serve --no-wakeword    # phone only (no mic needed)
uv run jarvis serve --fake-agents    # scripted subagents: no Claude tokens spent
uv run jarvis serve --host 0.0.0.0 --port 9000   # override HOST/PORT from .env
```

On Linux there is no wake word to run, and `jarvis serve` says so in one line
(`the wake word needs macOS; serving the phone channel only`) and serves the phone channel
alone; `--no-wakeword` just skips the line. `jarvis serve` refuses to start the phone
channel with `DEBUG_SKIP_TWILIO_VALIDATION` on while `PUBLIC_HOST` is set — see
[[Security Model]].

`scripts/dev.sh` runs the tunnel and `jarvis serve --no-wakeword` together, logging the
tunnel to `.cloudflared.log` and passing any extra flags through. For a machine that should
be up without a terminal, see [[Running as a Service]].

## Tasks

```bash
uv run jarvis tasks list                      # 20 most recent, newest first
uv run jarvis tasks list --status running     # queued|running|done|failed|cancelled|all
uv run jarvis tasks list --limit 50
uv run jarvis tasks list --internal           # also show Jarvis's own housekeeping
uv run jarvis tasks show 12                   # every field, plus the written report
```

The `TOLD` column is the one worth knowing about. It is `NO` until Jarvis has actually
*said* the result out loud, and a task that has not been told rides at the top of the next
call's digest and survives any retention prune however old it is. `--internal` reveals the
tasks Jarvis dispatched for itself — today, the per-call memory update — which are hidden
from the spoken lists, the digest, `recall`, the daily cap and the notifier.

`jarvis tasks` reads the SQLite store directly rather than asking the service, so it works
while Jarvis is running and equally well when it is not — which is exactly when you tend to
want it.

## Teaching Jarvis about you

```bash
uv run jarvis init                                  # asks what to call you, and a few facts
uv run jarvis init --name "<name>" --fact "…" --fact "…" --yes
uv run jarvis init --from facts.txt --yes           # one fact per line; - reads stdin
uv run jarvis init --force                          # replace a memory that has something in it
uv run jarvis memory                                # print what Jarvis carries between calls
uv run jarvis memory --path                         # just say where the file is
```

A realtime session starts blank, so a new Jarvis knows nothing about you until an authorized
call has ended and the memory update has written something down. `jarvis init` is the
shortcut. It asks what to call you — unless `--name` is given or `OWNER_NAME` is already set
— and then a few things worth knowing, one per line, until a blank line: what you do, what
keeps coming up, how you like to be answered. `--fact` (repeatable) and `--from FILE` give
them without the questions; `--from -` reads standard input and so needs `--yes`, which asks
nothing at all.

It shows you the document a call will read — `# What Jarvis knows about <name>`, your facts
under *Standing facts*, and empty *Ongoing threads* and *Recent calls* — and, once you
confirm, writes it to `DATA_DIR/memory.md`, readable by you alone. It writes nothing when
there are no facts, and refuses, exiting non-zero, when:

- **the memory already has something in it.** What calls have written down is worth more
  than a first draft; `--force` replaces it anyway.
- **the document is longer than the 4,000 characters a call reads.** Shorten it and run it
  again.

**It never edits `.env`.** When the name is new it prints the `OWNER_NAME=` line for you to
add. With `OWNER_NAME` blank, the prompts call you "the owner".

It ends with what every call will carry on this machine: the projects root (and, when it does
not exist, where a task with no project starts instead), how many projects there are and
which have a `.jarvis-brief.md`, how many characters of briefs and memory are sent to the
realtime provider on every call, how many skills are installed, and a reminder that the
subagents read `~/.claude/CLAUDE.md` instead — their map of your world belongs there.

After that the memory keeps itself: a subagent rewrites it after every call that gave the
PIN (or came in on the wake word), and it is read back at the top of the next one — on the
phone, once the PIN is in. It is plain markdown and safe to edit by hand; the next update
merges around whatever is there. The README's
[Teaching Jarvis about you](https://github.com/wak31415/jarvis-voice-agent#teaching-jarvis-about-you)
covers the memory, project briefs and `~/.claude/CLAUDE.md` together.

## Restarting

```bash
uv run jarvis restart --reason "picked up new code"
uv run jarvis restart --status        # how the last one went, including what the logs said
uv run jarvis restart --force         # even while a call is in progress
uv run jarvis restart --no-callback   # quietly, with no call afterwards
```

`jarvis restart` restarts the *installed* unit, and refuses when there is none. See
[[Restarting Jarvis]] for what happens across the process's own death.

## The approval bridge

```bash
uv run jarvis approvals              # the audit trail: what it escalated and what happened
uv run jarvis approvals --limit 5
uv run jarvis approvals --disable    # kill switch, effective on the next prompt
uv run jarvis approvals --enable
```

See [[The Approval Bridge]].

## Deleting things

```bash
uv run jarvis forget --older-than 30              # asks first
uv run jarvis forget --yes                        # everything eligible, no window
uv run jarvis forget --transcripts-only --older-than 7
uv run jarvis forget --tasks-only --older-than 90
```

`--older-than 0` means everything, none of it is undoable, and `--transcripts-only` and
`--tasks-only` are mutually exclusive. A finished task you have not been told about yet is
never deleted by either path — see [[Data and Retention]].

## Diagnostics and setup

```bash
uv run jarvis doctor                          # is this machine set up?
uv run jarvis doctor --no-mic                 # skip the microphone probe (headless)
uv run jarvis download-models                 # macOS only: the openWakeWord "hey jarvis" model
uv run jarvis setup-google                    # only with GOOGLE_WORKSPACE_MCP=true
uv run jarvis loopback --wav sample.wav       # one session from a WAV, no mic needed
uv run jarvis loopback --wav sample.wav --out reply.wav --tail-seconds 8
```

`doctor` exits non-zero only on a hard failure, so it is usable in a check script. Besides
whether Jarvis can run, it says what it knows and offers: the owner's name, the memory, the
projects root, and whether `cluster_stats` and `send_to_slack` are offered.
`loopback` is the dev harness for the provider without a microphone: it plays a 16-bit WAV
at the model and writes the reply audio out.

## Related

- [[Troubleshooting]] — what `doctor` checks and where to look when something misbehaves.
