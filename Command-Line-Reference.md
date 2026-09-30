# Command line reference

`uv run keryx --help` lists the available commands, and `keryx <command> --help` lists
the flags for a command. `uv run keryx --version` prints the installed version. Read-only
commands such as `tasks`, `memory`, `doctor`, `approvals`, `restart --status`,
`config list|get`, `plugins list|hosts` and `tools` access stored data directly, so they work even when the server is
stopped. They suppress `INFO` logs but still show warnings; `LOG_LEVEL=DEBUG` shows all
logs. Exit codes are 0 for success, 1 for failure or refusal, and 2 for invalid usage.

## Setting up

```bash
uv run keryx setup                           # walk only what is still missing
uv run keryx setup --all                     # walk every section, and ask again about what is set
uv run keryx setup --agent-instructions      # the command-line path, for a coding agent
```

`keryx setup` needs a terminal. It reads `doctor`'s checks to decide what is left, saves
each answer as it goes, and remembers which optional sections you have completed. Before it
updates the Twilio webhooks, it shows you both addresses and asks for confirmation. A coding
agent can handle the command-line steps, but browser sign-ins, the PIN, and webhook approval
still require you.

## Settings

```bash
uv run keryx config list [--json] [--group phone]   # every setting, where it comes from
uv run keryx config get PUBLIC_HOST [--shell]       # never prints a secret
uv run keryx config set OWNER_NAME "Sam" SMS_ENABLED false
uv run keryx config set TWILIO_AUTH_TOKEN --stdin   # a secret: from stdin…
uv run keryx config set OPENAI_API_KEY --from-env OPENAI_API_KEY   # …or a variable
uv run keryx config unset KEY…                      # back to the default
uv run keryx config path [--shell]                  # every directory; --shell for eval
uv run keryx config import-env [PATH]               # move one old .env into the store
uv run keryx config lock KEY | unlock KEY           # what the running service may change
uv run keryx migrate [--dry-run] [--yes]            # move a Jarvis install (or ~/.jarvis) to Keryx
```

Plain settings go to `KERYX_HOME/config.toml` and every secret to `secrets.toml` beside it
(`~/.config/keryx` unless the `KERYX_HOME` environment variable moves it), both readable by
you alone. A secret is refused as a command-line value, where `ps` and your shell history
would keep it. The process environment wins over both; nothing is read from the working
directory.
[`docs/configuration.md`](https://github.com/wak31415/keryx/blob/main/docs/configuration.md)
lists every setting. The PIN is not a setting: `keryx setup` or the first call sets it
(see [[Security Model]]).

Run inside a Keryx task, `config set` acts as the running service and may change only a
service-writable key; `import-env`, `migrate`, `lock`, `unlock`, `auth login`, `memory
seed`, `plugins install|remove` and `setup` refuse outright there.

## Sign-ins

```bash
uv run keryx auth status [--json] [--smoke]   # every sign-in; --smoke runs one real task per agent
uv run keryx auth login claude                # or codex; --headless on a machine with no browser
uv run keryx auth login gmail --client-file ~/Downloads/client_secret.json
uv run keryx auth login gmail --callback-url 'http://localhost:1/?…'
uv run keryx auth login google-workspace
```

`auth status` shows a coding agent that is not in `AGENTS_ENABLED` as `off`, not as
missing; `--json` keeps its `state` and says `enabled: false`. `gmail` is two steps: the
first prints a link to open on any device, and the second takes the address the browser
landed on. The Gmail sign-in is for the `check_email` plugin, which is turned on
separately (`keryx plugins install check_email`). See [[Google Workspace MCP]] for what each Google
sign-in is for.

## Plugins

```bash
uv run keryx plugins [--json]                  # the four: on, off or refused, and why; same as `plugins list`
uv run keryx plugins install check_email       # turn one on, from its settings file or the defaults
uv run keryx plugins install send_to_slack --set channel_id=D0123456789
uv run keryx plugins install cluster_stats --cluster mycluster=gpu [--guard PATH]
uv run keryx plugins install check_billing --template   # write its files to edit; leave it off
uv run keryx plugins install --from-settings   # move the settings they replaced; turn on what was offered
uv run keryx plugins remove check_billing [--yes]   # off; its settings are kept aside
uv run keryx plugins hosts [--json]            # ssh hosts cluster_stats could ask, and whose master is up
```

The optional voice tools — `send_to_slack`, `check_email`, `check_billing` and
`cluster_stats` — are plugins: a one-line `<name>.py` and a commented `<name>.toml` of its
settings in `DATA_DIR/tools/`. None is offered until you turn it on, and a change needs no
restart: it counts from the next call. `keryx setup` → Plugins does the same with
questions. `--set KEY=VALUE` sets one of a plugin's settings (repeat it for more);
`--cluster ALIAS=PARTITION` is the whole `[clusters]` table for `cluster_stats`. A secret is
never taken here — `keryx config set KEY --stdin`, or `keryx auth login gmail` — and
`install` exits 1 when the plugin it turned on would be refused. `remove` asks first unless
you pass `--yes`, and sets the settings aside as `<name>.toml.off`, so turning it on again
remembers them. `hosts` reads `~/.ssh/config` and offers only hosts with a ControlMaster;
nothing it does reaches the network.

## Your own tools

```bash
uv run keryx tools [--json]    # what DATA_DIR/tools defines, and what the next call would refuse
```

`keryx tools` loads the directory the way a call does, against every built-in tool's
name, and lists each tool, whether it needs the PIN, and its file. A file it refuses is
listed with the reason, and the command exits 1 while anything is refused. The plugins are
listed here too, since they are tools of the same kind. See [[Custom Tools]].

## Running the agent

```bash
uv run keryx serve                  # the phone server
uv run keryx serve --demo           # try the phone before an agent is set up: tasks get a sample answer
uv run keryx serve --host 0.0.0.0 --port 9000   # override HOST and PORT
```

`keryx serve` refuses to start the phone channel with `DEBUG_SKIP_TWILIO_VALIDATION` on
while `PUBLIC_HOST` is set — see [[Security Model]].

`scripts/dev.sh` runs the Cloudflare tunnel and `keryx serve` together, logging the tunnel
to `STATE_DIR/logs/cloudflared.log` and passing any extra flags through. For a machine that
should be up without a terminal, see [[Running as a Service]].

## Tasks

```bash
uv run keryx tasks list                      # 20 most recent, newest first
uv run keryx tasks list --status running     # queued|running|done|failed|cancelled|all
uv run keryx tasks list --limit 50
uv run keryx tasks list --internal           # also show Keryx's own housekeeping
uv run keryx tasks show 12                   # every field, plus the written report
```

The `TOLD` column remains `NO` until Keryx has spoken the result. Untold results appear
at the top of the next call's digest and are excluded from retention pruning. `--internal`
shows Keryx's housekeeping tasks, such as per-call memory updates. These tasks are omitted
from spoken lists, the digest, `recall`, the daily cap, and notifications.

## What the assistant remembers

```bash
uv run keryx memory                          # print what Keryx carries between calls
uv run keryx memory --path                   # just say where the file is
uv run keryx memory seed --file facts.txt    # one standing fact per line
printf '%s\n' "…" "…" | uv run keryx memory seed --file - --json
uv run keryx memory seed --file facts.txt --force   # replace a memory that has something in it
```

A new installation has no personal context until an authorized call finishes and updates
the memory. To add context immediately, use `memory seed` or the *About you* section of
`keryx setup`. This writes facts under *Standing facts* in `DATA_DIR/memory.md` and
reports the memory, project briefs, and skills that calls will receive. The command exits
with status 1 without changing the file if memory already exists (unless you use `--force`)
or if the result exceeds the 4,000-character call limit. Set `OWNER_NAME` with
`keryx config set OWNER_NAME …` or `keryx setup`; the default is "the owner".

After each call authorized with the PIN, a subagent updates the memory for the next call.
The file is plain Markdown and can be edited by hand; later updates preserve manual edits.

## Restarting

```bash
uv run keryx restart --reason "picked up new code"
uv run keryx restart --status        # how the last one went, including what the logs said
uv run keryx restart --force         # even while a call is in progress
uv run keryx restart --no-callback   # quietly, with no call afterwards
```

`keryx restart` restarts the *installed* unit, and refuses when there is none. See
[[Restarting Keryx]] for what happens across the process's own death.

## The approval bridge

```bash
uv run keryx approvals              # the audit trail: what it escalated and what happened
uv run keryx approvals --limit 5
uv run keryx approvals --disable    # kill switch, effective on the next prompt
uv run keryx approvals --enable
```

See [[The Approval Bridge]].

## Deleting things

```bash
uv run keryx forget --older-than 30              # asks first
uv run keryx forget --yes                        # everything eligible, no window
uv run keryx forget --transcripts-only --older-than 7
uv run keryx forget --tasks-only --older-than 90
```

`--older-than 0` means everything, none of it is undoable, and `--transcripts-only` and
`--tasks-only` are mutually exclusive. A finished task you have not been told about yet is
never deleted by either path — see [[Data and Retention]].

## Diagnostics

```bash
uv run keryx doctor                          # is this machine set up?
uv run keryx doctor --json                   # every check, with its section and state
uv run keryx doctor --fix                    # tighten secret files to owner-only, nothing else
uv run keryx loopback --wav sample.wav       # one session from a WAV file
```

`doctor` exits non-zero only on a hard failure, so it is usable in a check script. Each
check carries the `keryx setup` section that would fix it and a state — `ok`, `missing`
(nothing configured yet) or `failed` (configured and not working). `loopback` is the dev
harness for the realtime provider: it plays a 16-bit WAV at the model and can write the
reply audio out with `--out`.

## Related

- [[Troubleshooting]] — what `doctor` checks and where to look when something misbehaves.
