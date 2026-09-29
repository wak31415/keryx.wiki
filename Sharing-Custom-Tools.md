# Sharing custom tools

This page describes one suggested way to publish [[Custom Tools]] for other people to use.
Jarvis has no registry, marketplace or install-from-URL command. `jarvis tools` only lists
and checks the files already in your tools directory. `jarvis plugins install` knows only
Jarvis's own four plugins. What follows is a convention that works with those commands as
they exist today. It is not a feature.

## Before you install anyone's tool

A tool file is code that runs **inside the Jarvis service**, at the start of every call.
It can reach everything the service can: your files, your signed-in agents, `secrets.toml`
and the network. The loader checks who can *write* the file. It cannot check what the file
*does*. Installing someone's tool is like running their script as yourself, so:

- **Read the file before you install it**, and read it again for each update.
- **Pin a commit.** Install from a commit you have read, not from whatever a branch points
  to today.
- **Prefer tools that keep `needs_pin=True`.** A `needs_pin=False` tool answers anyone who
  calls your number. It should only read information that is public anyway, and its README
  should explain why.

## Publishing: a repository of tool files

A public git repository with one self-contained `.py` file per tool works well:

```text
jarvis-tools/
├── README.md
├── .gitignore          # *.key, and any filled-in settings
├── tides.py
├── tides.toml          # settings template: defaults only, a comment on every key
└── countdown.py
```

Keep each tool to one file. The loader reads only `*.py` files directly in the tools
directory and imports each as a separate module. A tool cannot import a helper that sits
beside it, and a subdirectory is ignored. Use only the standard library and what Jarvis
already depends on (`httpx`, `numpy`, `pydantic`). The owner's Jarvis environment has
nothing else, and they should not install packages into it for a tool. From Jarvis, import
only `custom_tool` and `ToolUnavailable` from `jarvis.tools.custom`. Nothing else in Jarvis
is a stable interface.

For each tool, the README should say:

- **What it does and what it reads.** Include every URL it calls and every file it opens.
- **Whether it needs the PIN**, and if it does not, why that is safe.
- **What it needs from the owner**: settings, and which keys to put in its `.toml`. It
  should also name each secret and the file it belongs in, such as `tides.key` with mode
  0600 beside the tool.
- **Its tool name**, so the owner can check it does not clash with a built-in tool, a
  plugin or one of their own tools. A distinctive name, such as `harbour_tides` rather
  than `tides`, avoids that. When two files define the same name, the first file in
  alphabetical order wins and the second file is refused.

**Never publish a secret**, including in the `.py` file, the settings template, a test or
the history. A tool reads its key from a file the owner creates. `.gitignore` should exclude
`*.key` and any filled-in settings. A tool that is missing its key can raise
`ToolUnavailable` with a sentence that says where the key goes. `jarvis tools` then
reports that sentence instead of a traceback.

## Installing: clone, read, copy

```bash
git clone https://github.com/SOMEONE/jarvis-tools ~/src/jarvis-tools
cd ~/src/jarvis-tools
git checkout <commit you have read>

install -m 600 tides.py tides.toml ~/.local/share/jarvis/tools/
$EDITOR ~/.local/share/jarvis/tools/tides.toml     # fill in the settings
# any key goes in its own file, 0600, as the README says

cd <your Jarvis checkout> && uv run jarvis tools
```

Keep the clone outside the tools directory. Copy only the tool files, not the whole
repository. Every `.py` file in that directory is imported, including a `setup.py` or a
test file. Do not turn the tools directory into a git checkout. `jarvis tools` should list
the new tool with the PIN setting you expected and exit 0. The tool is available from your
next call.

To update, `git fetch`, read the diff (`git diff <old>..<new> -- tides.py`), check out the
new commit and copy the file again. Your settings `.toml` and key files are already in the
tools directory, so do not copy the template over your filled-in settings.

### Why copy rather than symlink

A symlink loads because the loader follows it. It checks the file the link points to, which
must be yours and not writable by anyone else. It does not check the directory that file is
in. More importantly, a symlink into a clone means a `git pull` changes the code your next
call runs, with no step where you read the change. A copy makes each update a deliberate
step, as the approval bridge does for its hook. If you use a symlink anyway, point it at a
checkout that only you can write to, and never pull without reading.

## Offering a tool upstream instead

A tool that almost everyone would want belongs in Jarvis itself as a built-in tool or a
plugin, with tests. See
[Adding a built-in tool](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/tools.md#adding-a-built-in-tool)
and `CONTRIBUTING.md`.
