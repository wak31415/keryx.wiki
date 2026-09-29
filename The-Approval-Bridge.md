# The approval bridge

The approval bridge lets you respond by phone when Claude Code is waiting for input and
you are away from the keyboard. After five minutes, Jarvis calls you, reads the question,
and accepts your answer through the keypad.

This feature is optional and remains disabled until you install its hook. If the bridge
fails, the original prompt stays on screen and no action is taken.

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

Unless the keypad response reaches step 7, the hook returns no answer and the prompt
continues waiting on screen. The sections below explain the safeguards at each step.

## Installing it

```bash
scripts/install-claude-hook.sh              # add the hook to ~/.claude/settings.json
scripts/install-claude-hook.sh --uninstall  # take it out again
```

The installer copies `scripts/claude_hooks/jarvis_approval.py` into `~/.claude/hooks/` and
merges the hook entries into `~/.claude/settings.json`, backing the file up first and
leaving any hooks you already have alone. If you keep the Claude CLI's files elsewhere with
`CLAUDE_CONFIG_DIR`, it uses that directory instead of `~/.claude`. It writes `STATE_DIR` as the service
resolves it (`jarvis config path`) into the hook's command, so run it again if you move that. Nothing else is needed:
`APPROVALS_ENABLED` defaults to on, and Jarvis binds the socket when it starts.

The installer copies the hook instead of linking it, preventing edits in a working checkout
from changing an active session. **Run the installer again after pulling changes to
`scripts/claude_hooks/`.** Jarvis rejects requests from outdated hooks that do not report
whether they trimmed the request. It logs a warning, and the original prompt continues
waiting on screen.

## Why a Unix socket and never an HTTP route

`cloudflared` puts the whole of port 8080 on the public internet. An `/approvals` endpoint
would be reachable by anyone who found the hostname, and it would be the one endpoint that
can run commands. The bridge listens on `approvals.sock` under `STATE_DIR` at mode 0600
instead, which is unreachable through the tunnel by construction — and filesystem permissions are
the right authorization for something whose only legitimate client is a process already
running as you.

## Command policy

A `PermissionRequest` hook that returns `allow` appears to skip the CLI's own re-check of
`permissions.deny`, so `policy.py` is the primary control for keypad approvals. It uses a
small allowlist plus a denylist for items such as `.env`, `.ssh/`, `sudo`, `curl`, and
key-like strings. Anything not explicitly allowed remains on screen for manual approval.
**Adding to the allowlist expands what the phone keypad can execute.** Document the reason
for every addition.

This protects against untrusted text in issues, pull requests, or web pages influencing a
Claude Code session while you are away. The policy ensures that the phone reads the full
command that will run.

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

## Keypad confirmation

The voice model's `answer_approval` tool can only read the question and present the menu.
`ApprovalBroker.digit` is the only component that can approve a tool call. Unrecognized
keys cause the menu to repeat rather than approve an action. Approval is available only on
a call authorized by the PIN or on the escalation call Jarvis placed to your number (see
[[Security Model]]). To enter the PIN while an approval menu is active, press `*` to switch
the keypad to PIN entry, then press `*` again to return to the menu.

## Failure behavior

Broker down, socket missing, Twilio broken, call unanswered, malformed reply, hook crash:
all of these leave the prompt unchanged on screen. Errors never approve an action.
Keyboard input takes priority. If an eligible prompt arrives during a call that could
answer it — one where the PIN was given, or one Jarvis placed to your number — Jarvis
announces it in that call instead of placing a second one; otherwise it calls you
separately.

The bridge verifies that a prompt is still pending before it calls and again before it
applies a response. `PostToolUse`, `PermissionDenied`, `Stop`, and `SessionEnd` cancel
the escalation when you have already handled the prompt at the keyboard.

## Turning it off

```bash
uv run jarvis approvals              # the audit trail: what it escalated and what happened
uv run jarvis approvals --limit 5
uv run jarvis approvals --disable    # kill switch, effective on the next prompt
uv run jarvis approvals --enable
```

The kill switch is stored in a file and checked on every request, so disabling it does not
require a restart. `jarvis config set APPROVALS_ENABLED false` disables the bridge at
startup instead. In that mode Jarvis does not create the approval socket, which is also the
default behavior on machines where the hook was never installed.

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

The authoritative design decisions are in the repository's `CLAUDE.md` under *The
approval bridge runs the other way*. Please report any discrepancy in this page.
