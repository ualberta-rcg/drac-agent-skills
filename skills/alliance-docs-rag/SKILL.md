---
name: alliance-docs-rag
description: >-
  Semantic search over the official Alliance (DRAC) documentation wiki via an
  HTTPS API. Query before answering or acting on anything Alliance-specific:
  jobs, GPUs, storage, quotas, software, accounts, data transfer, cloud.
  Alliance policy and cluster details differ from generic HPC and change often;
  check, don't recall.
when_to_use: >-
  Any question about how something works on an Alliance cluster; before writing
  job scripts, choosing resources, installing software, or moving data. A query
  takes seconds; a wrong quota, limit, or flag costs a failed job.
allowed-tools:
  - Bash(curl -s -X POST https://docs-api.vulcan.alliancecan.ca/query *)
license: MIT
compatibility: "Any host with curl and HTTPS access to docs-api.vulcan.alliancecan.ca."
metadata:
  version: "1.1.0"
  source: https://github.com/ualberta-rcg/drac-agent-skills/tree/main/skills/alliance-docs-rag
---

# Alliance docs (RAG API)

Semantic search over the Alliance wiki (https://docs.alliancecan.ca), updated
regularly. Needs HTTPS access to the API.

## Query

```bash
curl -s -X POST https://docs-api.vulcan.alliancecan.ca/query \
  -H 'Content-Type: application/json' \
  -d '{"question": "your question here", "top_n": 5}'
```

| Field | Required | Default | Notes |
|---|---:|---:|---|
| `question` | yes | — | English or French |
| `top_n` | no | `8` | 1–30; 3–5 focused, 8–10 broad |

Response: chunks with `content`, `source`, `similarity` (0–1; ≥ ~0.68 usually useful).

## Use results

- Extract the operational guidance; no raw wiki markup unless asked.
- Weak or partial chunks → retry with specific terms: cluster, tool, command, or
  service names; alternate wording.
- Still nothing → say so; proceed conservatively.

## Rules

- Docs = policy; system = reality. On a cluster, confirm live state (modules,
  partitions, GPU/GRES names, accounts, QOS, quotas, paths) locally.
- Cite the `source` page used.
- Prefer high-similarity chunks; cross-check policy and operational answers.
- Never invent clusters, node specs, GPU types, versions, quotas, policies, flags,
  account procedures, or paths.

## Related

- `alliance-slurm` — jobs, GPU/MIG, scheduling
- `alliance-cvmfs` — modules, software, Python envs
