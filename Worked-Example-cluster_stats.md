# Worked example: `cluster_stats`

This example reads Slurm cluster status. It is a **plugin**, off until you turn it on, and
then an ordinary tool in your tools directory like the ones in [[Custom Tools]]. It is also
a useful reference for tools that must reach another machine safely; the ssh guard design
applies beyond Slurm.

*"What's free on the cluster?"*, *"Am I still running?"*, *"How busy is the cluster?"*,
*"How long has my job got left?"* — the voice model answers these itself with the
**`cluster_stats`** tool rather than dispatching a task. Naming no cluster asks all of them
at once.

It is read-only: three Slurm reads (`squeue` for your jobs, `sinfo -N` for the partition,
`squeue -t PD` for the queue) batched into one round trip per cluster, with every cluster
asked at the same time. Nothing it can do submits, cancels or changes a job — that is still
work for Claude, and still PIN-gated. Like `check_billing`, the tool itself declares
`needs_pin=False`: it changes nothing, and the payload is counts plus your own job ids,
never a job name, a path or another user.

## Where the code lives

| File | What it holds |
|---|---|
| `src/jarvis/integrations/cluster.py` | the client: `build_script`, the parsers, the two guards (`ControlMasterSsh`, `GuardedSsh`), the failure statuses |
| `src/jarvis/plugins/cluster.py` | the tool: its description and schema, built from your cluster names, and `cluster_stats_tool`, which reads the TOML and picks the guard |
| `src/jarvis/plugins/ssh_hosts.py` | what `~/.ssh/config` says: the hosts with a ControlMaster, whether one is up, a host's partitions |
| `src/jarvis/plugins/templates/cluster_stats.py`, `cluster_stats.toml` | the two files `jarvis plugins install` copies in |
| `tests/integrations/test_cluster.py`, `tests/plugins/test_cluster.py`, `tests/plugins/test_ssh_hosts.py` | the client, the tool and the host discovery, none of which opens a connection |

## Turning it on

Nothing about any cluster is built in. The one thing it needs is an ssh **ControlMaster**
you already keep open to each cluster, set up in `~/.ssh/config`. For example, with a
placeholder host:

```
Host mycluster
    HostName login.example.edu
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 8h
```

Then log in once at your desk (approving the second factor, if there is one), and:

```bash
uv run jarvis plugins hosts          # the hosts it could ask, and whose master is up now
uv run jarvis plugins install cluster_stats --cluster mycluster=gpu
```

`jarvis plugins hosts` reads `~/.ssh/config` (`ssh -G`, following `Include`) and asks each
master's local socket (`ssh -O check`); nothing reaches the network. A host without a
ControlMaster is never offered. The easier way is `jarvis setup` → **Plugins**: tick
*Cluster stats*, and it shows those hosts, reads each chosen one's partitions from Slurm
over the live master, and then installs it, writes it as a template for you to finish by
hand, or does nothing. `jarvis plugins install cluster_stats --template` does the same by
hand: it writes the settings file and a draft, and leaves the tool off until you run
`jarvis plugins install cluster_stats` again.

List only clusters where you keep a login open; otherwise every query returns "expired".
The plugin is offered from the next call, with no restart, and `jarvis plugins`,
`jarvis tools` and `jarvis doctor` say whether it loads and why not.
`jarvis plugins remove cluster_stats` turns it off and keeps its settings for next time.

## Its settings

`cluster_stats.toml`, in `~/.local/share/jarvis/tools/` (`DATA_DIR/tools`), with a comment
on every key:

| Key | What it is | Default |
|---|---|---|
| `[clusters]` | one line per host, `mycluster = "gpu"`: the ssh alias (which is also the word you say) and the partition its GPUs are in. Both must be bare words (letters, digits, `_`, `.`, `-`), and aliases are matched lower-cased | empty — refused: the tool is not offered |
| `guard` | a guard script of your own (its contract is below) | blank — the built-in guard |
| `timeout_s` | how long one cluster may take; they are all asked at once, so it is the whole wait inside the call | `20` |

`--cluster ALIAS=PARTITION` (repeatable) writes the whole `[clusters]` table, `--guard`
the script, and `--set timeout_s=30` the rest. Every value is validated before it is
written, and an empty `[clusters]` table cannot be installed.

## Read-only by construction

`build_script` assembles the remote command from module constants and refuses any command
whose first word is not in `READ_ONLY` (`squeue`, `sinfo`); there is a test named after it
(`test_every_command_in_the_script_is_a_slurm_reader`). The only thing the model chooses
is a cluster *name*: the tool's schema offers exactly your configured aliases, and a name
that is not one of them is refused (`unknown_cluster`). `plugins.clean` refuses a host or
partition that is not a bare word before either is written, and the guards check again
before anything runs. No string from the model reaches a shell.

## How it reaches the cluster

Every command goes through a guard, and that is not swappable for a plain connection.
Where cluster auth is two-factor behind an ssh ControlMaster, a non-interactive process
cannot answer the second factor, and a connection attempt against a dead master *hangs*
rather than failing. A retry storm of those is how a machine's address gets banned by a
cluster's login nodes. So the guard probes the *local* control socket first: a dead
session costs nothing and produces no failed login. Jarvis never retries it, and never
opens a connection of its own.

The built-in guard (`ControlMasterSsh`, used when `guard` is blank) is the whole of that:

- `ssh -O check HOST` asks the local control socket whether the master is alive — no
  network, no authentication. If it is not, the answer is `auth_expired` at once.
- Only then does the read run, as `ssh -o BatchMode=yes -o ConnectTimeout=10 HOST SCRIPT`
  over the live master, so nothing can ever wait on a prompt.
- A read that fails is checked against the master again, so a login that expired mid-read
  is said as that rather than as "unavailable".

A guard script of your own is still honoured, but nobody needs to write one. If you have
one, its contract (run by `GuardedSsh`):

- It is run as `GUARD --host HOST SCRIPT`, with no shell, where `HOST` is an alias from
  `[clusters]`.
- It runs `SCRIPT` on that host over the existing ControlMaster and prints its output.
- When there is no live master it exits `42` (or writes `CONTROL_MASTER_EXPIRED` to
  stderr) *without* trying to authenticate. `42` is terminal: nothing retries it.
- `CLUSTER_SSH_NO_NOTIFY=1` is set in its environment. If your guard has its own way of
  telling you the login expired, it should stay quiet when it sees that: you are on the
  phone, which is where the sentence belongs.

A `guard` that is not a file is refused when the tool loads, never a fallback that dials
out by itself; blank it to use the built-in one.

## GPU availability

The free-GPU count already excludes GPUs that are `down` and GPUs that backfill has
`planned` for a queued job, and those are reported separately rather than folded in; the
queue count separates jobs actually waiting for hardware from ones blocked on a dependency.
Both distinctions matter: a partition can look like it has a couple of dozen GPUs free and
have none.

`sinfo` without `-N` aggregates by state line and its totals are silently wrong, which is
why the reads use `-N`. The fixtures in `tests/integrations/test_cluster.py` are synthetic
but keep every shape real `sinfo`/`squeue` output takes — both GRES spellings, an `IDX` list
with a comma in it, the trailing `-` that marks a planned node — and the totals asserted on
are worked out by hand from their rows. Do not collapse them to be brief.

## When it fails

The tool returns a `status` and a `message` written to be spoken, per cluster — one cluster
being unreachable never costs you the others:

| `status` | When | What the model is told to say |
|---|---|---|
| `auth_expired` | no live ControlMaster, or it went away mid-read (a guard script's exit `42`) | the cluster login has timed out, and you need to log in again at your desk first |
| `not_configured` | ssh or the guard script will not run | cluster access is not set up; offer to have Claude wire it up |
| `unknown_cluster` | a cluster that is not in `[clusters]` | say which clusters it can check, and ask which you meant |
| `timeout` | no answer within `timeout_s` | offer to try again in a moment |
| `unavailable` | the read or Slurm failed | the numbers are not available; offer to put Claude on it |

To clear an `auth_expired`, re-open the ControlMaster on this machine — typically a
backgrounded ssh login with no command to that host alias (`ssh -fN mycluster`) — and
approve the second factor; the next question answers normally.

---

The plugins are described together in
[`docs/tools.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/tools.md#plugins).
Additional details are in `CLAUDE.md` under *Cluster stats read, and only read*, in
`SECURITY.md`, and in the docstrings of `src/jarvis/integrations/cluster.py` and
`src/jarvis/plugins/cluster.py`.
