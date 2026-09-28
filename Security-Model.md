# Security model

Jarvis puts a phone number in front of a shell that runs as you. Most of what follows
falls out of that one sentence. The threat model of record, and what is in scope for a
report, is
[`SECURITY.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md); this
page is the working summary.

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

A call has one of three, and every tool asks for "at least this much":

| Level | What earns it | What it adds |
|---|---|---|
| `NONE` | an inbound call, before the PIN | reading: the standing briefing and the tools that read it back |
| `POSSESSION` | a call Jarvis placed to one of your own numbers | answering the question a task came back with, a call back on that number, marking results as told, a keypad answer to a waiting approval |
| `FULL` | the PIN, given on this call | everything: dispatching work, `recall`, Slack, restarts, settings, and the memory update after the call |

**The PIN is the line between reading and acting.** With `BRIEFING_BEFORE_PIN` on (the
default) a call opens knowing what Jarvis knows: results you have not heard, the memory,
your project names and briefs, and your installed skills, and `list_tasks`,
`get_task_status`, `get_task_result` and `list_projects` answer without the PIN. Gating
those reads bought nothing against the attacker who matters — someone with your machine
already has `~/.config/jarvis` — and charged a keypad entry to every call. The accepted cost is
that a caller who spoofs your number hears it. `BRIEFING_BEFORE_PIN=false` holds all of it
back until the PIN, and puts those four tools back behind it.

**Until a PIN exists, none of it is read out**, whatever the setting says: with no keypad
entry to trade against, an allowed caller would hear the memory on every call for ever.

**`recall` stays behind the PIN.** The briefing is bounded and curated — `jarvis memory`
shows it and you can prune it. `recall` is an unbounded search the caller steers, over every
transcript Jarvis has written, and it is the one thing on the phone a spoofer could mine.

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

**Nothing an unauthorized call does outlives it.** No memory update runs for a call that
never gave the PIN, so it can read the memory and never rewrite it: hearing what Jarvis
believes is recoverable, editing it is not. Its transcript is kept as the record of what
was tried, and `recall` never reads it back.

Five tools answer at every level whatever the setting: `check_billing` and
`cluster_stats`, which read nothing of yours and change nothing; `web_search`; and
`submit_pin` and `end_session`. A test walks every registered tool, so a new one is gated
unless it is added to a list on purpose. Announcements follow the same rules: news goes to
any call, and restart confirmations and approval escalations only to a call at `POSSESSION`
or above.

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
count early — so a guesser gets about one guess an hour. You are told once, into a call that
has given the PIN, on Slack if it is set up, and by text only with `SMS_ENABLED` on. **The
price** is that anyone who can spoof your number can keep your PIN locked; that is
deliberate, because a lock can be waited out and a guessed PIN cannot be taken back. If the
alert was not you, see
[PIN and brute force](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md#pin-and-brute-force)
for what to do. At most `MAX_PHONE_SESSIONS` (2) calls run at once, which caps parallel
guessing as well as the bill.

## What Jarvis may change about itself

On a call past the PIN, the voice model's `set_config` can change a few of Jarvis's own
settings — its voice, turn-taking, which model does the work — and so can a subagent running
`jarvis config set` in a task. Only *service-writable* keys; every credential, the PIN, who
may call, `BRIEFING_BEFORE_PIN`, the approval allowlist, spending and retention are
protected, and `jarvis config unlock` cannot free them. It is a rule Jarvis's own tools
obey, not a sandbox: a subagent runs as you and can edit any file of yours.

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

Held in the design spec, §5, with the PIN rules at §3.3, at
`docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md`, and in the repository's
`CLAUDE.md` under *Trust has three levels*.
