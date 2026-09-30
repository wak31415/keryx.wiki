# Keryx

A personal voice agent you can reach by phone, in two layers: **Keryx** is the service, and
**Lyra** is the assistant you talk to (name it anything with `keryx config set
ASSISTANT_NAME …`). Lyra answers simple questions during the call and hands larger tasks to
Claude Code or Codex on your machine. If a task finishes after you hang up, Keryx can call
you back with the result. Local, phone-free access on a
Mac is in development on the
[`feat/local-wakeword`](https://github.com/wak31415/keryx/tree/feat/local-wakeword)
branch and is not part of `main`.

Use this wiki for setup, configuration, security, and troubleshooting. For a project
overview, installation quick start, and guide to writing tools, see the
[README](https://github.com/wak31415/keryx).

Before you begin:

- **The repository is authoritative.** For design and security decisions, refer to
  `CLAUDE.md` and `SECURITY.md`. Please report any discrepancy in the wiki.
- **The wiki is stored separately from the main repository.** It is not included when you
  clone the project. The repository contains `CLAUDE.md`, `CONTRIBUTING.md`, and
  `SECURITY.md`.
- **It describes a single-tenant service you run on your own machine against your own API
  keys.** Nothing is published to PyPI or any other index. See
  [[Assumptions and Deployments]] before you deploy it anywhere shared.

## Setting up

`uv run keryx setup` asks for only what is still missing and saves as it goes; a coding
agent doing it for you starts from `uv run keryx setup --agent-instructions`. Settings
live in `~/.config/keryx/config.toml` and `secrets.toml`, and
[`docs/configuration.md`](https://github.com/wak31415/keryx/blob/main/docs/configuration.md)
describes every one. `uv run keryx doctor` says what is left.

**[[Setup]]** walks through all of it: the phone, the PIN, Google, where Keryx keeps its
files, and what it costs.

## Running it

- **[[Running as a Service]]** — the systemd and launchd units, what they render, where
  they log, and which unit a restart talks to.
- **[[Restarting Keryx]]** — why it phones you back, how it knows whether the change
  actually loaded, and the watchdog for the restart that never comes back.
- **[[Command Line Reference]]** — every `keryx` command and what it is for, including
  `keryx config`, `keryx auth` and `keryx memory seed`, which gives a new Keryx a first
  memory.
- **[[Google Workspace MCP]]** — Google for Keryx: read-only email answers on a call, and
  Gmail and Calendar for Codex tasks. Optional.
- **[[Troubleshooting]]** — start with `keryx doctor`; then the logs, then the common
  cases.

## Security and data

- **[[Security Model]]** — subagents run as you, what the tunnel exposes, the PIN, and
  the three levels of trust a call can have.
- **[[Data and Retention]]** — what is written to disk, what leaves the machine, and how to
  delete it.
- **[[Assumptions and Deployments]]** — the single-owner model and the other places one
  person's deployment shows through.

## Tools and advanced features

- **[[Custom Tools]]** — give Keryx a new ability on the phone: ask for one out loud or
  write one by hand, the PIN gate, and how the plugins fit in.
- **[[Sharing Custom Tools]]** — a suggested way to publish your tools and install
  someone else's, and why you read them first.
- **[[The Approval Bridge]]** — respond by phone when Claude Code needs approval and you
  are away from the keyboard.
- **[[Worked Example check_billing|Worked-Example-check_billing]]** — a read-only API tool,
  end to end, as a template for writing your own.
- **[[Worked Example cluster_stats|Worked-Example-cluster_stats]]** — a tool that has to
  reach outside the machine safely. It remains off until you configure it.

## Corrections

Corrections are welcome, especially for inaccurate setup instructions. Please
[open an issue](https://github.com/wak31415/keryx/issues) in the repository.
Contributor requirements are documented in `CONTRIBUTING.md`. To report a security issue,
use the repository's **Security** tab and select *Report a vulnerability* instead of
opening a public issue.
