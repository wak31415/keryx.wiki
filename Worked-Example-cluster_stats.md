# Worked example: `cluster_stats`

The second example tool. It reads Slurm clusters, which may well not be your problem, and
it is off until you configure it. It is here because it is the best illustration in the
tree of a tool that has to reach *outside* the machine safely — the ssh-guard section below
is the part worth reading even if you have no cluster at all.

*"What's free on the cluster?"*, *"Am I still running?"*, *"How busy is the cluster?"*,
*"How long has my job got left?"* — the voice model answers these itself with the
**`cluster_stats`** tool rather than dispatching a task. Naming no cluster asks all of them
at once.

It is read-only: three Slurm reads (`squeue` for your jobs, `sinfo -N` for the partition,
`squeue -t PD` for the queue) batched into one round trip per cluster, with every cluster
asked at the same time. Nothing it can do submits, cancels or changes a job — that is still
work for Claude, and still PIN-gated. Like `check_billing`, the tool itself needs no PIN: it
changes nothing, and the payload is counts plus your own job ids, never a job name, a path
or another user.

## Turning it on

Nothing about any cluster is built in. Two settings name everything, both are empty out of
the box, and until both are set *and* the guard script is on disk the tool is not
registered and the voice prompt says nothing about clusters:

| Setting | What it is | Default |
|---|---|---|
| `CLUSTERS` | JSON `{"name": "partition"}`, such as `{"mycluster": "gpu"}`. The name is the ssh host alias the guard is handed and the word you say; the partition is where the GPUs are. Both must be bare words (letters, digits, `_`, `.`, `-`), and names are matched lower-cased | `{}` — no tool |
| `CLUSTER_SSH_GUARD` | the path to your guard script (its contract is below) | blank — no tool |
| `CLUSTER_QUERY_TIMEOUT_S` | how long one cluster may take; they are all asked at once, so it is the whole wait inside the call | `20` |

For example, with a cluster whose ssh alias is `mycluster` and whose GPUs are in the `gpu`
partition:

```bash
uv run jarvis config set CLUSTERS '{"mycluster": "gpu"}' CLUSTER_SSH_GUARD ~/bin/cluster_ssh.sh
```

List only the clusters you actually keep a login open to: one nobody keeps alive answers
every question with "expired". Settings are read when `jarvis serve` starts, so the tool
appears after the next restart. `jarvis doctor` says whether it is offered, and when only
one of the two settings is in place — or the guard is not a file — which part is missing.

## Read-only by construction

`build_script` assembles the remote command from module constants and refuses any command
whose first word is not in `READ_ONLY` (`squeue`, `sinfo`); there is a test named after it.
The only thing the model chooses is a cluster *name*, looked up in `CLUSTERS` and refused
when it is not there, and `Settings` refuses a name or partition that is not a bare word
before Jarvis starts. No string from the model reaches a shell.

## How it reaches the cluster

Every command goes through the guard script named in `CLUSTER_SSH_GUARD`, and that is not
swappable for a plain connection. Where cluster auth is two-factor behind an ssh
ControlMaster, a non-interactive process cannot answer the second factor, and a connection
attempt against a dead master *hangs* rather than failing. A retry storm of those is how a
machine's address gets banned by a cluster's login nodes. So the guard probes the *local*
control socket first: a dead session costs nothing and produces no failed login. Jarvis
never retries it, and never opens a connection of its own. A guard that has gone missing
since startup is `not_configured`, never a fallback that dials out by itself.

The guard's contract, if you are writing one:

- It is run as `GUARD --host HOST SCRIPT`, with no shell, where `HOST` is a name from
  `CLUSTERS` used as an ssh alias.
- It runs `SCRIPT` on that host over the existing ControlMaster and prints its output.
- When there is no live master it exits `42` (or writes `CONTROL_MASTER_EXPIRED` to
  stderr) *without* trying to authenticate. `42` is terminal: nothing retries it.
- `CLUSTER_SSH_NO_NOTIFY=1` is set in its environment. If your guard has its own way of
  telling you the login expired, it should stay quiet when it sees that: you are on the
  phone, which is where the sentence belongs.

## Idle, planned and down are three numbers, not one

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
| `auth_expired` | the guard found no live ControlMaster | the cluster login has timed out, and you need to log in again at your desk first |
| `not_configured` | the guard is missing or will not run | cluster access is not set up; offer to have Claude wire it up |
| `unknown_cluster` | a cluster that is not in `CLUSTERS` | say which clusters it can check, and ask which you meant |
| `timeout` | no answer within `CLUSTER_QUERY_TIMEOUT_S` | offer to try again in a moment |
| `unavailable` | the guard or Slurm failed | the numbers are not available; offer to put Claude on it |

To clear an `auth_expired`, re-open the ControlMaster on this machine the way your guard
expects — typically a backgrounded ssh login with no command to that host alias — and
approve the second factor; the next question answers normally.

---

The module is described in the design spec, §3.1, its settings in §3.4, and the rulings in
the repository's `CLAUDE.md` under *Cluster stats read, and only read*. The guard's contract
is also in the docstring of `src/jarvis/integrations/cluster.py`.
