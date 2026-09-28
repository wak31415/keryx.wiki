# Setting Jarvis up

Before installing Jarvis, you need Python 3.12, [uv](https://docs.astral.sh/uv/), an OpenAI
API key with Realtime access, and either Claude Code or Codex. Sign in to the coding agent
with a subscription or API key. Phone access works on macOS and Linux and also requires
Twilio and a tunnel through Cloudflare Tunnel or ngrok.

```bash
git clone https://github.com/wak31415/jarvis-voice-agent.git
cd jarvis-voice-agent
uv sync
uv run jarvis setup
```

`uv sync` installs both coding agents. To install only one, see
[agents](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/agents.md).

## What `jarvis setup` asks

`jarvis setup` saves each answer and skips anything already configured. It covers:

- your OpenAI key, which it verifies before saving;
- the coding agent that handles tasks and its sign-in, unless that agent is already
  signed in);
- your name, phone numbers, and PIN;
- optional integrations and features: Twilio, Google, Slack, billing, initial memory,
  project summaries, and the background service.

Run it again at any time to complete missing sections, or use `--all` to review everything.
`uv run jarvis doctor` reports what remains.

To have a coding agent help with setup, give it the output of
`uv run jarvis setup --agent-instructions`. The agent can run the `jarvis config`,
`jarvis auth`, and `jarvis memory` commands, then direct you to `jarvis setup` for steps
that require your input. Claude Code users can also copy `skills/jarvis-setup` into

## Phone

The phone section verifies your Twilio credentials, lists your numbers, and guides you
through tunnel setup: [Cloudflare Tunnel](https://github.com/wak31415/jarvis-voice-agent/blob/main/src/jarvis/setup/guides/tunnel.md)
on Linux or ngrok on macOS. Before updating the number's webhooks, it shows you the voice
and status URLs and asks for confirmation. See the
[Twilio guide](https://github.com/wak31415/jarvis-voice-agent/blob/main/src/jarvis/setup/guides/twilio.md)
for detailed instructions.

To run Jarvis:

- `scripts/dev.sh` starts the server and the tunnel in a terminal;
- `scripts/install-systemd.sh` (Linux) or `scripts/install-launchd.sh` (macOS) installs them
  as a background service. The setup flow can also do this for you. See
  [[Running as a Service]].

Texting is off until you turn it on (`SMS_ENABLED`), since many Twilio accounts can't send
SMS in every region.

Saying "hey jarvis" to your Mac, with no phone involved, is in development on the
[`feat/local-wakeword`](https://github.com/wak31415/jarvis-voice-agent/tree/feat/local-wakeword)
branch.

## The PIN

If you do not set a PIN during setup, the first caller can create one by entering it twice.
Jarvis stores it in `~/.config/jarvis/pin`, and the running service cannot change it
([SECURITY.md](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md#setting-the-first-pin-on-the-first-call)). Only `jarvis setup`
at the keyboard can replace an existing PIN.

## Google

Google integration is optional. First create a Google Cloud client by following the
[Google setup guide](https://github.com/wak31415/jarvis-voice-agent/blob/main/src/jarvis/setup/guides/google.md).
A read-only Gmail sign-in lets Jarvis answer email questions during a call. A separate
optional sign-in lets agents send email and manage your calendar; Codex requires it for
all Gmail and Calendar access.

## Settings

`uv run jarvis config list` shows every setting and where its value came from.
`jarvis config set KEY VALUE` changes a setting. Use `--stdin` for secrets so they do not
appear in shell history. [`configuration.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/configuration.md)
describes every key.

During an authorized call, Jarvis can change a limited set of settings, including its
voice, turn-taking behavior, and task model. Credentials, caller access, the PIN, and other
security-sensitive settings are protected. Use `jarvis config lock KEY` or
`jarvis config unlock KEY` to control which additional settings Jarvis may change.

## Where Jarvis keeps its files

Jarvis follows the XDG directory layout on Linux and macOS and honors each `XDG_*_HOME`

| Directory | What is in it |
|---|---|
| `~/.config/jarvis` (`JARVIS_HOME`) | `config.toml`, `secrets.toml`, the PIN, the Google client file |
| `~/.local/share/jarvis` (`DATA_DIR`) | tasks and their reports, call transcripts, the memory, sign-in tokens |
| `~/.local/state/jarvis` (`STATE_DIR`) | logs, the restart record, the approval bridge's socket |
| `~/.cache/jarvis` (`CACHE_DIR`) | what can be downloaded again |

Every directory is readable by you alone. `~/.config/jarvis` holds `secrets.toml` and `pin`,
so keep it out of a dotfiles repository.

## Upgrading from `~/.jarvis` or a `.env`

Jarvis no longer reads either, and `jarvis serve` will not start while either is still
there. `uv run jarvis migrate --dry-run` shows what would move. `uv run jarvis migrate`
moves it: it stops the service, re-renders it and the approval hook, and starts it again.
Nothing is deleted. The old directory is renamed `~/.jarvis.migrated-<date>` with whatever
was left in it.

## Costs

Voice calls incur OpenAI API charges. Coding-agent tasks count against your Claude or
ChatGPT subscription limits by default. They are billed per token instead if you set
`ANTHROPIC_API_KEY` or `CODEX_API_KEY`.

## Related

- [[Command Line Reference]] — every `jarvis` command, including the `config`, `auth` and
  `memory seed` commands a coding agent sets Jarvis up with.
- [[Google Workspace MCP]] — the Google sign-ins in depth.
- [[Security Model]] — the PIN, the trust levels, and what the tunnel exposes.
- [[Data and Retention]] — what is in each directory, and how to delete it.
- [[Troubleshooting]] — when `jarvis doctor` is not enough.
