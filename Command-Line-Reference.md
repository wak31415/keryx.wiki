# Command line reference

`uv run jarvis --help` lists these, and `jarvis <command> --help` gives every flag; this
page says what each one is *for*. `uv run jarvis --version` prints the installed version.
Everything that only reads — `tasks`, `memory`, `doctor`, `approvals`, `restart --status`,
`config list|get` — goes at the store and the data directory directly, so it works whether
or not the server is running. Those commands print their answer and nothing else: the
service's `INFO` log lines are held back (warnings still show, and `LOG_LEVEL=DEBUG` still
shows everything). Exit codes are 0 done, 1 refused or failing, 2 a wrong command line.

## Setting up

```bash
uv run jarvis setup                           # walk only what is still missing
uv run jarvis setup --all                     # walk every section, and ask again about what is set
uv run jarvis setup --agent-instructions      # the command-line path, for a coding agent
```

`jarvis setup` needs a terminal. It reads `doctor`'s checks to decide what is left, saves
each answer as it goes, and remembers which optional sections you have already walked. The
one thing it writes outside the machine, the Twilio webhooks, comes after it shows you both
addresses and you say yes. A coding agent uses the commands below instead, and hands you
`jarvis setup` for the parts only you can do: browser sign-ins, the PIN and the webhooks.

## Settings

```bash
uv run jarvis config list [--json] [--group phone]   # every setting, where it comes from
uv run jarvis config get PUBLIC_HOST [--shell]       # never prints a secret
uv run jarvis config set OWNER_NAME "Sam" SMS_ENABLED false
uv run jarvis config set TWILIO_AUTH_TOKEN --stdin   # a secret: from stdin…
uv run jarvis config set OPENAI_API_KEY --from-env OPENAI_API_KEY   # …or a variable
uv run jarvis config unset KEY…                      # back to the default
uv run jarvis config path [--shell]                  # every directory; --shell for eval
uv run jarvis config import-env [PATH]               # move one old .env into the store
uv run jarvis config lock KEY | unlock KEY           # what the running service may change
uv run jarvis migrate [--dry-run] [--yes]            # move an older install to the XDG layout
```

Plain settings go to `JARVIS_HOME/config.toml` and every secret to `secrets.toml` beside it
(`~/.config/jarvis` unless the `JARVIS_HOME` environment variable moves it), both readable by
you alone. A secret is refused as a command-line value, where `ps` and your shell history
would keep it. The process environment wins over both; nothing is read from the working
directory. **Upgrading from `~/.jarvis` or a checkout `.env`?** `serve` refuses until
`jarvis migrate` has run once: it stops the service, moves everything, re-renders the unit
and the approval hook, and starts it again, deleting nothing (`~/.jarvis` is renamed aside).
[`docs/configuration.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/configuration.md)
lists every setting. The PIN is not a setting: `jarvis setup` or the first call sets it
(see [[Security Model]]).

Run inside a Jarvis task, `config set` acts as the running service and may change only a
service-writable key; `import-env`, `migrate`, `lock`, `unlock`, `auth login`, `memory
seed` and `setup` refuse outright there.

## Sign-ins

```bash
uv run jarvis auth status [--json] [--smoke]   # every sign-in; --smoke runs one real task per agent
uv run jarvis auth login claude                # or codex; --headless on a machine with no browser
uv run jarvis auth login gmail --client-file ~/Downloads/client_secret.json
uv run jarvis auth login gmail --callback-url 'http://localhost:1/?…'
uv run jarvis auth login google-workspace
```

`gmail` is two steps: the first prints a link to open on any device, and the second takes
the address the browser landed on. See [[Google Workspace MCP]] for what each Google
sign-in is for.

## Running the agent

```bash
uv run jarvis serve                  # the phone server
uv run jarvis serve --fake-agents    # scripted subagents: no agent tokens spent
uv run jarvis serve --host 0.0.0.0 --port 9000   # override HOST and PORT
```

`jarvis serve` refuses to start the phone channel with `DEBUG_SKIP_TWILIO_VALIDATION` on
while `PUBLIC_HOST` is set — see [[Security Model]].

`scripts/dev.sh` runs the Cloudflare tunnel and `jarvis serve` together, logging the tunnel
to `STATE_DIR/logs/cloudflared.log` and passing any extra flags through. For a machine that
should be up without a terminal, see [[Running as a Service]].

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

## What Jarvis remembers

```bash
uv run jarvis memory                          # print what Jarvis carries between calls
uv run jarvis memory --path                   # just say where the file is
uv run jarvis memory seed --file facts.txt    # one standing fact per line
printf '%s\n' "…" "…" | uv run jarvis memory seed --file - --json
uv run jarvis memory seed --file facts.txt --force   # replace a memory that has something in it
```

A realtime session starts blank, so a new Jarvis knows nothing about you until an authorized
call has ended and the memory update has written something down. `memory seed` is the
shortcut, and `jarvis setup`'s *About you* section runs it for you: it writes your facts
under *Standing facts* in `DATA_DIR/memory.md`, readable by you alone, and reports what every
call will carry — the memory, the project briefs and the skills. It exits 1, writing
nothing, when the memory already has something in it (unless `--force`) or the result is
longer than the 4,000 characters a call reads. What Jarvis calls you is `OWNER_NAME`, set
with `jarvis config set OWNER_NAME …` or `jarvis setup`; blank is "the owner".

After that the memory keeps itself: a subagent rewrites it after every call that gave the
PIN, and it is read back at the top of the next one. It is plain markdown and safe to edit
by hand; the next update merges around whatever is there.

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

## Diagnostics

```bash
uv run jarvis doctor                          # is this machine set up?
uv run jarvis doctor --json                   # every check, with its section and state
uv run jarvis doctor --fix                    # tighten secret files to owner-only, nothing else
uv run jarvis loopback --wav sample.wav       # one session from a WAV file
```

`doctor` exits non-zero only on a hard failure, so it is usable in a check script. Each
check carries the `jarvis setup` section that would fix it and a state — `ok`, `missing`
(nothing configured yet) or `failed` (configured and not working). `loopback` is the dev
harness for the realtime provider: it plays a 16-bit WAV at the model and can write the
reply audio out with `--out`.

## Related

- [[Troubleshooting]] — what `doctor` checks and where to look when something misbehaves.
