# Security model

Jarvis puts a phone number in front of a shell that runs as you. Most of what follows
falls out of that one sentence.

- **The subagents run as you.** They use `permission_mode="bypassPermissions"`, so a task
  has your full user access to files, repos, and the network. Treat "who can reach Jarvis"
  as "who can run commands on this machine".
- **What the tunnel exposes** is only: `/twilio/voice` (Twilio signature-validated *and*
  caller-allowlisted), `/twilio/status` (signature-validated only — it carries no caller to
  check), `/twilio/media` (needs a one-time, 60-second stream token minted by
  `/twilio/voice` for the same call; a socket that has not presented one within five
  seconds is closed), `/reports/{id}?t=…` (HMAC-signed link, the one sent by SMS when
  `SMS_ENABLED` is on), and `/health`, which is unauthenticated and answers with `ok` plus
  the number of live sessions. Nothing else is served: FastAPI's interactive docs and its
  `/openapi.json` schema are both switched off, so the tunnel does not hand out a list of
  the routes above.
- **Signature validation cannot be switched off behind the tunnel.** With
  `DEBUG_SKIP_TWILIO_VALIDATION=true` and `PUBLIC_HOST` set, `jarvis serve` refuses to start
  the phone channel and `jarvis doctor` reports a hard failure: without the check, anyone
  who can reach the tunnel could pose as Twilio and key PINs in at machine speed.
- **Caller ID is spoofable**, so the allowlist is not authentication. Anyone who fakes an
  allowed number reaches the voice model, and the source being public makes that cheap.
  The PIN is what protects the phone — see below. Keep `ALLOWED_CALLERS` tight and leave
  `JARVIS_PIN` set.
- **No more than `MAX_PHONE_SESSIONS` phone calls run at once** (two by default). A call
  past that hears that the line is busy and never reaches the model, which caps parallel
  PIN guessing as well as the realtime bill.
- Secrets are never logged, and the report signing secret is either `REPORT_SECRET` or a
  random one persisted at `~/.jarvis/report_secret` with mode 600. Caller phone numbers are
  masked to their last four digits everywhere they are written down.

## The PIN

On the phone, almost everything is refused until you authorize: say the PIN or key it in on
the keypad. Keyed digits are collected in the session and never enter the model transcript,
and a spoken PIN is written into the call log as `[PIN]`. Local sessions are pre-authorized
— see [the wake word](#the-wake-word-has-no-pin) below for what that means.

`JARVIS_PIN` must be **6 to 8 digits and nothing else**, and that is enforced rather than
advised: `jarvis serve` refuses to start on anything else, and `jarvis doctor` says which
rule was broken. Digits because it is keyed on a phone keypad — a PIN with a letter in it
could never have been entered — and six at minimum because this is the only thing between
somebody who has spoofed your caller ID and a subagent running as you. Leaving it unset is
still allowed and means something different: no PIN, so everything that needs one is
simply refused over the phone.

**Per call**, three wrong entries, spoken or keyed, end the call, and the call **stays
locked even if the right PIN arrives afterwards** — there is no fourth guess to be had by
talking faster. The comparison is `hmac.compare_digest`, so a wrong PIN takes the same time
as a right one.

## Wrong PINs across calls

A per-call limit alone is worth little, because a call is cheap to make again: three
guesses a call is roughly 167,000 calls for a 6-digit PIN. So every wrong PIN on every call
is also counted in `pin-failures.json` under `DATA_DIR` (`~/.jarvis` by default), which
survives a restart:

| Setting | Default | What it does |
|---|---|---|
| `PIN_FAILURE_LIMIT` | 10 | wrong PINs, across all calls, before PIN entry locks |
| `PIN_FAILURE_WINDOW_HOURS` | 24 | how long a wrong PIN is remembered |
| `PIN_LOCKOUT_MINUTES` | 60 | how long PIN entry stays locked |

- While it is locked, **every PIN is refused, the right one included**, before it is
  compared. Jarvis says so in one sentence and ends the call.
- **Nothing resets the count early** — not the lock lifting, not a right PIN. Past the
  limit, each further wrong PIN inside the window locks it again, so a caller who keeps
  guessing gets about one guess an hour: roughly 24 a day, which puts a 6-digit PIN decades
  away. (A right PIN that reset the count would let each of your own calls hand a guesser a
  fresh ten.)
- **You are told once** when it first locks, and again only if it is still locking a full
  window later: spoken into a call that has already given the PIN (never the call doing
  the guessing), posted to Slack if a Slack app is set up, and texted only if `SMS_ENABLED`
  is on.
- **An unreadable count file** is treated as a lock that began when it was found: one
  cooldown, and never longer. A *missing* file is a fresh start.

**The price.** Anyone who can spoof an allowed number can also keep *your* PIN locked, by
spending one wrong guess an hour. That is deliberate: a lock can be waited out or cleared,
a guessed PIN cannot be taken back. While it is locked, calls still connect and anything
that needs no PIN still answers; the wake word and the terminal are unaffected. If the
alert was not you: change `JARVIS_PIN`, take the spoofed number out of `ALLOWED_CALLERS`
for a while, and clear the lock by stopping Jarvis, deleting `pin-failures.json` and
starting it again. Raising `PIN_FAILURE_LIMIT` makes you harder to lock out and the PIN
proportionally easier to guess. `SECURITY.md` in the repository has the full reasoning,
and the gaps that are known and not yet closed.

## Before the PIN, the phone gets nothing

The PIN is not only the gate on dispatching work. The rule the code holds is: **on the
phone, before the PIN, nothing private is read out, nothing is announced into the call, and
nothing the caller says or does outlives the call.**

- **Nothing private is read out.** A phone call opens without what Jarvis remembers,
  without the results you have not heard, and without your project names, project briefs
  and installed skills. All of it reaches the call the moment the PIN is accepted, so key
  it in at the top of a call to hear what landed while you were away. The tools that read
  your tasks, past calls, projects or the prompts waiting on your screen answer
  `pin_required` until then.
- **Nothing is announced into the call.** Finished tasks, restart confirmations and
  approval escalations are spoken only into a call past the PIN. A refused announcement was
  never a delivery: the call-back you asked for is still placed, and an approval still
  rings you.
- **Nothing outlives the call.** No memory update is written for it, no result can be
  marked as heard, no call-back (or note for one) can be arranged, and nothing is sent to
  Slack. Its transcript stays on disk as the record of what was tried, but it is marked as
  never authorized and `recall` never searches it.
- **Calls Jarvis places itself** — a call-back, a restart's confirmation, an approval
  escalation — go to your own number or one named by a caller past the PIN, and open with
  the reason for the call before any PIN. Such a call may record that it told you the one
  result it opened with; anything more still needs the PIN.

## What the PIN does not gate

Five tools answer without it: `check_billing` and `cluster_stats`, which cannot change
anything and read nothing of yours (asking what a number is should not need a PIN);
`web_search`, which only reads the web; and `submit_pin` and `end_session`, which are how a
call gets past the PIN or off the line. Everything else is gated, and a test walks every
registered tool so that a new one is gated unless it is added to that list on purpose.

The [[approval bridge|The-Approval-Bridge]] is the one path that lets a keypad digit cause
a command to run, and it has its own allowlist, its own kill switch, and a rule that every
failure means "do nothing". Its page is worth reading before you install the hook.

## The wake word has no PIN

A local session is authorized from its first word, on the ruling that whoever can speak in
the room is you. Take that literally: anything that reaches the Mac's microphone and says
"hey jarvis" — a video call, a video, a phone on speaker, a television — gets a session
that can dispatch work running as you, with no PIN. That is a property of the design,
documented rather than hidden. If the machine's microphone hears rooms or audio you do not
control, serve with `--no-wakeword`.

## What is and is not a vulnerability

In scope: anything that gets a caller who has not given the PIN a private fact, an
announcement, or a change that persists past the call. That includes the **memory
writer**, a `bypassPermissions` subagent whose whole input is a call's transcript, and which
runs only for calls that were authorized. A way to authorize a *phone* session without the
PIN is very much in scope.

Out of scope, because it is the design: **a caller with the PIN, or any content that
reaches a subagent, effectively has a shell as you.** Subagents act on what they read — a
transcript, an email, a web page, a file in a repository — so prompt injection into a task
you authorized is inherent. A way for untrusted content to reach a subagent *without* the
PIN is not, and is worth a report. Sound reaching the microphone and being obeyed is the
wake-word ruling above working as written.

## Related

- [[Data and Retention]] — what is written to disk, what leaves the machine, and how to
  delete it.
- [[Assumptions and Deployments]] — the single-owner model and the other places one
  person's deployment shows through.
- [[Troubleshooting]] — what a PIN lockout, a busy line and a refused `serve` look like.
- `SECURITY.md` in the repository — the threat model above, what is in scope for a report,
  and how to send one. Do not open an issue for a security problem; use the repository's
  **Security** tab → *Report a vulnerability*.

---

Held in the design spec, §5, with the PIN rules at §3.3 (including *Before the PIN, the
phone gets nothing*), at `docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in
the repository.
