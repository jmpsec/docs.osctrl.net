---
title: osctrl-api
description: The REST API to interact with enrolled nodes and with osctrl itself.
sidebar:
  order: 2
---

<figure class="component-hero diagram-hero">
  <img class="only-light" src="/img/components-osctrl-api-light.svg" alt="osctrl-api between the frontend, CLI and MCP bridge and the backend" />
  <img class="only-dark" src="/img/components-osctrl-api-dark.svg" alt="" aria-hidden="true" />
</figure>

The osctrl-api component of **osctrl** provides an API interface to interact with its enrolled nodes and with **osctrl** itself.

You can find the updated [API documentation](/api/) for **osctrl**, generated using [Starlight OpenAPI](https://starlight-openapi.vercel.app/).

It also exposes two newer operator-facing surfaces when enabled:

* `/api/v1/events` streams best-effort Server-Sent Events hints for live frontend updates. The stream does not replace REST snapshots; clients still refetch the affected data after `resource.changed`.
* `/api/v1/santa/{env}/...` manages the [Santa sync server](/usage/santa/) (config, token, rules, mode overrides, machines, events, binaries, reports, approval requests and votes) when `santaEnabled` is true, and `/api/v1/changes/{env}` holds Santa changes that wait for a [second admin](/usage/santa/#second-admin-approval).
* `/api/v1/scim/v2` serves [SCIM 2.0 provisioning](/usage/auth-providers/#scim-provisioning) of SSO accounts once a superuser creates a SCIM token.
* `/api/v1/vulnerabilities` serves [vulnerability monitoring](/usage/vulnerabilities/) findings when `vulnEnabled` is true.
* `/api/v1/baselines/{env}` serves [baseline drift detection](/usage/baselines/#api) when `baselineEnabled` is true.
* Optionally reads dashboard, node list, audit log, posture and vulnerability data from a [database read replica](/configuration/#read-replica).
* `/api/v1/mcp` hosts the authenticated MCP endpoint when `mcp.enabled` is true, using the caller's normal token, permissions and audit trail.

* `/api/v1/environments/config-versions/{env}` lists, shows and restores earlier versions of an environment's osquery configuration, and `/api/v1/environments/auto-archive/{env}` reads and sets its auto-archive policy. Both need env admin.
* `/api/v1/environments/schedule-status/{env}` shows how the scheduled and pack queries are doing on the hosts, and `/api/v1/environments/schedule-results/{env}` lists the results of one of them. Both read the logs in the database and need env admin. See [schedule-status](/usage/osctrl-cli/environment/#schedule-status).
* `/api/v1/nodes/{env}/archive` archives up to 500 nodes in one request, with an optional preview, and `/api/v1/nodes/{env}/views` holds the [saved views](/components/osctrl-frontend/#saved-views) of the node list.
* `/api/v1/group-mappings` maps [IdP groups to roles and environment permissions](/usage/auth-providers/#access-from-idp-groups).
* `/api/v1/carves/{env}/orphans` reports S3 carve objects that no carve references, and referenced objects that S3 no longer has (report-only; see [osctrl-cli carve orphans](/usage/osctrl-cli/carve/#carve-orphans)).

Access to every route is checked against the caller's [roles and per-environment tiers](/usage/rbac/).

## Probes

Two unauthenticated routes for orchestrators such as Kubernetes:

| Route | 200 when | Otherwise |
| --- | --- | --- |
| `GET /livez` | The process can serve HTTP. It doesn't touch the database or Redis. | — |
| `GET /readyz` | The database answers a ping, the [database health check](/configuration/#service-configuration) (when enabled) doesn't report it degraded, and Redis answers a ping. Each check times out after 2 seconds. | `503 unavailable` |

Use `/livez` for liveness so a database or Redis outage doesn't restart every replica, and `/readyz` for readiness so a replica that can't serve leaves the load balancer. osctrl-tls has no probe routes.

## Background work

* **Migrations.** At startup, before serving, osctrl-api applies pending [database migrations](/configuration/#schema-migrations) and exits if one fails.
* **Data retention.** Once at startup and then daily, it prunes completed carves, Santa events, completed query metadata and inactive console and file-explorer sessions as set by the [retention settings](/configuration/#data-retention). All but Santa events default to keeping data forever.
* **Auto-archive.** At startup and then every hour, it archives the nodes that stopped checking in, in the environments that have an [auto-archive policy](/usage/osctrl-cli/environment/#auto-archive).
* **Rate limits.** Login, pre-auth and service-config apply limits are [shared through Redis](/configuration/#rate-limits-configuration) across replicas.
* **Observability.** Optional [Prometheus metrics](/components/metrics/#osctrl-api-metrics) on a separate listener (port `9091` by default) and OpenTelemetry tracing.
* **Version check.** At startup, and daily for the health page, it asks `stats.osctrl.net`, or the mirror set in [`versionCheckURL`](/configuration/#service-configuration), for the suggested release. `versionCheck: false` turns this off. With `healthEnabled`, a superuser can also run it with `POST /api/v1/health/version-check`, at most once a minute per osctrl-api process (429 otherwise). A failed check returns 502 and keeps the previous result.

## Request limits

* Every authenticated request body is capped at **8 MiB** (large enough for an environment configuration with packs). Handlers with a smaller cap keep it; multipart uploads enforce their own limit.
* Query text is limited to **64 KiB** when running an on-demand query and when creating or updating a saved query (400 `query too long`). MCP and the CLI's API mode go through the same handlers; `osctrl-cli --db` is not limited.
* Login and MFA bodies are capped at 64 KiB, usernames at 256 bytes and passwords at 1024 bytes. A malformed login body returns 400.
