# Google Workspace MCP

Everything Google in Jarvis is optional, and it is two separate things that share one
Google Cloud client of your own. `jarvis setup`'s Google section does both; this page is
the command-line path and what each one is for.

- **Email answers on a call** (`check_email`). A read-only Gmail sign-in lets the voice
  model answer "anything from the bank today?" itself, in about five seconds, rather than
  dispatching a task.
- **Gmail and Calendar for the agents** (`GOOGLE_WORKSPACE_MCP`). Claude does not need
  this: the Claude CLI carries your authorized **claude.ai connectors** (Gmail, Calendar,
  Drive…), and every Claude subagent inherits them. **Codex has no connectors**, so with
  Codex enabled its tasks have no mailbox or calendar until you turn this on; it gives every
  subagent a `workspace-mcp` server that can send mail and manage the calendar.

## The Google Cloud client

Make it once, in about five minutes: the steps are in
[`src/jarvis/setup/guides/google.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/src/jarvis/setup/guides/google.md),
which `jarvis setup` shows you as well. Publish the app "In production", or the sign-in
stops working after seven days. Hand the downloaded JSON to the first sign-in with
`--client-file`; Jarvis copies it to `JARVIS_HOME/google_client_secret.json`, readable by you
alone, and uses it from then on.

## Email answers: `jarvis auth login gmail`

Two steps, because the machine Jarvis runs on usually has no browser:

```bash
uv run jarvis auth login gmail --client-file ~/Downloads/client_secret_….json
# open the link it prints on any device and approve; the browser lands on an
# http://localhost:1/?… address that does not load — copy it
uv run jarvis auth login gmail --callback-url 'http://localhost:1/?…'
```

The refresh token goes to `DATA_DIR/gmail_token.json`. `check_email` summarises with the
`claude` CLI (`EMAIL_MODEL`, `EMAIL_EFFORT`), so it needs Claude installed even when Codex
does the tasks; `jarvis doctor` says whether it is offered.

## Agents: `jarvis auth login google-workspace`

```bash
uv run jarvis auth login google-workspace
```

This turns `GOOGLE_WORKSPACE_MCP` on and starts `workspace-mcp` once by hand, calling a
harmless tool so its consent screen appears while you are sitting there rather than in the
middle of a task. It prints a link to approve. The consent page listens on
`localhost:8000`, so on a machine with no browser run `ssh -L 8000:localhost:8000 <that
host>` from the one you are at first. Credentials are stored under `DATA_DIR/google/` and
reused by every subagent; set `USER_GOOGLE_EMAIL` to the account they act as
(`jarvis setup` asks).

If Google tools start failing inside a task, the stored credentials have most likely
expired: run `jarvis auth login google-workspace` again. `jarvis auth status` shows every
sign-in and whether it is done.
