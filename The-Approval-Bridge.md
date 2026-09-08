# The approval bridge

Everything else in Jarvis carries a result *outwards* from work you asked for. This one
runs the other way. A Claude Code session on your own screen has stopped and is asking
*you* something — "may I run this?", "which of these three?" — and you are not at the
keyboard. Five minutes later, Jarvis rings you about it, reads the question out, and lets
you answer on the keypad.

It is optional, it is off on any machine that never installs the hook, and every way it
can go wrong ends with the prompt sitting on your screen exactly as it would have anyway.

```mermaid
sequenceDiagram
    autonumber
    participant CC as Claude Code
    participant H as The hook
    participant J as Jarvis
    participant P as Your phone

    CC->>H: about to put a prompt on screen
    H->>J: hands it over, then blocks
    Note over CC,H: the prompt is drawn exactly as it always was
    alt you answer at the keyboard
        CC-->>H: PostToolUse / Stop
        H-->>CC: prints nothing — the keyboard always wins
    else five minutes pass
        J->>J: classify() — allowlist, denylist,<br/>quiet hours, rate limit
        J->>P: rings, reads it out, offers a menu
        P->>J: PIN, then one keypad digit
        J->>J: is it still pending?
        J-->>H: the verdict
        H-->>CC: allow or deny
    end
```

Every branch that is not step 7 ends the same way — the hook prints nothing and the prompt
waits on your screen. That is the whole safety story, and the rest of this page is why each
step is where it is.

## Installing it

```bash
scripts/install-claude-hook.sh              # add the hook to ~/.claude/settings.json
scripts/install-claude-hook.sh --uninstall  # take it out again
```

The installer copies `scripts/claude_hooks/jarvis_approval.py` into `~/.claude/hooks/` and
merges the hook entries into `~/.claude/settings.json`, backing the file up first and
leaving any hooks you already have alone. Nothing else is needed: `APPROVALS_ENABLED`
defaults to on, and Jarvis binds the socket when it starts.

## Why a Unix socket and never an HTTP route

`cloudflared` puts the whole of port 8080 on the public internet. An `/approvals` endpoint
would be reachable by anyone who found the hostname, and it would be the one endpoint that
can run commands. The bridge listens on `~/.jarvis/approvals.sock` at mode 0600 instead,
which is unreachable through the tunnel by construction — and filesystem permissions are
the right authorization for something whose only legitimate client is a process already
running as you.

## `policy.py` is an allowlist, and it is the primary control

A `PermissionRequest` hook that returns `allow` appears to skip the CLI's own re-check of
`permissions.deny`, so nothing downstream is protecting you: whatever `classify` calls
eligible is exactly what a keypad digit can run. It starts small — `APPROVAL_BASH_ALLOW`
defaults to `git push`, `git commit`, `pytest`, `uv run pytest`, matched as whole-word
prefixes of a command with no chaining, redirection or shell metacharacters in it, and file
writes only inside `APPROVAL_ROOTS` — and a blunt denylist (`.env`, `.ssh/`, `sudo`,
`curl`, key-shaped strings, …) wins over all of it. Anything not explicitly named comes
back ineligible, the hook says nothing, and the prompt just waits on your screen as it
always did. **Widening that list widens what a phone keypad can execute**; the ruling is to
say why in the commit.

## The keypad decides, never the transcription

The voice model's `answer_approval` tool cannot answer anything — the most it does is read
the question out and put a menu in its own mouth. `ApprovalBroker.digit` is the only thing
in Jarvis that can approve a tool call, it is reachable only after the PIN, and an
unrecognised key re-asks rather than agreeing. A television in the background cannot press
a key.

## Failure is always "do nothing"

Broker down, socket missing, Twilio broken, call unanswered, malformed reply, hook crash:
every one of them ends with the hook printing nothing, which leaves the ordinary on-screen
prompt exactly as it is. There is no path through this code where an error approves
something. Answering at the keyboard always wins, and a prompt that arrives while you are
already on the phone is announced into that call rather than ringing you a second time.

Pending is a fact to be re-checked rather than assumed. The hook is not killed when you
answer at the keyboard, so `PostToolUse`, `PermissionDenied`, `Stop` and `SessionEnd` all
cancel the escalation, and whether a prompt is still pending is read again before dialling
and again before any verdict is applied.

## Turning it off

```bash
uv run jarvis approvals              # the audit trail: what it escalated and what happened
uv run jarvis approvals --limit 5
uv run jarvis approvals --disable    # kill switch, effective on the next prompt
uv run jarvis approvals --enable
```

The switch is a file rather than a setting, deliberately: it is re-read on every request,
so it needs no restart — and it still works when the thing you want to stop is the thing
you would otherwise have to ask about. `APPROVALS_ENABLED=false` turns the whole bridge off
at startup instead, and then the socket is never bound, which is exactly what the hook
finds on a machine that never opted in.

## Tuning

| Setting | Default | What it does |
|---|---|---|
| `APPROVAL_ESCALATE_SECONDS` | 300 | how long a prompt waits on screen before it rings |
| `APPROVAL_CALL_WINDOW_SECONDS` | 240 | how long the hook keeps waiting after that |
| `APPROVAL_MAX_PER_HOUR` | 4 | calls per hour — a bridge that rings ten times a day gets muted, and then is not there for the one that mattered |
| `APPROVAL_QUIET_HOURS` | unset | `HH:MM-HH:MM`, local time: when it never rings at all |

Quiet hours are the *host's* local time, compared against a naive `datetime.now()`. See
[[Assumptions and Deployments]] for what that means on a machine in another region.

---

The rulings above are held in the design spec, §5, at
`docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in the repository. Where
this page and the spec disagree, the spec is right and this page is a bug.
