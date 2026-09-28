# Jarvis

A personal voice agent you can phone. Call a Twilio number and talk to it: small things are
answered on the spot, and anything that is real work is handed to a coding agent (Claude
Code or Codex) running on your own machine, which reports back minutes later — into the
call if you are still on it, or by calling you back if you are not. Talking to it locally
on a Mac, with no phone, is in development on the
[`feat/local-wakeword`](https://github.com/wak31415/jarvis-voice-agent/tree/feat/local-wakeword)
branch and is not part of `main`.

This wiki is the **manual**. The
[README](https://github.com/wak31415/jarvis-voice-agent) is the front door: what it is, what
it adds, and a four-command quick start. Everything longer than a front door should carry
lives here.

Three things about it that are easy to get wrong:

- **This wiki is user documentation, not the rulings of record.** Where a page explains why
  something is the way it is, the authority is the design spec at
  `docs/superpowers/specs/2026-08-18-jarvis-voice-agent-design.md` in the repository, and
  the pages here cite the section rather than replacing it. If the two disagree, the spec is
  right and the page is a bug — please report it.
- **A wiki is a separate git repository**, so none of this arrives with a `git clone` of
  the project. Everything a checkout needs to be self-contained — the spec, the plan,
  `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md` — is in the repository itself.
- **It describes a single-tenant service you run on your own machine against your own API
  keys.** Nothing is published to PyPI or any other index. See
  [[Assumptions and Deployments]] before you deploy it anywhere shared.

## Setting up

`uv run jarvis setup` asks for only what is still missing and saves as it goes; a coding
agent doing it for you starts from `uv run jarvis setup --agent-instructions`. Settings
live in `~/.config/jarvis/config.toml` and `secrets.toml`, and
[`docs/configuration.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/configuration.md)
describes every one. `uv run jarvis doctor` says what is left.
**[[Setup]]** walks through all of it: the phone, the PIN, Google, where Jarvis keeps its
files, upgrading from `~/.jarvis`, and what it costs.

## Running it

- **[[Running as a Service]]** — the systemd and launchd units, what they render, where
  they log, and which unit a restart talks to.
- **[[Restarting Jarvis]]** — why it phones you back, how it knows whether the change
  actually loaded, and the watchdog for the restart that never comes back.
- **[[Command Line Reference]]** — every `jarvis` command and what it is for, including
  `jarvis config`, `jarvis auth` and `jarvis memory seed`, which gives a new Jarvis a first
  memory.
- **[[Google Workspace MCP]]** — Google for Jarvis: read-only email answers on a call, and
  Gmail and Calendar for Codex tasks. Optional.
- **[[Troubleshooting]]** — start with `jarvis doctor`; then the logs, then the common
  cases.

## Security and data

- **[[Security Model]]** — subagents run as you, what the tunnel exposes, the PIN, and
  the three levels of trust a call can have.
- **[[Data and Retention]]** — what is written to disk, what leaves the machine, and how to
  delete it.
- **[[Assumptions and Deployments]]** — the single-owner model and the other places one
  person's deployment shows through.

## Subsystems in depth

- **[[The Approval Bridge]]** — the one part of Jarvis that runs *inwards*: a Claude Code
  prompt on your own screen that rings your phone when you are not at the keyboard.
- **[[Worked Example check_billing|Worked-Example-check_billing]]** — a read-only API tool,
  end to end, as a template for writing your own.
- **[[Worked Example cluster_stats|Worked-Example-cluster_stats]]** — a tool that has to
  reach outside the machine safely, off until you configure it. The ssh-guard section is
  worth reading even if you have no cluster.

## Corrections

Corrections are welcome, especially about setup being wrong or a page lying: please
[open an issue](https://github.com/wak31415/jarvis-voice-agent/issues) in the repository.
The two rules that are not negotiable are in `CONTRIBUTING.md` there: no network or
hardware in a test, and rulings live in the design spec. A security problem is not an
issue — use the repository's **Security** tab → *Report a vulnerability*.
