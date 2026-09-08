# Worked example: `cluster_stats`

The second example tool, and the more personal of the two: it reads a Slurm cluster at
Princeton, which is almost certainly not your problem. It is here because it is the best
illustration in the tree of a tool that has to reach *outside* the machine safely — see the
ssh-guard section below, which is a scar rather than a design preference.

*"What's free on Tiger?"*, *"Am I still running on Ionic?"*, *"How busy is the cluster?"*,
*"How long has my job got left?"* — the voice model answers these itself with the
**`cluster_stats`** tool rather than dispatching a task. Naming no cluster gets you both.

It is read-only: three Slurm reads (`squeue` for your jobs, `sinfo -N` for the partition,
`squeue -t PD` for the queue) batched into one round trip per cluster, with both clusters
asked at once. Nothing it can do submits, cancels or changes a job — that is still work for
Claude, and still PIN-gated. Like `check_billing`, the tool itself needs no PIN: it changes
nothing, and the payload is counts plus your own job ids, never a job name or a path.

## Read-only by construction

`build_script` assembles the remote command from module constants and refuses any command
whose first word is not in `READ_ONLY` (`squeue`, `sinfo`); there is a test named after it.
The only thing the model chooses is a cluster *name*, looked up in `CLUSTERS` and refused
when it is not there. No string from the model reaches a shell.

## How it reaches the cluster

Every command goes through the `cluster-compute` skill's ssh guard —
`CLUSTER_SSH_GUARD`, by default
`~/.claude/skills/cluster-compute/scripts/cluster_ssh.sh`. That is not swappable for a
plain connection: cluster auth is Duo 2FA behind an ssh ControlMaster, a non-interactive
process cannot answer a Duo push, and an attempt against a dead master hangs rather than
failing — a retry storm of those once got this machine's IP fail2ban-banned. The guard
probes the *local* control socket first, so a dead session costs nothing and produces no
failed login. Jarvis never retries it, and never opens a connection of its own. A missing
guard is `not_configured`, never a fallback that dials out by itself.

Which clusters: **ionic** (partition `pci`) and **tiger** (partition `gpu`). Neuronic is
deliberately absent — a third Duo session nobody keeps alive would answer every question
with "expired".

## Idle, planned and down are three numbers, not one

The free-GPU count already excludes GPUs that are `down` and GPUs that backfill has
`planned` for a queued job, and those are reported separately rather than folded in; the
queue count separates jobs actually waiting for hardware from ones blocked on a dependency.
Both distinctions matter: a partition can look like it has 22 GPUs free and have none.

`sinfo` without `-N` aggregates by state line and its totals are silently wrong, which is
why the reads use `-N`. The fixtures in `tests/test_cluster.py` are real cluster output,
and the totals asserted on are what the skill's own `cluster_avail.py` reported for the
same moment. Do not collapse them to be brief.

## When it fails

The tool returns a `status` and a `message` written to be spoken, per cluster — one cluster
being unreachable never costs you the other:

| `status` | When | What the model is told to say |
|---|---|---|
| `auth_expired` | the Duo/ControlMaster session timed out | he needs to approve a Duo push on the desktop first |
| `not_configured` | no ssh guard on this machine | cluster access is not set up; offer to have Claude wire it up |
| `unknown_cluster` | a cluster it does not know | it knows Ionic and Tiger; ask which he meant |
| `timeout` | no answer within `CLUSTER_QUERY_TIMEOUT_S` (20 s) | offer to try again in a moment |
| `unavailable` | the guard or Slurm failed | the numbers are not available; offer to put Claude on it |

To clear an `auth_expired`, re-open the ControlMaster on this machine the way the
`cluster-compute` skill documents (a backgrounded, no-command login to `ionic` or `tiger`)
and approve the Duo push; the next call answers normally.

`CLUSTER_SSH_NO_NOTIFY=1` is set on every invocation because the guard would otherwise
Slack him unasked, and he is on the phone, which is where the sentence belongs.

---

The module is described in the design spec, §3.1, its two settings in §3.4, and the
rulings in the repository's `CLAUDE.md` under *Cluster stats read, and only read*.
