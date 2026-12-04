---
name: alliance-docs-cvmfs
description: >-
  Search the Alliance (DRAC) HPC docs, mirrored as markdown on CVMFS, for
  current documentation on clusters, software, Slurm, storage, accounts, cloud,
  and local site guides. Trigger for any Alliance-specific policy or procedure
  — quotas, purge rules, account setup, CCDB/RAC/RAS, Globus, OpenStack — and
  before answering questions training data may get wrong; cluster specifics
  change often. Use `alliance-cvmfs` for software/module work and
  `alliance-slurm` for job submission.
when_to_use: >
  User asks about cluster policies, storage quotas, filesystem purge rules,
  account setup, CCDB/RAC/RAS, Globus transfer, OpenStack/cloud, or any
  Alliance-specific procedure, policy, or guide. Trigger this before answering
  questions that training data may get wrong — quotas, limits, account rules,
  and cluster-specific behaviour change often.
allowed-tools:
  - Bash(ls *)
  - Bash(grep * /cvmfs/soft.computecanada.ca/custom/docs/*)
  - Bash(head *)
  - Read(//cvmfs/soft.computecanada.ca/custom/docs/**)
license: MIT
compatibility: "Hosts with CVMFS mounting soft.computecanada.ca (all Alliance clusters). No modules required."
metadata:
  version: "1.0.0"
  source: https://github.com/ualberta-rcg/drac-agent-skills/tree/main/skills/alliance-docs-cvmfs
---

# Alliance Docs (CVMFS)

Use this skill as an agentic documentation lookup layer for Alliance (DRAC) HPC
work. It is meant for AI agents such as Claude Code, Cursor CLI, and other coding
or operations agents that need to inspect current Alliance documentation before
making changes, writing commands, generating job scripts, installing software, or
advising on cluster workflows.

A read-only markdown copy of the Alliance documentation wiki
(https://docs.alliancecan.ca) ships on CVMFS, so it is available on every Alliance
login and compute node, with or without internet, and without loading any modules.
Search it when you need to know how something works on Alliance systems instead of
relying on memory or generic Linux/HPC assumptions.

## When to query

Search the docs before acting on Alliance-specific assumptions, especially for:

- Software and tools: modules, applications, Python, R, MATLAB, containers, and
  package setup
- Slurm and scheduling: job scripts, GPU flags, partitions, arrays, MPI jobs,
  accounts, QOS, and cluster-specific submission behaviour
- Storage and filesystems: quota limits, purge policies, filesystem behaviour,
  `/home`, `/scratch`, `/project`, nearline, and object storage
- File transfer: Globus, data transfer nodes, rsync, SCP/SFTP, and transfer
  guidance
- Accounts and access: CCDB, RAC/RAS allocations, passwords, MFA, SSH, and
  access procedures
- Cloud and services: OpenStack, VMs, flavors, volumes, networking, security
  groups, and floating IPs
- Any Alliance guide, procedure, or workflow where guessing could produce the
  wrong command, wrong resource request, or stale advice

This skill is broad by design. If the task touches Alliance HPC infrastructure,
software, docs, or cluster operations and the answer may depend on current
documentation, search the docs first.

A good pattern is: docs for guidance, local commands and other alliance skills for reality.

## Search the docs

One markdown file per wiki page, named after the page title, in English (`en/`) and
French (`fr/`). Use the literal path in commands so tool pre-approvals match; the
built-in Grep and Glob tools can also search this tree without a prompt.

```bash
echo "${CC_CLUSTER:-unset}"   # set by CCconfig; if unset: module load CCconfig, or hostname -f

ls /cvmfs/soft.computecanada.ca/custom/docs/en    # search page titles first
grep -ril -- 'nearline' /cvmfs/soft.computecanada.ca/custom/docs/en | head -20    # then search content
grep -n -i -- 'MIG' '/cvmfs/soft.computecanada.ca/custom/docs/en/Using GPUs with Slurm.md'    # read only that section
```

- File names contain spaces; always quote paths.
- Stay inside the `en/` or `fr/` docs directories; never search recursively across `/cvmfs`.
- For a French-speaking user, search `fr/` (French page titles).
- If the docs directory does not exist, you are not on an Alliance system; use
  https://docs.alliancecan.ca.

Good starting pages under `en/`:

| Topic | Pages |
|---|---|
| This cluster | `<$CC_CLUSTER>.md` |
| Jobs | `Running jobs.md`, `Job scheduling policies.md`, `Job arrays.md`, `Monitoring jobs.md` |
| GPUs / AI | `Using GPUs with Slurm.md`, `AI and Machine Learning.md`, `Huggingface.md` |
| Storage | `Storage and file management.md`, `Using node-local storage.md`, `Transferring data.md` |
| Software | `Modules.md`, `Available software.md`, `Python.md`, `Available Python wheels.md`, `Apptainer.md` |
| Support | `Technical support.md` |

## How to use the results

Read the relevant sections, extract the operational guidance, and apply it to the
task. Do not paste raw wiki markup unless the user specifically asks for raw output.

If the search finds nothing useful, retry with alternate terminology or the
relevant cluster, tool, application, command, or service name (e.g. RAC/RAS/
allocation, quota/diskusage_report, MIG/multi-instance, wheel/wheelhouse). If the
cluster page and a general page disagree, the cluster page wins. If the docs still
do not provide a clear answer, say so and proceed conservatively rather than
inventing details.

## Agent rules

- Search before making Alliance-specific assumptions.
- Prefer current docs over training data for local cluster behaviour.
- Prefer live local inspection over docs for environment state. If the agent has
  shell access to an Alliance cluster, check the local system directly for things
  like available CVMFS software, loaded modules, Slurm partitions, GPU/GRES names,
  accounts, QOS, queues, files, paths, and mounted storage.
- Use specialized Alliance skills before generating operational commands. For
  software/module work, consult `alliance-cvmfs`. For Slurm job submission,
  scheduling, GPU requests, and job scripts, consult `alliance-slurm`.
- Name the page you used so the user can check it.
- Do not invent cluster names, node specs, GPU types, module versions, quotas,
  policies, command flags, account procedures, or local paths.
- Use this docs skill as the documentation lookup layer, not as a replacement for
  local discovery or specialized workflow skills.

## Related skills

Use `alliance-cvmfs` for hands-on CVMFS, Lmod, `module spider`, software
loading, and Python virtual environment setup.

Use `alliance-slurm` for Slurm job submission, job scripts, GPU/GRES discovery,
queue monitoring, scheduling, and troubleshooting.
