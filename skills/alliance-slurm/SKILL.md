---
name: alliance-slurm
description: >-
  Submits, monitors, and troubleshoots Slurm jobs on Alliance (DRAC) clusters,
  including GPU and MIG requests. Use when writing job scripts, requesting GPUs,
  or running sbatch, srun, or salloc.
when_to_use: >-
  Before any sbatch, srun, salloc, squeue, sacct, seff, or scontrol command;
  when writing a job script, requesting GPUs, or checking accounts and
  fairshare; when a job is rejected, stuck pending, killed for memory or time,
  or fails.
allowed-tools:
  - Bash(sinfo *)
  - Bash(scontrol show *)
  - Bash(sacctmgr show *)
  - Bash(sshare *)
  - Bash(sbatch *)
  - Bash(srun *)
  - Bash(salloc *)
  - Bash(squeue *)
  - Bash(seff *)
  - Bash(sattach *)
  - Bash(sacct *)
  - Bash(sprio *)
  - Bash(module *)
license: MIT
compatibility: "Alliance (DRAC) Slurm HPC clusters."
metadata:
  version: "1.0.0"
  source: https://github.com/ualberta-rcg/drac-agent-skills/tree/main/skills/alliance-slurm
---

# Alliance (DRAC) Slurm

Alliance clusters wrap Slurm with site submit plugins (typically a Lua `job_submit` that
auto-routes partitions) and prologs that inject environment variables, so defaults,
routing, GPU names, and compute-node networking differ from vanilla Slurm and between
clusters — discover before assuming. Accounts come from CCDB; software from CVMFS
(`alliance-cvmfs`). For policies, quotas, and account questions, check `alliance-docs` first.

## Quick reference — discover first, never hardcode

Run discovery on any new cluster. Never guess account names, GPU types, partition
names, or QOS values.

```bash
# Discover
sinfo -s                                                       # partitions + time limits (TIMELIMIT is authoritative)
sinfo -h -o "%G" --Node | sort -u                              # GPU GRES: types, MIG slices, shard: = soft-MIG
sinfo -h -o "%N %G %f" --Node | sort -u                        # + node features (softmig, etc.)
scontrol show node <node> | grep -E 'Gres=|CfgTRES='
sacctmgr show assoc user=$USER format=Account,DefaultAccount,QOS -p
sacctmgr show qos format=Name,MaxWall,MaxTRES,Priority -p      # often blank; prefer sinfo -s
sshare -U                                                      # fairshare
module avail && module spider <name>                           # Lmod / CVMFS software

# Submit / interactive
srun --account=<acct> --gpus-per-node=<type>:1 --mem=32G --time=1:00:00 --pty bash

# Watch / inspect / manage
squeue -u $USER -o "%i %r %R"                                  # queue + pending reason
seff <JOBID>                                                   # efficiency, after completion
scontrol update JobId=<JOBID> TimeLimit=<HH:MM:SS>             # users can only lower it
```

**Always run GPU discovery before writing `--gpus-per-node` / `--gres` flags.** GPU type
names (`v100l`, `a100`, `l40s`, `h100`, …) differ by cluster and node.

## Partitions — usually omit

On most clusters the submit plugin auto-routes jobs to a partition based on `--time`
and requested resources. **Omit `--partition` unless you have a concrete reason**
(e.g. forcing CPU-only). Setting it with a mismatched `--time` causes instant rejection.

- Maximum walltime varies by cluster (commonly 7 days; some allow only 24 h).
  `sinfo -s` is authoritative; requests over the max are rejected.
- `srun`/`salloc` usually route to an interactive partition with shorter limits — check
  `sinfo -s`. GPU interactive is often longer than CPU interactive (e.g. 8 h vs 3 h).

## Key flags

| Flag | Notes |
|------|-------|
| `--account=<acct>` | Required when you have multiple accounts or must charge a specific project. Check with `sacctmgr show assoc user=$USER`; omit only if your default account is correct. |
| `--time=HH:MM:SS` | **Default is often 60 min.** Drives partition routing. Always set. |
| `--mem=...` | **Default is very low**, cgroup-enforced. Always set. |
| `--gpus-per-node=<type>:N` | Preferred GPU request form per the Alliance docs (`--gres=gpu:<type>:N` still works but may be deprecated). Use the exact type string from discovery. Avoid bare `gpu:N`; some clusters reject it. |

## Requesting GPUs

```bash
--gpus-per-node=<type>:N     # N GPUs per node (preferred); check node topology for N > 1
--gres=gpu:<type>:N          # older equivalent, still accepted
```

### MIG, fractional / soft-MIG GPU (cluster-dependent)

#### Standard MIG (most common)

MIG-capable nodes (e.g. A100, H100) expose named slice GRES entries in the `%G`
discovery output. Profile names are cluster-specific, e.g. `a100_3g.20gb` or
`nvidia_h100_80gb_hbm3_1g.10gb`. Request a slice using the exact string from the
inventory:

```bash
--gpus-per-node=a100_3g.20gb:1
--gpus-per-node=nvidia_h100_80gb_hbm3_1g.10gb:1
```

Count must always be `1`. Use the exact slice name — do not guess.

#### Soft-MIG / fractional (less common — software slicing, e.g. SoftMig)

Support is indicated by composite GRES entries, **not** by MIG strings in `sinfo`.
Check the `%G` column:

```bash
sinfo -h -o "%G" --Node | sort -u
# A softmig-capable node shows e.g.: gpu:l40s:4,shard:l40s:16
# A plain GPU node shows:            gpu:l40s:4
```

`shard:<type>:<N>` alongside `gpu:` means fractional requests are supported. You may
also see `softmig` in the features column (`%f`). For full detail:

```bash
scontrol show node <node> | grep -E 'Gres=|CfgTRES='
```

The fractional request syntax uses dot notation — these strings appear in your job
flags, **not** as inventory lines in `sinfo`:

```bash
--gres=gpu:<type>.<denominator>:1   # e.g. gpu:l40s.4:1 for a 1/4 slice
```

Valid denominators are site-defined: they must divide the shards per GPU (`shard`
count ÷ `gpu` count — e.g. `shard:l40s:16` on 4 GPUs = 4 per GPU, so `.2` or `.4`).
`.1` (a full GPU) is rejected — request a whole GPU normally instead. Count must always
be `1`. Do not attempt fractional requests on nodes where `%G` shows no `shard:` entry.

## Submitting

```bash
# Batch
sbatch job.sh
sbatch --account=<acct> --gpus-per-node=<type>:1 --mem=32G --time=1:00:00 \
       --wrap="python train.py"

# Interactive shell
srun --account=<acct> --gpus-per-node=<type>:1 --cpus-per-task=4 --mem=32G \
     --time=2:00:00 --pty bash

# Allocation only
salloc --account=<acct> --gpus-per-node=<type>:2 --mem=64G --time=2:00:00

# Multi-GPU, single node (inside the job script)
#SBATCH --gpus-per-node=<type>:4
torchrun --nproc_per_node=4 train_ddp.py

# Multi-node: add --nodes=2 --ntasks-per-node=4; get the master with scontrol show hostnames
# Array: --array=0-9 (or 1-100%5 to throttle); index via $SLURM_ARRAY_TASK_ID
```

Start job scripts with `#!/bin/bash` — some sites' submit plugins reject scripts without it.

## Prolog-set environment (site-dependent)

```
SLURM_TMPDIR=<node-local path>/<jobid>          # /localscratch or /tmp, varies by cluster
http_proxy / https_proxy = http://squid:3128    # only on proxied clusters
XDG_CACHE_HOME=$SLURM_TMPDIR/cache              # some sites
```

Override cache paths in every job that downloads models or large assets:

```bash
export HF_HOME=$SCRATCH/hf_cache
export XDG_CACHE_HOME=$SCRATCH/cache
```

`$SLURM_TMPDIR` is node-local and wiped at job end. Always use the variable, never a
hardcoded `/tmp` or `/localscratch` path.

Compute-node internet access varies by cluster: full access, HTTP/HTTPS through a proxy
only, or none at all. Check with `alliance-docs` or `env | grep -i proxy` inside a job.
With no access, download data and models on a login node before submitting. Login nodes
have full internet. Use `https://` git URLs in jobs — SSH git and arbitrary TCP may be
blocked.

## Storage

- `/home/$USER` — code/configs, persistent, not for heavy I/O. Some clusters reject jobs
  submitted from `/home`; if so, submit from `/scratch` or `/project`.
- `/scratch/$USER` — datasets/checkpoints, fast, large, **not backed up**, purged when idle.
- `/project/<group>` — persistent group space.

## Monitoring & accounting

Beyond the quick reference:

```bash
sattach <JOBID>.0                         # attach to running stdio (if available)
sacct -u $USER -X --starttime=now-7days \
      --format=JobID,JobName,State,Elapsed,AllocCPUS,ReqMem,MaxRSS
sprio -u $USER && sshare -U              # priority and fairshare
```

## Job script template

```bash
#!/bin/bash
#SBATCH --job-name=train
#SBATCH --account=<acct>
#SBATCH --gpus-per-node=<type>:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=%x_%j.out

export HF_HOME=$SCRATCH/hf_cache
export XDG_CACHE_HOME=$SCRATCH/cache

module --force purge
module load StdEnv/2023 cuda/<ver> python/<ver>
source $SCRATCH/venvs/myenv/bin/activate
python train.py
```

## Common pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| "partition does not exist or cannot fit" | `--partition` with mismatched `--time` | Drop `--partition`; let the submit plugin route |
| `OUT_OF_MEMORY` within seconds | Default mem very low | Always set `--mem` |
| Invalid GPU type string | Guessed type name | `sinfo -h -o "%G" --Node \| sort -u` |
| Fractional GPU rejected | No shard GRES on node, or wrong syntax | Check `%G` for `shard:` entries; confirm dot-notation with site docs or `scontrol show node` |
| `$SLURM_TMPDIR` fills up | Prolog set `XDG_CACHE_HOME=$SLURM_TMPDIR/cache` (some sites) | Export `HF_HOME` and `XDG_CACHE_HOME` to `/scratch` |
| `git clone` / pip network error | SSH git / raw TCP blocked, or no compute-node internet | Use HTTPS URLs; download on a login node first |
| Job exits at 60 min | No `--time` set | Always set `--time` |
| Job rejected at submission | Script or CWD is under `/home` on a cluster that disallows it | `cd /scratch/$USER/...` and resubmit from there |
