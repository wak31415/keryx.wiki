# Setting Keryx up

Before installing Keryx, you need Python 3.12, [uv](https://docs.astral.sh/uv/), an OpenAI
API key with Realtime access, and either Claude Code or Codex. Sign in to the coding agent
with a subscription or API key. Keryx is most extensively tested with Claude Code on a
subscription; other agents are supported in principle, but may not have full feature parity
([the comparison](https://github.com/wak31415/keryx/blob/main/docs/agents.md)). Phone access works on macOS and Linux and also requires
Twilio and a tunnel through Cloudflare Tunnel or ngrok.

```bash
git clone https://github.com/wak31415/keryx.git
cd keryx
uv run keryx setup
```

`uv run` installs Keryx the first time, with both coding agents. To install only one, see
[agents](https://github.com/wak31415/keryx/blob/main/docs/agents.md).

## What `keryx setup` asks

`keryx setup` saves each answer and skips anything already configured. It covers:

- your OpenAI key, which it verifies before saving;
- the coding agent that handles tasks and its sign-in, unless that agent is already
  signed in;
- your name, phone numbers, and PIN;
- optional sections: Twilio, Google, the plugins (Slack, email answers, billing, cluster
  stats), an initial memory, project summaries, and the background service.

It opens on an overview of every section — done, missing or failed — from which you can set
up what is left, walk any one section, or review everything. It asks one question to a
screen: **Esc** goes back to the question before, and **Tab** skips ahead to the first one
not yet answered. A secret you already gave is shown only as its last four characters, and
Enter keeps it.

Run it again at any time to complete missing sections, or use `--all` to review everything.
`uv run keryx doctor` reports what remains.

To have a coding agent help with setup, give it the output of
`uv run keryx setup --agent-instructions`. The agent can run the `keryx config`,
`keryx auth`, `keryx plugins` and `keryx memory` commands, then direct you to `keryx setup` for steps
that require your input. Claude Code users can also copy `skills/keryx-setup` into
`~/.claude/skills/` (or `$CLAUDE_CONFIG_DIR/skills/`, when that is set) and let the skill
drive the same path.

## Phone

The phone section verifies your Twilio credentials, lists your numbers, and guides you
through tunnel setup: [Cloudflare Tunnel](https://github.com/wak31415/keryx/blob/main/src/keryx/setup/guides/tunnel.md)
on Linux or ngrok on macOS. Before updating the number's webhooks, it shows you the voice
and status URLs and asks for confirmation. See the
[Twilio guide](https://github.com/wak31415/keryx/blob/main/src/keryx/setup/guides/twilio.md)
for detailed instructions.

To run Keryx:

- `scripts/dev.sh` starts the server and the tunnel in a terminal;
- `scripts/install-systemd.sh` (Linux) or `scripts/install-launchd.sh` (macOS) installs them
  as a background service. The setup flow can also do this for you. See
  [[Running as a Service]].

Texting is off until you turn it on (`SMS_ENABLED`), since many Twilio accounts can't send
SMS in every region.

Saying "hey jarvis" to your Mac, with no phone involved, is in development on the
[`feat/local-wakeword`](https://github.com/wak31415/keryx/tree/feat/local-wakeword)
branch.

## The PIN

If you do not set a PIN during setup, the first caller can create one by entering it twice.
Keryx stores it in `~/.config/keryx/pin`, and the running service cannot change it
([SECURITY.md](https://github.com/wak31415/keryx/blob/main/SECURITY.md#setting-the-first-pin-on-the-first-call)). Only `keryx setup`
at the keyboard can replace an existing PIN.

## Google

Google integration is optional. First create a Google Cloud client by following the
[Google setup guide](https://github.com/wak31415/keryx/blob/main/src/keryx/setup/guides/google.md).
A read-only Gmail sign-in lets Keryx answer email questions during a call; that is the
`check_email` plugin, set up in the Plugins section. A separate optional sign-in, in the
Google section, lets agents send email and manage your calendar; Codex requires it for all
Gmail and Calendar access. See [[Google Workspace MCP]].

## Plugins

The voice tools only some people want are plugins, and none is offered until you turn it
on:

| Plugin | What it does | What it needs |
|---|---|---|
| `send_to_slack` | "send me that on Slack" posts to your DM; PIN-lockout alerts go there too | `SLACK_BOT_TOKEN` and a DM channel id, or a Slack MCP server that has both |
| `check_email` | questions about your email, answered on the call in about five seconds | the read-only Gmail sign-in, and the Claude extra |
| `check_billing` | what the month has cost, from the provider's billing API | `OPENAI_ADMIN_KEY` or `ANTHROPIC_ADMIN_KEY` |
| `cluster_stats` | what is free on your Slurm clusters, and whether your jobs are running | an ssh ControlMaster to each host in `~/.ssh/config` |

The Plugins section ticks Slack and email the first time through, asks each ticked plugin
only for what matters, and unticking one that is on turns it off, after asking. Each plugin is two files in
`~/.local/share/keryx/tools/`: a one-line `.py` and a commented `.toml` of its settings,
which you can edit by hand. Secrets stay in `secrets.toml`. Changes count from the next
call, with no restart. From the command line: `keryx plugins install NAME`,
`keryx plugins remove NAME`, and `keryx plugins` to see which are on — see
[[Command Line Reference]].

Upgrading from before plugins, when these were settings (`CLUSTERS`, `SLACK_CHANNEL_ID`,
`BILLING_MONTHLY_BUDGET`, …): `keryx doctor` names any still in `config.toml`, and
`keryx plugins install --from-settings` moves them into the plugins' files and turns on
every one that was offered before.

You can also give Keryx a tool of your own by asking for one on a call; see
[[Custom Tools]].

## Settings

`uv run keryx config list` shows every setting and where its value came from.
`keryx config set KEY VALUE` changes a setting. Use `--stdin` for secrets so they do not
appear in shell history. [`configuration.md`](https://github.com/wak31415/keryx/blob/main/docs/configuration.md)
describes every key.

Two settings are worth a look if you do not speak English on calls or prefer a 12-hour
clock: `TRANSCRIPTION_LANGUAGE` (an ISO-639-1 code such as `de`, for the call log's
transcription, which `recall` and the memory read; blank lets the transcriber guess) and
`CLOCK_FORMAT` (`24h` or `12h`, how Keryx writes and tends to say the time).

During an authorized call, Keryx can change a limited set of settings, including its
voice, turn-taking behavior, and task model. Credentials, caller access, the PIN, and other
security-sensitive settings are protected. Use `keryx config lock KEY` or
`keryx config unlock KEY` to control which additional settings Keryx may change.

## Where Keryx keeps its files

Keryx follows the XDG directory layout on Linux and macOS and honors each `XDG_*_HOME`
you set (an empty or relative one is ignored). `keryx config path` prints where each
directory is on this machine.

| Directory | What is in it |
|---|---|
| `~/.config/keryx` (`KERYX_HOME`) | `config.toml`, `secrets.toml`, the PIN, the Google client file |
| `~/.local/share/keryx` (`DATA_DIR`) | tasks and their reports, call transcripts, the memory, sign-in tokens, plugins and your own tools (`tools/`) |
| `~/.local/state/keryx` (`STATE_DIR`) | logs, the restart record, the approval bridge's socket |
| `~/.cache/keryx` (`CACHE_DIR`) | what can be downloaded again |

Every directory is readable by you alone. `~/.config/keryx` holds `secrets.toml` and `pin`,
so keep it out of a dotfiles repository.

## Costs

Voice calls incur OpenAI API charges. Coding-agent tasks count against your Claude or
ChatGPT subscription limits by default. They are billed per token instead if you set
`ANTHROPIC_API_KEY` or `CODEX_API_KEY`. `SUBAGENT_MAX_BUDGET_USD` (10 by default) caps what
one Claude task may spend, as a guard against a runaway; on a subscription it is the SDK's
estimate of what the task would have cost, not a charge.

## Related

- [[Command Line Reference]] — every `keryx` command, including the `config`, `auth` and
  `memory seed` commands a coding agent sets Keryx up with.
- [[Google Workspace MCP]] — the Google sign-ins in depth.
- [[Security Model]] — the PIN, the trust levels, and what the tunnel exposes.
- [[Data and Retention]] — what is in each directory, and how to delete it.
- [[Troubleshooting]] — when `keryx doctor` is not enough.
