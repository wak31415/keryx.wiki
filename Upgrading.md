To upgrade Keryx:

1. Pull the new version in your checkout: `git pull`.
2. Run `uv run keryx doctor`. It reports anything an older install left behind that the new
   version won't use.
3. Take the steps in the sections below that apply to your install.
4. Restart the service so that it loads the new code: `uv run keryx restart`. If you ran
   `keryx migrate`, it has already restarted a running service.

Two installers copy files out of the checkout, so run them again when those files change:

- If `ops/` changed, run `scripts/install-systemd.sh` or `scripts/install-launchd.sh`
  again. See [[Running as a Service]].
- If `scripts/claude_hooks/` changed, run `scripts/install-claude-hook.sh` again. Keryx
  refuses requests from an outdated hook, so the prompt waits on screen and the phone
  never rings. See [[The Approval Bridge]].

## From Jarvis to Keryx

The service was called Jarvis until 2026-09-29. If your install dates from before then,
`keryx serve` refuses to start with a message that a directory "still holds Keryx's files
from when it was Jarvis". To move the install:

1. Go to the checkout the service runs from.
2. See what will move: `uv run keryx migrate --dry-run`.
3. Run `uv run keryx migrate`.

The migration stops `jarvis.service` and moves each old directory (`~/.config/jarvis` and
its siblings) whole. It then retires the old unit, installs `keryx.service` and the
approval hook, and starts the service again if it was running. It keeps the Cloudflare
tunnel you've been running. Nothing is deleted, and it's safe to run twice. A conflict
stops it before anything is touched.

A few things to know:

- If `JARVIS_HOME` is set in your environment, rename it to `KERYX_HOME`. Keryx refuses
  to start while `JARVIS_HOME` is set.
- A task that ran in the old workspace loses its Claude session. A follow-up to it starts
  afresh.
- For one release, Keryx still reads the old names `JARVIS_PIN` and `JARVIS_CHECKOUT`, and
  a project's `.jarvis-brief.md`. A leftover `jarvis` command tells you to run
  `keryx migrate`.

## The assistant's name

The assistant on the phone is now called Lyra by default, so an upgraded install answers
as Lyra. To keep the old name and voice, run:

```bash
uv run keryx config set ASSISTANT_NAME Jarvis
```

## Plugins

Slack, email answers, billing, and cluster stats used to be configured with settings such
as `CLUSTERS`, `SLACK_CHANNEL_ID`, and `BILLING_MONTHLY_BUDGET`. They're plugins now, and
nothing reads those settings. Until you move them, none of the four tools is offered, and
PIN-lockout alerts no longer reach Slack.

`keryx doctor` lists any that are still in `config.toml` under *retired settings*, and
`keryx serve` logs them at startup. To move them:

1. Run `uv run keryx plugins install --from-settings`. It moves the old settings into the
   plugins' own files, and turns on every plugin that was offered before. You can also do
   this in `keryx setup` → Plugins.
2. Restart the service.

Secrets such as `SLACK_BOT_TOKEN`, `OPENAI_ADMIN_KEY`, and `ANTHROPIC_ADMIN_KEY` stay in
`secrets.toml`.

## Demo mode

`keryx serve --demo` replaces `--fake-agents`, and the `DEMO_MODE` setting replaces
`FAKE_AGENTS`. The old flag and setting still work for one release.

## Related

- [[Setup]] — installing Keryx from scratch.
- [[Troubleshooting]] — when `keryx doctor` isn't enough.
