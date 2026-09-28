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
        P->>J: one keypad digit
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
leaving any hooks you already have alone. It writes `STATE_DIR` as the service
resolves it (`jarvis config path`) into the hook's command, so run it again if you move that. Nothing else is needed:
`APPROVALS_ENABLED` defaults to on, and Jarvis binds the socket when it starts.

It is a copy, not a link, so that a checkout several agents are editing cannot change the
hook under a live session. The price is that **you re-run the installer after pulling a
change to `scripts/claude_hooks/`**. An out-of-date copy is not trusted: Jarvis refuses
any request from a hook that does not say whether it trimmed that request, logs a warning
that names the installer, and the prompt waits on your screen, the same as with no bridge
at all.

## Why a Unix socket and never an HTTP route

`cloudflared` puts the whole of port 8080 on the public internet. An `/approvals` endpoint
would be reachable by anyone who found the hostname, and it would be the one endpoint that
can run commands. The bridge listens on `approvals.sock` under `STATE_DIR` at mode 0600
instead, which is unreachable through the tunnel by construction — and filesystem permissions are
the right authorization for something whose only legitimate client is a process already
running as you.

## `policy.py` is an allowlist, and it is the primary control

A `PermissionRequest` hook that returns `allow` appears to skip the CLI's own re-check of
`permissions.deny`, so nothing downstream is protecting you: whatever `classify` calls
eligible is exactly what a keypad digit can run. So it is an allowlist, it starts small, and
a blunt denylist (`.env`, `.ssh/`, `sudo`, `curl`, key-shaped strings, …) wins over all of
it. Anything not explicitly named comes back ineligible, the hook says nothing, and the
prompt just waits on your screen as it always did. **Widening the list widens what a
phone keypad can execute**, and the rule is to say why in the commit.

The threat it is built against is not you. It is text that reaches a Claude Code session
while you are away, such as an issue, a pull request or a web page, and talks the session
into asking for something. Everything below is there so that what you hear on the phone
is the whole of what will run.

### It decides on exactly what will run, or not at all

- **The raw command.** Control characters (newline, carriage return, NUL, tab, the other
  C0 and C1 controls, DEL) and invisible or line-breaking Unicode are refused *before*
  anything is normalised. So are `&`, `|`, `;`, a backtick, `$(`, `>` and `<`, quoted or
  not. Normalising first is how a newline could become a space: read out as one harmless
  line, and run as two commands.
- **The argv the shell will build.** The command is parsed with a small subset of shell
  syntax that bash and zsh agree on: plain words, `'single quotes'`, and `"double quotes"`
  with nothing inside that the shell would expand. A `$variable`, a glob, `~`, `{a,b}`, a
  backslash, `#`, a leading `=` or `''` is refused rather than guessed at.
- **The whole request.** The hook trims every string to 4096 characters before sending it
  (so a file's contents never cross the socket) and says whether it had to. A trimmed
  request is never eligible, because the CLI runs the original — and the part past the cut
  is exactly where something could hide.
- **Read back whole.** An approval whose spoken sentence would run past 180 characters is
  refused, not shortened. A question can still be shortened, because answering one runs
  nothing, but an option label longer than 40 characters is refused, because the label is
  the answer Claude receives.

### What the default allows

`APPROVAL_BASH_ALLOW` defaults to `git push,git commit`. Each entry matches a command
**word for word**. Only these two entries accept arguments, and only the arguments below.
Options must be spelled in full, because git reads `--mirr` as `--mirror`:

| Command | May carry | Refused, among everything else |
|---|---|---|
| `git push` | `-u`/`--set-upstream`, `-q`/`--quiet`, `-v`/`--verbose`, `-n`/`--dry-run`; a remote **name**; plain branch or tag names | a URL, `host:path` or path as the remote; `+ref` (force); `:ref` (delete); `src:dst`; globs; `--force*`, `-f`, `--delete`/`-d`, `--mirror`, `--all`, `--tags`, `--prune`, `--repo`, `--receive-pack`/`--exec`, `-o`/`--push-option`, `--no-verify` |
| `git commit` | `-m`/`--message`, `-a`/`--all`, `-q`/`--quiet`; pathspecs | `-F`/`--file` and `-t`/`--template` (they read a file from anywhere into a commit a push then sends away), `-n`/`--no-verify` (skips the hooks that check a commit), `--amend`, `-C`/`-c`, `--author`, `--pathspec-from-file` |

Any other command you add runs exactly as you wrote it, or not at all: `make test` does not
allow `make test DESTDIR=/`.

A remote name that is not a configured remote is read by git as a directory next to the
repository, so the push stays on your machine. The policy reads no files, so it does not
look in `.git/config`.

**No test runner by default.** A test run executes the working tree: every test file,
`conftest.py`, and whatever plugins and `addopts` your config names, and `uv run` also
syncs, and can build, the project first. The working tree is what the session writes all
day, often without asking. "Claude wants to run: pytest" is the most harmless sentence you
could hear, and it says nothing about that. You can still add `pytest` to
`APPROVAL_BASH_ALLOW` yourself, and it then matches exactly `pytest`.

A `Bash` request that sets `dangerouslyDisableSandbox`, or carries a field the policy does
not know, is never eligible. Neither shows up in what you hear.

### File writes

A `Write`/`Edit`/`MultiEdit`/`NotebookEdit` is eligible only inside `APPROVAL_ROOTS`
(blank means `PROJECTS_ROOT` plus every project in `PROJECTS`; a `PROJECTS_ROOT` that does
not exist contains nothing, and `DATA_DIR/workspace` is never a root). The check uses the resolved
path, so `..` and symlinks cannot walk out. It is read back with its path within the
project, such as "create the file .github/workflows/deploy.yml, in myproject", not just
`deploy.yml`.

A write is never eligible if any part of its path is `.git`, `.claude` or `.mcp.json`
(ignoring case). Git runs `.git/hooks` and obeys `.git/config` (`core.fsmonitor`,
`core.hooksPath`, the remote's URL) on the very `git commit` and `git push` a keypad may
approve next. The Claude CLI applies a project's `.claude/settings*.json` hooks and
permissions and starts `.mcp.json` servers on its own. The one exception is
`.claude/worktrees/<name>/…`, where Claude Code keeps its worktrees. The source files in a
worktree are ordinary, but the worktree's own `.git` and `.claude` are still refused.

## The keypad decides, never the transcription

The voice model's `answer_approval` tool cannot answer anything — the most it does is read
the question out and put a menu in its own mouth. `ApprovalBroker.digit` is the only thing
in Jarvis that can approve a tool call, and an unrecognised key re-asks rather than
agreeing. It is reachable only from a call that has proved something: one that has given
the PIN, or the escalation call itself, which Jarvis placed to your own number — reaching
that phone means holding it, so the digit needs no PIN first (see [[Security Model]]). If
you want the PIN on that call while a menu is up, press `*` to give the keypad to the PIN
and `*` again to hand it back. A television in the background cannot press a key.

## Failure is always "do nothing"

Broker down, socket missing, Twilio broken, call unanswered, malformed reply, hook crash:
every one of them ends with the hook printing nothing, which leaves the ordinary on-screen
prompt exactly as it is. There is no path through this code where an error approves
something. Answering at the keyboard always wins, and a prompt that arrives while you are
already on a call that could answer it is announced into that call rather than ringing
you a second time. A call that has proved nothing is never told; the bridge rings you
instead.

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
you would otherwise have to ask about. `jarvis config set APPROVALS_ENABLED false` turns the
whole bridge off at startup instead, and then the socket is never bound, which is exactly what the hook
finds on a machine that never opted in.

## Tuning

| Setting | Default | What it does |
|---|---|---|
| `APPROVAL_ESCALATE_SECONDS` | 300 | how long a prompt waits on screen before it rings |
| `APPROVAL_CALL_WINDOW_SECONDS` | 240 | how long the hook keeps waiting after that |
| `APPROVAL_MAX_PER_HOUR` | 4 | calls per hour — a bridge that rings ten times a day gets muted, and then is not there for the one that mattered |
| `APPROVAL_QUIET_HOURS` | unset | `HH:MM-HH:MM`, local time: when it never rings at all |
| `APPROVAL_BASH_ALLOW` | `git push,git commit` | the only shell commands a keypad may run; read *What the default allows* above before adding one |
| `APPROVAL_ROOTS` | unset | where a file may be written by phone; blank is `PROJECTS_ROOT` plus every project in `PROJECTS` |

Quiet hours are the *host's* local time, compared against a naive `datetime.now()`. See
[[Assumptions and Deployments]] for what that means on a machine in another region.

---

The rulings above are held in the design spec, §5, at
`docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in the repository. Where
this page and the spec disagree, the spec is right and this page is a bug.
