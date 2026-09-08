# Google Workspace MCP

**You almost certainly do not need this page.** Gmail and Calendar need no setup: the
Claude CLI carries your authorized **claude.ai connectors** (Gmail, Calendar, Drive, and
whatever else you have connected), and every subagent inherits them. Ask for mail or
calendar work and it just happens.

The older path — a `workspace-mcp` stdio server of our own — is still in the tree but off
(`GOOGLE_WORKSPACE_MCP=false`). Turn it on only if your subagents authenticate with an
`ANTHROPIC_API_KEY` rather than the subscription login, since the connectors come with that
login.

## Setting it up

Only with `GOOGLE_WORKSPACE_MCP=true`.

1. Google Cloud console → **APIs & Services → Credentials → Create credentials → OAuth
   client ID**, type **Desktop app**. Enable the Gmail and Calendar APIs.
2. Put the client id/secret in `.env` as `GOOGLE_OAUTH_CLIENT_ID` /
   `GOOGLE_OAUTH_CLIENT_SECRET` (and your address as `USER_GOOGLE_EMAIL`).
3. Run the one-off consent flow:

   ```bash
   uv run jarvis setup-google
   ```

   It starts `uvx workspace-mcp --tools gmail calendar --transport stdio --single-user` once
   and calls a harmless tool, which opens the browser sign-in. Credentials are stored under
   `~/.jarvis/google/` and reused by every subagent afterwards. `jarvis doctor` warns when
   that directory is still empty.

If Google tools start failing inside a task, the stored credentials have most likely
expired: run `jarvis setup-google` again.
