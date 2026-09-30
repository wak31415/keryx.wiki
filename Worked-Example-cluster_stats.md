`cluster_stats` reads the status of your Slurm clusters. It's a **plugin**: it's off
until you turn it on, and then it's an ordinary tool in your tools directory, like the ones
in [[Custom Tools]]. It's also a useful model for any tool that must reach another machine
safely, because its ssh guard design applies beyond Slurm.

The voice model answers questions like these itself with `cluster_stats`, rather than
starting a task:

- *"What's free on the cluster?"*
- *"Am I still running?"*
- *"How busy is the cluster?"*
- *"How long has my job got left?"*

If you don't name a cluster, it asks all of them at once.

It's read-only. It makes three Slurm reads: `squeue` for your jobs, `sinfo -N` for the
partition, and `squeue -t PD` for the queue. The three are batched into one round trip per
cluster, and every cluster is asked at the same time. Nothing it can do submits, cancels,
or changes a job. That's still work for Claude, and still needs the PIN.

Like `check_billing`, the tool itself declares `needs_pin=False`, because it changes
nothing. Its answer holds only counts and your own job IDs: never a job name, a path, or
another user.

## Where the code lives

| File | What it holds |
|---|---|
| `src/keryx/integrations/cluster.py` | the client: `build_script`, the parsers, the two guards (`ControlMasterSsh`, `GuardedSsh`), the failure statuses |
| `src/keryx/plugins/cluster.py` | the tool: its description and schema, built from your cluster names, and `cluster_stats_tool`, which reads the TOML and picks the guard |
| `src/keryx/plugins/ssh_hosts.py` | what `~/.ssh/config` says: the hosts with a ControlMaster, whether one is up, a host's partitions |
| `src/keryx/plugins/templates/cluster_stats.py`, `cluster_stats.toml` | the two files `keryx plugins install` copies in |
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
uv run keryx plugins hosts          # the hosts it could ask, and whose master is up now
uv run keryx plugins install cluster_stats --cluster mycluster=gpu
```

`keryx plugins hosts` reads `~/.ssh/config` (with `ssh -G`, following `Include`), and
asks each master's local socket (`ssh -O check`). Nothing reaches the network. A host
without a ControlMaster is never offered.

The easier way is `keryx setup` → **Plugins**. Tick *Cluster stats*, and it shows those
hosts. It reads the partitions of each host you choose from Slurm, over the live master.
Then it installs the plugin, writes it as a template for you to finish by hand, or does
nothing, as you choose. `keryx plugins install cluster_stats --template` does the same by
hand. It writes the settings file and a draft, and leaves the tool off until you run
`keryx plugins install cluster_stats` again.

List only clusters where you keep a login open. Otherwise, every query returns "expired".
The plugin is offered from the next call, with no restart. `keryx plugins`, `keryx tools`,
and `keryx doctor` say whether it loads, and if not, why not.
`keryx plugins remove cluster_stats` turns it off and keeps its settings for next time.

## Its settings

`cluster_stats.toml`, in `~/.local/share/keryx/tools/` (`DATA_DIR/tools`), with a comment
on every key:

| Key | What it is | Default |
|---|---|---|
| `[clusters]` | one line per host, `mycluster = "gpu"`: the ssh alias (which is also the word you say) and the partition its GPUs are in. Both must be bare words (letters, digits, `_`, `.`, `-`), and aliases are matched lower-cased | empty — refused: the tool isn't offered |
| `guard` | a guard script of your own (see [how it reaches the cluster](#how-it-reaches-the-cluster)) | blank — the built-in guard |
| `timeout_s` | how long one cluster may take; they're all asked at once, so it's the whole wait inside the call | `20` |

`--cluster ALIAS=PARTITION` (repeatable) writes the whole `[clusters]` table, `--guard`
the script, and `--set timeout_s=30` the rest. Every value is validated before it's
written, and an empty `[clusters]` table can't be installed.

## Read-only by construction

`build_script` assembles the remote command from module constants. It refuses any command
whose first word isn't in `READ_ONLY` (`squeue`, `sinfo`), and a test checks this
(`test_every_command_in_the_script_is_a_slurm_reader`).

The only thing the model chooses is a cluster *name*. The tool's schema offers exactly
your configured aliases, and a name that isn't one of them is refused (`unknown_cluster`).
`plugins.clean` refuses a host or partition that isn't a bare word before either is
written, and the guards check again before anything runs. No string from the model
reaches a shell.

## How it reaches the cluster

Every command goes through a guard, and you can't replace the guard with a plain
connection. Many clusters use two-factor login behind an ssh ControlMaster. A
non-interactive process can't answer the second factor, so a connection attempt against a
dead master *hangs* rather than failing. Many such attempts, retried, can get a machine's
address banned by the cluster's login nodes.

So the guard checks the *local* control socket first. A dead session costs nothing and
produces no failed login. Keryx never retries it, and never opens a connection of its own.

The built-in guard (`ControlMasterSsh`, used when `guard` is blank) works like this:

1. `ssh -O check HOST` asks the local control socket whether the master is alive. This
   uses no network and no authentication. If the master isn't alive, the answer is
   `auth_expired` at once.
2. Only then does the read run, as `ssh -o BatchMode=yes -o ConnectTimeout=10 HOST
   SCRIPT`, over the live master. So nothing can ever wait on a prompt.
3. If the read fails, the guard checks the master again. A login that expired during the
   read is then reported as expired, rather than as "unavailable".

Keryx still accepts a guard script of your own, but you don't need to write one. If you
have one, `GuardedSsh` runs it, and it must follow this contract:

- It's run as `GUARD --host HOST SCRIPT`, with no shell, where `HOST` is an alias from
  `[clusters]`.
- It runs `SCRIPT` on that host over the existing ControlMaster and prints its output.
- When there's no live master it exits `42` (or writes `CONTROL_MASTER_EXPIRED` to
  stderr) *without* trying to authenticate. `42` is terminal: nothing retries it.
- `CLUSTER_SSH_NO_NOTIFY=1` is set in its environment. If your guard has its own way of
  telling you the login expired, it should stay quiet when it sees that: you're on the
  phone, which is where the sentence belongs.

If `guard` names something that isn't a file, the tool is refused when it loads. Keryx
never falls back to connecting by itself. To use the built-in guard, blank `guard`.

## GPU availability

The free-GPU count leaves out GPUs that are `down`, and GPUs that backfill has `planned`
for a queued job. Those are reported separately. The queue count separates jobs that are
waiting for hardware from jobs that are blocked on a dependency. Both distinctions matter:
a partition can look as if it has a couple of dozen GPUs free, and have none.

`sinfo` without `-N` groups its output by state, and its totals are silently wrong. That's
why the reads use `-N`.

The fixtures in `tests/integrations/test_cluster.py` are synthetic, but they keep every
shape that real `sinfo` and `squeue` output takes: both GRES spellings, an `IDX` list with
a comma in it, and the trailing `-` that marks a planned node. The totals the tests check
were worked out by hand from the fixtures' rows. Don't shorten the fixtures to make them
brief.

## When it fails

The tool returns a `status` and a `message` for each cluster, written to be spoken. One
unreachable cluster never costs you the answers from the others:

| `status` | When | What the model is told to say |
|---|---|---|
| `auth_expired` | no live ControlMaster, or it went away mid-read (a guard script's exit `42`) | the cluster login has timed out, and you need to log in again at your desk first |
| `not_configured` | ssh or the guard script won't run | cluster access isn't set up; offer to have Claude wire it up |
| `unknown_cluster` | a cluster that isn't in `[clusters]` | say which clusters it can check, and ask which you meant |
| `timeout` | no answer within `timeout_s` | offer to try again in a moment |
| `unavailable` | the read or Slurm failed | the numbers aren't available; offer to put Claude on it |

To clear an `auth_expired`, open the ControlMaster on this machine again, and approve the
second factor. Usually that's a background ssh login to that host alias, with no command:
`ssh -fN mycluster`. The next question then gets a normal answer.

---

The [plugins section of `docs/tools.md`](https://github.com/wak31415/keryx/blob/main/docs/tools.md#plugins)
describes all four plugins. For more detail, see `SECURITY.md` and the docstrings of
`src/keryx/integrations/cluster.py` and `src/keryx/plugins/cluster.py`.
