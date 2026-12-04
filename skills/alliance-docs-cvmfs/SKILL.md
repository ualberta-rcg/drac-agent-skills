---
name: alliance-docs-cvmfs
description: >-
  Official Alliance (DRAC) docs, mirrored as markdown on every cluster under
  /cvmfs. Read before answering or acting on anything Alliance-specific: jobs,
  GPUs, storage, quotas, software, accounts, data transfer. Alliance policy and
  cluster details differ from generic HPC and change often; check, don't recall.
when_to_use: >-
  Any question about how something works on an Alliance cluster; before writing
  job scripts, choosing resources, installing software, or moving data. A title
  search takes seconds; a wrong quota, limit, or flag costs a failed job. Works
  on compute nodes without internet.
allowed-tools:
  - Bash(ls *)
  - Bash(grep *)
  - Bash(head *)
  - Read(//cvmfs/soft.computecanada.ca/custom/docs/**)
license: MIT
compatibility: "Hosts with CVMFS mounting soft.computecanada.ca (all Alliance clusters). No modules required."
metadata:
  version: "1.0.0"
  source: https://github.com/ualberta-rcg/drac-agent-skills/tree/main/skills/alliance-docs-cvmfs
---

# Alliance docs (CVMFS)

Read-only markdown copy of https://docs.alliancecan.ca. On every login and compute
node; no internet or modules needed. One file per wiki page, named by title.

```bash
D=/cvmfs/soft.computecanada.ca/custom/docs    # en/ fr/
echo "${CC_CLUSTER:-unset}"                    # unset: module load CCconfig, or hostname -f
```

No `$D` → not an Alliance system; use https://docs.alliancecan.ca.

## Search

```bash
ls "$D/en" | grep -i 'gpu'                        # titles first
ls "$D/en" | grep -i "^${CC_CLUSTER}\.md$"        # this cluster's page
grep -ril -- 'nearline' "$D/en" | head -20        # then content
grep -n -i -- 'MIG' "$D/en/Using GPUs with Slurm.md"   # locate, read that section only
```

- Quote paths (spaces in names).
- Stay in `$D/en` or `$D/fr`; never recurse `/cvmfs`.
- Search terms: cluster, module, command names; synonyms (RAC/RAS/allocation,
  quota/diskusage_report, MIG/multi-instance, wheel/wheelhouse).
- Cluster page beats general page.
- French user → `fr/` (French titles).

## Start pages (`en/`)

| Topic | Pages |
|---|---|
| Cluster | `<$CC_CLUSTER>.md` |
| Jobs | `Running jobs.md`, `Job scheduling policies.md`, `Job arrays.md`, `Monitoring jobs.md` |
| GPUs / AI | `Using GPUs with Slurm.md`, `AI and Machine Learning.md`, `Huggingface.md` |
| Storage | `Storage and file management.md`, `Using node-local storage.md`, `Transferring data.md` |
| Software | `Modules.md`, `Available software.md`, `Python.md`, `Available Python wheels.md`, `Apptainer.md` |
| Support | `Technical support.md` |

## Rules

- Docs = policy; system = reality. Confirm live state (partitions, GPU names, module
  versions, quotas, accounts) with `sinfo`, `module spider`, `diskusage_report`,
  `sacctmgr`, or `alliance-slurm` / `alliance-cvmfs`.
- Cite the page used.
- Summarize; no raw wiki markup unless asked.
- Never invent clusters, GPU types, versions, quotas, policies, flags, or paths. No
  answer in docs → say so; point to https://docs.alliancecan.ca or `Technical support.md`.

## Related

- `alliance-slurm` — jobs, GPU/MIG, scheduling
- `alliance-cvmfs` — modules, software, Python envs
