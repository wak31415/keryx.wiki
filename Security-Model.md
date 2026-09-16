# Security model

Jarvis puts a phone number in front of a shell that runs as you. Most of what follows
falls out of that one sentence.

- **The subagents run as you.** They use `permission_mode="bypassPermissions"`, so a task
  has your full user access to files, repos, and the network. Treat "who can reach Jarvis"
  as "who can run commands on this machine".
- **What the tunnel exposes** is only: `/twilio/voice` (Twilio signature-validated *and*
  caller-allowlisted), `/twilio/status` (signature-validated only — it carries no caller to
  check), `/twilio/media` (needs a one-time, 60-second stream token minted by
  `/twilio/voice` for the same call), `/reports/{id}?t=…` (HMAC-signed link, the one you
  get by SMS), and `/health`, which is unauthenticated and answers with `ok` plus the
  number of live sessions. Nothing else is served: FastAPI's interactive docs and its
  `/openapi.json` schema are both switched off, so the tunnel does not hand out a list of
  the routes above.
- **Caller ID is spoofable**, so the allowlist alone is not a gate. The PIN is what
  actually protects dispatching on the phone — see below. Keep `ALLOWED_CALLERS` tight and
  leave `JARVIS_PIN` set.
- Secrets are never logged, and the report signing secret is either `REPORT_SECRET` or a
  random one persisted at `~/.jarvis/report_secret` with mode 600. Caller phone numbers are
  masked to their last four digits everywhere they are written down.

## The PIN

On the phone, dispatching anything is refused until you authorize: say the PIN or key it in
on the keypad. Keyed digits are collected in the session and never enter the model
transcript. Local sessions are pre-authorized — you are already at the machine.

`JARVIS_PIN` must be **6 to 8 digits and nothing else**, and that is enforced rather than
advised: `jarvis serve` refuses to start on anything else, and `jarvis doctor` says which
rule was broken. Digits because it is keyed on a phone keypad — a PIN with a letter in it
could never have been entered — and six at minimum because this is the only thing between
somebody who has spoofed your caller ID and a subagent running as you. Leaving it unset is
still allowed and means something different: no PIN, so every dispatch from the phone is
simply refused.

Three wrong entries end the call, and the session **stays locked even if the right PIN
arrives afterwards** — there is no fourth guess to be had by talking faster. The comparison
is `hmac.compare_digest`, so a wrong PIN takes the same time as a right one.

## What the PIN does not gate

Two tools are deliberately outside it: `check_billing` and `cluster_stats`. Neither can
change anything, and asking what a number is should not need a PIN. Everything that can
change something is gated, including every dispatch.

The [[approval bridge|The-Approval-Bridge]] is the one path that lets a keypad digit cause
a command to run, and it has its own allowlist, its own kill switch, and a rule that every
failure means "do nothing". Its page is worth reading before you install the hook.

## Related

- [[Data and Retention]] — what is written to disk, what leaves the machine, and how to
  delete it.
- [[Assumptions and Deployments]] — the single-owner model and the other places one
  person's deployment shows through.
- `SECURITY.md` in the repository — what is in scope for a report and how to send one. Do
  not open an issue for a security problem; use the repository's **Security** tab →
  *Report a vulnerability*.

---

Held in the design spec, §5, with the PIN rules at §3.3, at
`docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in the repository.
