# Google Workspace MCP

Google integration is optional and has two parts that share your Google Cloud client. In
`keryx setup`, the Google section connects the agents, and the email half is the
`check_email` plugin in the Plugins section; the commands below do each on its own.

- **Email answers on a call** (the `check_email` plugin). A read-only Gmail sign-in lets the
  voice model answer "anything from the bank today?" itself, in about five seconds, rather
  than dispatching a task.
- **Gmail and Calendar for the agents** (`GOOGLE_WORKSPACE_MCP`). Claude does not need
  this: the Claude CLI carries your authorized **claude.ai connectors** (Gmail, Calendar,
  Drive…), and every Claude subagent inherits them. **Codex has no connectors**, so with
  Codex enabled its tasks have no mailbox or calendar until you turn this on; it gives every
  subagent a `workspace-mcp` server that can send mail and manage the calendar.

## The Google Cloud client

Create the client by following
[`src/keryx/setup/guides/google.md`](https://github.com/wak31415/keryx/blob/main/src/keryx/setup/guides/google.md),
which `keryx setup` also links to. Publish the app "In production", or the sign-in
stops working after seven days. Hand the downloaded JSON to the first sign-in with
`--client-file`; Keryx copies it to `KERYX_HOME/google_client_secret.json`, readable by you
alone, and uses it from then on.

## Email answers: `keryx auth login gmail`

Two steps, because the machine Keryx runs on usually has no browser:

```bash
uv run keryx auth login gmail --client-file ~/Downloads/client_secret_….json
# open the link it prints on any device and approve; the browser lands on an
# http://localhost:1/?… address that does not load — copy it
uv run keryx auth login gmail --callback-url 'http://localhost:1/?…'
```

The refresh token goes to `DATA_DIR/gmail_token.json`. The sign-in alone offers nothing:
turn the plugin on as well.

```bash
uv run keryx plugins install check_email
```

`check_email` summarises with the `claude` CLI, so it needs the Claude extra installed even
when Codex does the tasks (`uv sync --extra claude`). Which model answers and how hard it
thinks are `model` and `effort` in `DATA_DIR/tools/check_email.toml` (they were
`EMAIL_MODEL` and `EMAIL_EFFORT` before plugins); a change there counts from the next call.
`keryx plugins` and `keryx doctor` say whether it is on, or why it is refused.

## Agents: `keryx auth login google-workspace`

```bash
uv run keryx auth login google-workspace
```

This turns `GOOGLE_WORKSPACE_MCP` on and starts `workspace-mcp` once by hand, calling a
harmless tool so its consent screen appears while you are sitting there rather than in the
middle of a task. It prints a link to approve. The consent page listens on
`localhost:8000`, so on a machine with no browser run `ssh -L 8000:localhost:8000 <that
host>` from the one you are at first. Credentials are stored under `DATA_DIR/google/` and
reused by every subagent; set `USER_GOOGLE_EMAIL` to the account they act as
(`keryx setup` asks).

If Google tools start failing inside a task, the stored credentials have most likely
expired: run `keryx auth login google-workspace` again. `keryx auth status` shows every
sign-in and whether it is done.
