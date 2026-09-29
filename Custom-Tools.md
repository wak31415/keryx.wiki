# Custom tools

A custom tool is a Python file that gives the voice model a new ability it can use during
the call. For example, it could check the tide, read out a countdown, or check a device on
your network. It answers in the second or two before a silence gets awkward, where a
dispatched task would take half a minute. For anything that can wait, a task is still the
better choice. See
[One routing decision](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/tools.md#one-routing-decision).

A custom tool belongs to you, not to Jarvis. It is stored with your data, is not committed
to the repository, and is not included when someone else clones Jarvis. The plugins are
custom tools of the same kind (see [below](#plugins-are-custom-tools-too)).

## Asking for one out loud

The simplest way to get a custom tool is to ask for it during a call:

> *"Give yourself a way to tell me the next two trains from my station."*

This is an ordinary task. Like every dispatch from the phone, it needs the PIN. Every
subagent is told where custom tools belong and is pointed to
[`skills/jarvis-custom-tools/SKILL.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/skills/jarvis-custom-tools/SKILL.md),
which describes the complete contract: the file, the wording, credentials, and how to test
the tool. The subagent writes the file, runs `jarvis tools` until the file loads, and tells
you what you can ask for. The tool is available from your next call.

## Where they live

Custom tools live in `DATA_DIR/tools`, which is `~/.local/share/jarvis/tools/` by default.
The first line of `jarvis tools` output shows the directory on your machine. Jarvis creates
it with mode 0700.

Each call reads that directory again when it starts, so a new, edited, or deleted tool
takes effect from the next call without a restart. The loader reads only the `*.py` files
directly inside the directory. It skips a file whose name starts with `_`, such as a draft,
and ignores subdirectories. Other files, such as a `.toml` of settings or a `.key`, can be
stored beside the tools.

## Writing one by hand

A tool file is a self-contained module. Decorate a function with `@custom_tool`. The
following example is complete and loads as written. It is a countdown to the dates listed
in a settings file beside the tool:

`~/.local/share/jarvis/tools/countdown.py`

```python
"""How many days until the dates in countdown.toml, beside this file."""

import datetime as dt
import tomllib
from pathlib import Path

from jarvis.tools.custom import custom_tool

DATES = Path(__file__).with_suffix(".toml")


@custom_tool(
    description=(
        "How many days until one of the owner's dates: a trip, a deadline, a birthday. "
        "Use it when they ask how long it is until one of them. Say the number of days "
        "in one sentence; do not read the date back unless they ask for it."
    ),
    parameters={
        "type": "object",
        "properties": {
            "event": {
                "type": "string",
                "description": "The date they asked about, in their words, e.g. 'the trip'.",
            },
        },
        "required": ["event"],
    },
)
def days_until(ctx, args):
    dates = tomllib.loads(DATES.read_text(encoding="utf-8"))
    wanted = str(args.get("event", "")).strip().lower()
    for name, day in dates.items():
        if wanted and (name.lower() in wanted or wanted in name.lower()):
            return {"event": name, "days": (day - dt.date.today()).days}
    return {"error": f"There is no date called {wanted}. I know: {', '.join(dates)}."}
```

`~/.local/share/jarvis/tools/countdown.toml`

```toml
# The dates days_until knows: a name you would say, then the date (YYYY-MM-DD, unquoted).
trip = 2026-11-14
tax-return = 2027-01-31
```

The tool is named `days_until`, after the function. It keeps the default `needs_pin=True`
because the dates are yours. After you save both files, check the tool, then run its
handler once yourself from the Jarvis checkout:

```bash
uv run jarvis tools
uv run python -c "import runpy, pathlib; \
  tool = runpy.run_path(str(pathlib.Path('~/.local/share/jarvis/tools/countdown.py').expanduser()))['days_until']; \
  print(tool.handler(None, {'event': 'the trip'}))"
```

The worked examples [[check_billing|Worked-Example-check_billing]] and
[[cluster_stats|Worked-Example-cluster_stats]] are larger tools written in the same way.
Both now ship as plugins.

### The decorator

`custom_tool` is defined in
[`src/jarvis/tools/custom.py`](https://github.com/wak31415/jarvis-voice-agent/blob/main/src/jarvis/tools/custom.py).

| Argument | Default | What it is |
|---|---|---|
| `name` | the function's name | What the model calls it: letters, digits, `_` and `-`, up to 64 characters |
| `description` | required | Everything the model knows about the tool. Must not be empty |
| `parameters` | no arguments | A JSON-schema object (`"type": "object"`) for the arguments |
| `needs_pin` | `True` | The gate (see [below](#the-gate-needs_pin)). Must be exactly `True` or `False` |
| `timeout_s` | `20` | How long the caller waits before the model is told the tool did not answer |
| `silent` | `False` | Submit the result without a spoken turn. Only for bookkeeping the caller has already heard. Almost never needed |

Write the description for a voice model. It should say when to call the tool, how to say
the result (usually one sentence), and what *not* to say. Jarvis follows one rule here:
**one action is one sentence**. The common failure is not silence, but the model restating
a result or reading out fields nobody asked for. The skill covers the wording in detail.

If a tool may need more than `timeout_s` seconds, it is not a voice tool. Ask for that work
as a task instead.

### The handler

The handler receives `(ctx, args)`:

- **`args`** is a dict of the model's arguments, shaped by `parameters`.
- **`ctx`** is the call's `ToolContext`: `ctx.trust` (what the call has proved, see
  [[Security Model]]), `ctx.channel` (`"phone"` or `"local"`), `ctx.caller` and
  `ctx.session.session_id`. Most tools use none of these fields.

It can be `async def` or a plain `def`. A plain function runs in a thread, so blocking I/O
is safe there. The handler returns a small dict for the model to speak from. Use short
strings and numbers, not a page of JSON. Jarvis wraps a value that is not a dict as
`{"result": ...}` and converts anything that is not valid JSON to a string. To report a
failure, return `{"error": "a sentence the model can say"}`. If the handler raises an
exception or exceeds its timeout, Jarvis catches it and returns an error to the model. The
call continues. The exception's message can reach the model, so it should never contain a
secret.

A tool can import only what Jarvis's own environment provides: the standard library,
`httpx`, `numpy`, `pydantic` and Jarvis itself. Do not install packages into Jarvis's
environment for a tool. Keep the module level to definitions, because every call imports
the file again.

## The gate: `needs_pin`

Caller ID is spoofable, so this is the one security decision in the file. It is enforced in
code, not in the description.

- **`needs_pin=True`** (the default): the tool answers only after the caller has given the
  PIN on this call. Use it for anything that **acts**, such as sending, booking, writing or
  deleting. Also use it for anything that reads your data, such as accounts, messages,
  files, devices or location.
- **`needs_pin=False`**: the tool answers anyone who calls. Use it only for information that
  is public anyway, such as the weather, the tide, a public timetable or a calculation.

If you are unsure, keep the default. The finer trust levels used by the built-in tools are
deliberately not available here. The gate is a yes or no that you can check at a glance.

## Settings and secrets

**Settings** go in a file beside the tool, which the handler reads at call time. The
countdown example reads `countdown.toml` through `Path(__file__).with_suffix(".toml")`. The
plugins use the same pattern. Add a comment for every key. Because the handler reads the
file on each call, an edit takes effect immediately.

**A secret never goes in the `.py` file.** Store it in a file beside the tool that is not a
`.py` file, such as `tides.key`, set it to `chmod 600`, and read it in the handler. It does
not belong in Jarvis's `config.toml` or `secrets.toml`: `jarvis config set` accepts only
Jarvis's own settings, and the running service may not write a secret at all. To have
`jarvis tools` report a missing key instead of letting a call fail, the file can check for
the key when it loads and raise `ToolUnavailable`:

```python
from pathlib import Path

from jarvis.tools.custom import ToolUnavailable, custom_tool

KEY = Path(__file__).with_suffix(".key")
if not KEY.is_file():
    raise ToolUnavailable(f"no key: put it in {KEY.name} beside this file (chmod 600)")
```

`jarvis tools` then lists that file as refused, with your message as the reason.

## What is refused

A problem in one file affects only that file. The loader logs the problem and skips the
file, and the call continues with every other tool. It refuses:

- **A built-in tool's name**, whether or not this machine offers that tool. No custom tool
  can replace `submit_pin` or `dispatch_task`. When two files define the same name, the
  first file in alphabetical order wins and the second file is refused. Do not reuse a
  plugin's name either.
- **A file or directory that anyone other than you can write.** This covers a file owned by
  another user, or one with group or world write permission. Loading a file runs its code
  inside the service, so Jarvis refuses it without reading it. The fix is usually
  `chmod go-w`.
- **A broken file**, meaning one that will not import, defines no tool, or has an invalid
  name, description, `parameters`, `needs_pin` or `timeout_s`.

## Checking them: `jarvis tools`

```bash
uv run jarvis tools          # each tool, whether it needs the PIN, and its file
uv run jarvis tools --json
```

This runs the same load as a call, using every built-in tool's name, so a name clash or an
import error appears here first. It lists every refused file with the reason and exits 1
while any file is refused. Run it after every edit. The service log also records the
refusals (`custom tool … refused: …`).

## Plugins are custom tools too

The four optional tools (`send_to_slack`, `check_email`, `check_billing`, `cluster_stats`)
are plugins. When you turn one on, it becomes an ordinary custom tool made of two files in
the same directory:

- **`<name>.py`**: one line that calls into Jarvis (`jarvis.plugins.<module>`), so an update
  to Jarvis reaches your copy.
- **`<name>.toml`**: its settings, with a comment on every one. Edit it by hand, or run
  `jarvis setup` → Plugins again.

```bash
uv run jarvis plugins                             # on, off or refused, and why
uv run jarvis plugins install NAME [--set KEY=VALUE]
uv run jarvis plugins install NAME --template     # write the settings and a draft, leave it off
uv run jarvis plugins remove NAME                 # off; its settings are kept for next time
```

`jarvis plugins install` knows only those four plugins. It is not a general installer. To
change a plugin, edit its `.toml`, never its `.py`. A plugin's secrets stay in
`secrets.toml` (`jarvis config set KEY --stdin`), and the Gmail sign-in stays in its own
file. Only you can install or remove a plugin from a terminal, because the running service
is refused. [`docs/tools.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/tools.md#plugins)
has the table of what each plugin does.

## Changing or removing one

To change a tool, edit its file. To remove a tool, delete the file. The change takes effect
from the next call. If you rename a tool, the model calls it by the new name.

To use tools that someone else wrote, see [[Sharing Custom Tools]].

## The trust model

A custom tool is code that Jarvis runs inside the service, with everything the service can
reach. A subagent that can write one could equally edit Jarvis's source. What a tool reads,
and who may hear it, is decided by the file. `jarvis tools` shows what each file declares.
See `SECURITY.md`,
["Your own voice tools are code Jarvis runs"](https://github.com/wak31415/jarvis-voice-agent/blob/main/SECURITY.md),
and [[Security Model]].
