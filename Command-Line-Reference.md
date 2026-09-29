# Command line reference

`uv run jarvis --help` lists the available commands, and `jarvis <command> --help` lists
the flags for a command. `uv run jarvis --version` prints the installed version. Read-only
commands such as `tasks`, `memory`, `doctor`, `approvals`, `restart --status`,
`config list|get`, `plugins list|hosts` and `tools` access stored data directly, so they work even when the server is
stopped. They suppress `INFO` logs but still show warnings; `LOG_LEVEL=DEBUG` shows all
logs. Exit codes are 0 for success, 1 for failure or refusal, and 2 for invalid usage.

## Setting up

```bash
uv run jarvis setup                           # walk only what is still missing
uv run jarvis setup --all                     # walk every section, and ask again about what is set
uv run jarvis setup --agent-instructions      # the command-line path, for a coding agent
```

`jarvis setup` needs a terminal. It reads `doctor`'s checks to decide what is left, saves
each answer as it goes, and remembers which optional sections you have completed. Before it
updates the Twilio webhooks, it shows you both addresses and asks for confirmation. A coding
agent can handle the command-line steps, but browser sign-ins, the PIN, and webhook approval
still require you.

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
directory.
[`docs/configuration.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/configuration.md)
lists every setting. The PIN is not a setting: `jarvis setup` or the first call sets it
(see [[Security Model]]).

Run inside a Jarvis task, `config set` acts as the running service and may change only a
service-writable key; `import-env`, `migrate`, `lock`, `unlock`, `auth login`, `memory
seed`, `plugins install|remove` and `setup` refuse outright there.

## Sign-ins

```bash
uv run jarvis auth status [--json] [--smoke]   # every sign-in; --smoke runs one real task per agent
uv run jarvis auth login claude                # or codex; --headless on a machine with no browser
uv run jarvis auth login gmail --client-file ~/Downloads/client_secret.json
uv run jarvis auth login gmail --callback-url 'http://localhost:1/?…'
uv run jarvis auth login google-workspace
```

`auth status` shows a coding agent that is not in `AGENTS_ENABLED` as `off`, not as
missing; `--json` keeps its `state` and says `enabled: false`. `gmail` is two steps: the
first prints a link to open on any device, and the second takes the address the browser
landed on. The Gmail sign-in is for the `check_email` plugin, which is turned on
separately (`jarvis plugins install check_email`). See [[Google Workspace MCP]] for what each Google
sign-in is for.

## Plugins

```bash
uv run jarvis plugins [--json]                  # the four: on, off or refused, and why; same as `plugins list`
uv run jarvis plugins install check_email       # turn one on, from its settings file or the defaults
uv run jarvis plugins install send_to_slack --set channel_id=D0123456789
uv run jarvis plugins install cluster_stats --cluster mycluster=gpu [--guard PATH]
uv run jarvis plugins install check_billing --template   # write its files to edit; leave it off
uv run jarvis plugins install --from-settings   # move the settings they replaced; turn on what was offered
uv run jarvis plugins remove check_billing [--yes]   # off; its settings are kept aside
uv run jarvis plugins hosts [--json]            # ssh hosts cluster_stats could ask, and whose master is up
```

The optional voice tools — `send_to_slack`, `check_email`, `check_billing` and
`cluster_stats` — are plugins: a one-line `<name>.py` and a commented `<name>.toml` of its
settings in `DATA_DIR/tools/`. None is offered until you turn it on, and a change needs no
restart: it counts from the next call. `jarvis setup` → Plugins does the same with
questions. `--set KEY=VALUE` sets one of a plugin's settings (repeat it for more);
`--cluster ALIAS=PARTITION` is the whole `[clusters]` table for `cluster_stats`. A secret is
never taken here — `jarvis config set KEY --stdin`, or `jarvis auth login gmail` — and
`install` exits 1 when the plugin it turned on would be refused. `remove` asks first unless
you pass `--yes`, and sets the settings aside as `<name>.toml.off`, so turning it on again
remembers them. `hosts` reads `~/.ssh/config` and offers only hosts with a ControlMaster;
nothing it does reaches the network.

## Your own tools

```bash
uv run jarvis tools [--json]    # what DATA_DIR/tools defines, and what the next call would refuse
```

`jarvis tools` loads the directory the way a call does, against every built-in tool's
name, and lists each tool, whether it needs the PIN, and its file. A file it refuses is
listed with the reason, and the command exits 1 while anything is refused. The plugins are
listed here too, since they are tools of the same kind. See [[Custom Tools]].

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

The `TOLD` column remains `NO` until Jarvis has spoken the result. Untold results appear
at the top of the next call's digest and are excluded from retention pruning. `--internal`
shows Jarvis's housekeeping tasks, such as per-call memory updates. These tasks are omitted
from spoken lists, the digest, `recall`, the daily cap, and notifications.

## What Jarvis remembers

```bash
uv run jarvis memory                          # print what Jarvis carries between calls
uv run jarvis memory --path                   # just say where the file is
uv run jarvis memory seed --file facts.txt    # one standing fact per line
printf '%s\n' "…" "…" | uv run jarvis memory seed --file - --json
uv run jarvis memory seed --file facts.txt --force   # replace a memory that has something in it
```

A new installation has no personal context until an authorized call finishes and updates
the memory. To add context immediately, use `memory seed` or the *About you* section of
`jarvis setup`. This writes facts under *Standing facts* in `DATA_DIR/memory.md` and
reports the memory, project briefs, and skills that calls will receive. The command exits
with status 1 without changing the file if memory already exists (unless you use `--force`)
or if the result exceeds the 4,000-character call limit. Set `OWNER_NAME` with
`jarvis config set OWNER_NAME …` or `jarvis setup`; the default is "the owner".

After each call authorized with the PIN, a subagent updates the memory for the next call.
The file is plain Markdown and can be edited by hand; later updates preserve manual edits.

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
