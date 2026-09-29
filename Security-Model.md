# Security model

Jarvis accepts requests by phone and can run commands with your user permissions. This
page summarizes the resulting security model. For the authoritative threat model and
reporting scope, see
[`SECURITY.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md); this
page provides a practical overview.

- **The subagents run as you.** Claude runs with `permission_mode="bypassPermissions"` and
  Codex with its sandbox off, so a task has your full user access to files, repos, and the
  network. Treat "who can reach Jarvis" as "who can run commands on this machine".
- **What the tunnel exposes** is only: `/twilio/voice` (Twilio signature-validated *and*
  caller-allowlisted), `/twilio/status` (signature-validated only — it carries no caller to
  check), `/twilio/media` (needs a one-time, 60-second stream token minted by
  `/twilio/voice` for the same call; a socket that has not presented one within five
  seconds is closed), `/reports/{id}?t=…` (HMAC-signed link, the one sent by SMS when
  `SMS_ENABLED` is on), and `/health`, which is unauthenticated and answers with `ok` plus
  the number of live sessions. FastAPI's interactive docs and `/openapi.json` are switched
  off, so the tunnel does not hand out a list of the routes above.
- **Signature validation cannot be switched off behind the tunnel.** With
  `DEBUG_SKIP_TWILIO_VALIDATION=true` and `PUBLIC_HOST` set, `jarvis serve` refuses to start
  the phone channel and `jarvis doctor` reports a hard failure.
- **Caller ID is spoofable**, so `ALLOWED_CALLERS` is not authentication: anyone who fakes
  an allowed number reaches the voice model. The PIN is what protects the phone.
- **Secrets stay in files only you can read.** Keys and tokens are in
  `~/.config/jarvis/secrets.toml` (0600, in an 0700 directory; keep it out of a dotfiles
  repository), never on a command line, never printed back and never logged. Caller
  numbers are masked to their last four digits wherever they are written down.

## Three levels of trust

Each call has one of three trust levels. Tools require a minimum level:

| Level | What earns it | What it adds |
|---|---|---|
| `NONE` | an inbound call, before the PIN | reading: the standing briefing and the tools that read it back |
| `POSSESSION` | a call Jarvis placed to one of your own numbers | answering the question a task came back with, a call back on that number, marking results as told, a keypad answer to a waiting approval |
| `FULL` | the PIN, given on this call | everything: dispatching work, `recall`, the Slack and email plugins, restarts, settings, and the memory update after the call |

**The PIN is the line between reading and acting.** With `BRIEFING_BEFORE_PIN` on (the
default) a call opens knowing what Jarvis knows: results you have not heard, the memory,
your project names and briefs, and your installed skills, and `list_tasks`,
`get_task_status`, `get_task_result`, and `list_projects` answer without the PIN. This
avoids requiring a PIN for read-only calls, but someone who spoofs an allowed caller ID
could hear that information. Set `BRIEFING_BEFORE_PIN=false` to require the PIN before
sharing the briefing or enabling those four tools.

**Until a PIN exists, none of this information is read aloud**, regardless of the
`BRIEFING_BEFORE_PIN` setting.

**`recall` stays behind the PIN.** The briefing is bounded and curated — `jarvis memory`
shows it and you can prune it. `recall` is an unbounded search the caller steers, over every
transcript Jarvis has written, which makes it unsuitable for access before authentication.

**Possession is a call Jarvis dialled, proved by a token.** The single-use stream token
Jarvis mints for its own outbound call records that it placed the call and which number it
dialled; Twilio's `From`/`To` count for nothing. Possession does not buy starting work,
`recall`, Slack, restarts, or a call to a number chosen during the call — those need the
PIN.

**Voicemail cannot act.** An answering machine can pick up an outbound call and be read a
result, and that is all it gets: before acting on anything *said* at `POSSESSION`, Jarvis
wants one keypress earlier in the same call. When a menu and the PIN both want the keypad,
press **`*`** to give it to the PIN and `*` again to hand it back; `*` is never part of a
PIN or a menu option. Saying the PIN out loud always works too.

**Unauthorized calls cannot change memory.** Jarvis does not run a memory update for a
call that never provided the PIN. It keeps the transcript for auditing, but excludes it
from `recall`.

Of the built-in tools, three answer at every level whatever the setting: `web_search`,
`submit_pin` and `end_session`. A test walks every registered tool, so a new built-in is
gated unless it is added to a list on purpose. Of the plugins, `check_billing` and
`cluster_stats` answer before the PIN too — they read a number and change nothing — while
`send_to_slack` and `check_email` wait for it. A tool of your own waits for the PIN unless
its file says `needs_pin=False`. Announcements follow the same rules: news goes to any
call, and restart confirmations and approval escalations only to a call at `POSSESSION` or
above.

## Plugins and your own tools

Every `.py` file in `DATA_DIR/tools` is code Jarvis imports inside the service at the start
of each call — the four plugins and any tool of your own alike (see [[Custom Tools]]).
What guards them:

- **A file or directory anyone but you could write is refused unread**, because loading it
  runs its code.
- **No tool can take a built-in's name**, so nothing there can stand in for `submit_pin` or
  `dispatch_task`.
- **Each file decides who may hear it.** `needs_pin` defaults to on; a tool that turns it
  off answers anyone who rings, so read what `jarvis tools` says about each one.
- **Only you, at your own terminal, install or remove a plugin.** `jarvis plugins install`
  and `remove` refuse inside a Jarvis task. A subagent can still write into
  `DATA_DIR/tools` as it can write any file of yours, so this is a rule for Jarvis's own
  commands, not a sandbox.
- **A plugin's settings cannot smuggle anything in.** Every value written into its `.toml`
  is validated and quoted first, and `cluster_stats`'s hosts and partitions must be bare
  words, because both reach a remote shell. Its secrets are not in that file at all: they
  stay in `secrets.toml`.
- **`cluster_stats` never opens a connection of its own.** It checks the ControlMaster's
  local socket (`ssh -O check`) first and reads only over that live master, in
  `BatchMode`; a master that is not there is "the login has expired", said once and never
  retried. The remote command is built from constants and allows only `squeue` and
  `sinfo`.

## The PIN

Say it or key it in. Keyed digits never enter the model's transcript, and a spoken PIN is
written into the call log as `[PIN]`. It must be **6 to 8 digits and nothing else**:
`jarvis serve` refuses to start otherwise, and `jarvis doctor` says which rule was broken.

It is not a setting, and nothing can change it once it exists. `jarvis setup` asks for one
at the keyboard; with none set, **the first call may key one in**, twice, and it is written
once to `JARVIS_HOME/pin` in a way the kernel refuses to repeat. After that only `jarvis setup`,
at the keyboard, replaces it, after two explicit yeses. SECURITY.md has
[the accepted risk](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md#setting-the-first-pin-on-the-first-call)
— whoever calls first sets it — and how to avoid it.

**Per call**, three wrong entries end the call, and it stays locked even if the right PIN
arrives afterwards. **Across calls**, every wrong PIN is counted in
`DATA_DIR/pin-failures.json`, which survives a restart:

| Setting | Default | What it does |
|---|---|---|
| `PIN_FAILURE_LIMIT` | 10 | wrong PINs, across all calls, before PIN entry locks |
| `PIN_FAILURE_WINDOW_HOURS` | 24 | how long a wrong PIN is remembered |
| `PIN_LOCKOUT_MINUTES` | 60 | how long PIN entry stays locked |

While it is locked every PIN is refused, the right one included, and nothing resets the
count early. Jarvis tells you once: spoken into a call that has already given the PIN,
posted to Slack while the `send_to_slack` plugin is on, and by text when `SMS_ENABLED` is
on. Someone who can spoof your number can repeatedly
trigger the lockout, but cannot use it to bypass the PIN. If the alert was not you, see
[PIN and brute force](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md#pin-and-brute-force)
for recommended steps. At most `MAX_PHONE_SESSIONS` (2) calls run at once, limiting both
parallel guesses and call costs.

## What Jarvis may change about itself

On a call past the PIN, the voice model's `set_config` can change a few of Jarvis's own
settings — its voice, turn-taking, which model does the work — and so can a subagent running
`jarvis config set` in a task. Only *service-writable* keys; every credential, the PIN, who
may call, `BRIEFING_BEFORE_PIN`, the approval allowlist, spending and retention are
protected, and `jarvis config unlock` cannot free them. A plugin's settings live in its own
file (`DATA_DIR/tools/<name>.toml`), which `set_config` does not reach. It is a rule
Jarvis's own tools obey, not a sandbox: a subagent runs as you and can edit any file of
yours.

The [[approval bridge|The-Approval-Bridge]] is the one path that lets a keypad digit cause
a command to run, and it has its own allowlist, its own kill switch, and a rule that every
failure means "do nothing". Read its page before you install the hook.

## Reporting

A way for a caller without the PIN to act, change anything, or reach a subagent is in
scope, and so is anything that confers possession on a call Jarvis did not place. A caller
*with* the PIN, or content that reaches a subagent you authorized, effectively having a
shell as you is the design. Do not open an issue for a security problem; use the
repository's **Security** tab → *Report a vulnerability*.

## Related

- [[Data and Retention]] — what is written to disk, what leaves the machine, and how to
  delete it.
- [[Assumptions and Deployments]] — the single-owner model.
- [[Troubleshooting]] — what a PIN lockout, a busy line and a refused `serve` look like.

---

See the repository's `SECURITY.md` and the `CLAUDE.md` section *Trust has three levels*
for the authoritative security policy.
