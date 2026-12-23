---
title: "Baseline drift detection"
description: "Declare the values nodes should report for a scheduled query, and see which nodes match, drifted or can't be judged."
sidebar:
  order: 4
---

A baseline declares the values a set of nodes should report for one scheduled osquery query. osctrl compares each node's latest result with it and tells you which nodes match, which drifted and which can't be judged. Typical uses are driver versions on a GPU pool, or the agent version on every production host.

Off by default. Set `--baseline-enabled` (`SERVICE_BASELINE_ENABLED`, or `service.baselineEnabled` in YAML) on **both** osctrl-tls and osctrl-api, then restart them. It doesn't need posture.

| | Off (default) | On |
| --- | --- | --- |
| Tables | Not created | `baselines`, `baseline_evidence`, `baseline_status` |
| osctrl-tls | `osctrl:baseline:` results only go to the log sinks | Results are also stored, and nodes are compared every minute |
| osctrl-api | Routes return 404; `drifted=` on the node list returns 400 | [Routes](#api) registered |
| `GET /api/v1/features` | `baselines: false` | `baselines: true` |

Turning it off stops storage and evaluation, but nodes keep running the scheduled queries until an admin removes them from the schedule.

## Quick start

1. Add a snapshot query named `osctrl:baseline:<category>` to the environment's schedule, from the environment config page or the [CLI](/usage/osctrl-cli/environment/). The category is 1 to 64 characters from `a-z`, `0-9`, `_` and `-`:

   ```json
   "osctrl:baseline:gpu": {
     "query": "SELECT driver_version AS driver, cuda_version AS cuda FROM nvidia_gpu_info;",
     "interval": 3600,
     "snapshot": true
   }
   ```

2. Declare the expected values, from the **Baselines** page of the environment or with [osctrl-cli baseline](/usage/osctrl-cli/baseline/):

   ```bash
   osctrl-cli baseline create -e prod -n gpu-pool -c gpu --tag gpu \
     --expected '{"driver": ["560.35.*"], "cuda": ["12.6"]}'
   ```

3. Check the result. Every node reads `unknown` until it has reported and the next one-minute sweep has run:

   ```bash
   osctrl-cli baseline list -e prod
   osctrl-cli baseline nodes -e prod -i 1 --status drifted
   ```

## Collecting data

* **Snapshot only.** Differential results are ignored, because they aren't the whole result. A baseline whose query is scheduled without `snapshot` is refused (400). One whose query isn't scheduled at all is accepted and reported as `collection: missing`.
* **Latest only.** osctrl keeps the newest snapshot per node and category. Results are never merged.
* **Size.** A result over 256 KiB is stored without its rows, and the node is `unknown`.
* **Packs aren't read.** The query must be in the schedule, or in the node's [configuration override](/usage/node-overrides/).

## Expected values

`expected` maps each result column to its allowed values. A value ending in `*` matches by prefix (`560.35.*`); a `*` anywhere else is literal. Numbers are compared as text, so `12.6` matches `"12.6"`.

Limits: 20 columns per baseline, 50 values per column, 256 characters per value and 50 baselines per environment.

A baseline applies to every node of its environment, or only to the nodes carrying one tag.

## Node status

| Status | When |
| --- | --- |
| `baseline` | Every row has an allowed value in every expected column. The frontend shows it as **Matches**. |
| `drifted` | A row has a value that isn't allowed, or the query returned no rows. |
| `unknown` | There is no usable result, or an expected column is missing and no value mismatched. |

A result is usable when it isn't oversized, was collected within the baseline's maximum age (1440 minutes by default), comes from the node's current environment, and arrived after the node last enrolled. A node that re-enrolls is `unknown` until it reports again.

Up to 10 differences are kept per node, each with the column, the value found and the allowed values.

osctrl-tls re-evaluates nodes whose result or baseline changed once a minute, on one replica at a time. It records when a node started drifting; that time survives a spell of `unknown` and is cleared only when the node matches again.

:::caution[Unknown is not healthy]
Only `baseline` means the node matches. Treat `drifted`, `unknown` and `none` (no baseline applies) as "don't assume this node matches".
:::

## Gating a scheduler

Ask for one node's status before placing work on it, and continue only when `status` is `baseline`:

```bash
osctrl-cli -o json baseline drift -e prod -u <node-uuid>
```

This evaluates the node's stored result live. Lists and counts read the statuses of the last sweep, so they can lag by up to a minute after a baseline changes or a node re-enrolls.

## Access

Reading needs a query or carve [tier](/usage/rbac/#per-environment-access) in the environment, or the read-only admin role, and only covers the nodes in that scope. Creating, changing and deleting baselines needs environment admin and is written to the audit log.

## Alerts

With `--alerts-enabled` also on in osctrl-tls, a `baseline_drift` [alert rule](/components/osctrl-frontend/#alerts) sends one notification when a node enters `drifted`:

```text
gpu-node-29 (gpu): driver 550.54 (expected 560.35.*)
```

* The match value is an exact baseline name. Leave it empty to cover every baseline.
* Node scope, channels, cooldown, silences, grouping and digests work as for other sources. Use a digest if one baseline edit could drift many nodes at once.
* A node that goes `drifted`, `unknown`, `drifted` alerts once. Missing or stale data never alerts.
* The rules are [gated like log content](/usage/rbac/#global-roles), because their details carry values reported by nodes. The API refuses new ones while baselines are off.

```bash
osctrl-cli alert rule-create -n gpu-drift -s baseline_drift -v gpu-pool -e 1 --channels 1
osctrl-cli alert apply
```

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET`, `POST` | `/api/v1/baselines/{env}` | List baselines with node counts, or create one |
| `GET`, `PATCH`, `DELETE` | `/api/v1/baselines/{env}/{id}` | Read, replace or delete one. `PATCH` replaces every field |
| `GET` | `/api/v1/baselines/{env}/{id}/nodes` | Its nodes and their status (`status`, `page`, `page_size`) |
| `GET` | `/api/v1/nodes/{env}/node/{uuid}/drift` | One node's status, evaluated live |
| `GET` | `/api/v1/nodes/{env}/node/{uuid}/baseline-evidence/{category}` | The node's stored result |
| `GET` | `/api/v1/nodes/{env}?drifted=true` | Nodes drifted from any enabled baseline |

[osctrl-mcp](/usage/osctrl-mcp/#tools) offers the same data to MCP clients through three read-only tools.

## Known limits

* A missing row isn't detected: if a host reports seven of its eight GPUs, only those seven are checked.
* If the alert dispatch queue is full, a drift notification is dropped. The node's stored status is still correct.
* Values are what osquery reports. A driver that is installed but not loaded reads as installed.
