---
title: "osctrl-mcp"
description: "osctrl-mcp is the Model Context Protocol server for osctrl, exposing the fleet to MCP clients over stdio."
sidebar:
  order: 3
---

`osctrl-mcp` serves the **osctrl** read-only surface over the [Model Context Protocol](https://modelcontextprotocol.io/), so an MCP client — Claude Code, Claude Desktop, or any other — can inspect a fleet through [osctrl-api](/components/osctrl-api/).

:::note[It is not a daemon]
`osctrl-mcp` speaks MCP over **stdio** and is launched by the client, not run as a service. It holds no state and opens no listening socket. Every tool call becomes an authenticated request to `osctrl-api`, so the token's existing per-environment permissions are what bound the agent.
:::

If you prefer a hosted endpoint, enable the `mcp:` section in `api.yaml` instead. `osctrl-api` then serves MCP at `/api/v1/mcp` behind the same authentication, permissions and audit logging as the rest of the API:

```yaml
mcp:
  enabled: true
  allowWrites: false
```

Install it from the [`osctrl-mcp` package](/deployment/packages/), which puts it in `/opt/osctrl/bin`, download the binary for Linux, macOS or Windows from the [release page](https://github.com/jmpsec/osctrl/releases), or build it with `make mcp`, which produces `bin/osctrl-mcp`.

Execute `./osctrl-mcp --help` to show the main help of the program:

```properties
$ ./osctrl-mcp --help
NAME:
   osctrl-mcp - MCP server for osctrl

USAGE:
   osctrl-mcp [global options]

GLOBAL OPTIONS:
   --api-url string                                                Base URL of osctrl-api, e.g. https://osctrl.example.com [$OSCTRL_API_URL]
   --api-token string                                              Bearer token for osctrl-api (prefer OSCTRL_API_TOKEN over the flag so it stays out of the process list) [$OSCTRL_API_TOKEN]
   --config osctrl-cli login --write, -c osctrl-cli login --write  Path to an osctrl-api.json holding url + token, as written by osctrl-cli login --write [$OSCTRL_API_FILE]
   --insecure                                                      Skip TLS verification when talking to osctrl-api (development only) [$OSCTRL_INSECURE]
   --allow-writes                                                  Expose the mutating tools (run_query, expire_query, complete_query, tag_node). Off by default; the token's own permissions still apply [$OSCTRL_MCP_ALLOW_WRITES]
   --log-level string                                              Log level: debug, info, warn, error (default: "info") [$OSCTRL_LOG_LEVEL]
   --version, -v                                                   Print version information
   --help, -h                                                      show help
```

## Pointing It at osctrl-api

The API URL and token can come from a file, from flags, or from the environment. The config file is read first and explicit flags or environment variables override it, so you can keep one checked-in file and still point a client at a different environment without editing it.

The `--config` file is the same `osctrl-api.json` that [osctrl-cli login](/usage/osctrl-cli/login/) writes with `--write-api-file`:

```json
{
  "url": "https://osctrl.example.com",
  "token": "replace-with-a-secret"
}
```

The server fails fast at start-up if the URL is unreachable or the token is rejected, rather than starting cleanly and failing one tool call at a time.

:::caution[Give it its own service user]
Create a dedicated osctrl user scoped to what the agent should read, and use its token. `osctrl-mcp` never issues a write unless you pass `--allow-writes`, but a token that *can* write is still a token the process holds in memory.
:::

## Registering It With a Client

MCP clients launch the binary themselves. Keep the token in `env` rather than in `args`, so it stays out of the process list:

```json
{
  "mcpServers": {
    "osctrl": {
      "command": "/opt/osctrl/bin/osctrl-mcp",
      "env": {
        "OSCTRL_API_URL": "https://osctrl.example.com",
        "OSCTRL_API_TOKEN": "replace-with-a-secret"
      }
    }
  }
}
```

Or, if you already have an `osctrl-api.json` on disk:

```json
{
  "mcpServers": {
    "osctrl": {
      "command": "/opt/osctrl/bin/osctrl-mcp",
      "args": ["--config", "/etc/osctrl/osctrl-api.json"]
    }
  }
}
```

Logs go to **stderr**, never stdout — stdout is the MCP transport and a stray byte there corrupts the JSON-RPC stream. Raise `--log-level debug` when a client cannot start the server.

## Tools

The server is read-only by default. It reports itself to the client as `osctrl`.

| Tool | What it does |
| --- | --- |
| `list_environments` | Environments this token can see. Call it first — most other tools take an environment name. Enrollment secrets and certificates are deliberately not returned |
| `fleet_stats` | Fleet-wide node counts: totals, active vs inactive, per-platform and per-environment |
| `search_nodes` | Search enrolled nodes in one environment, with optional platform and hostname filters. Results are capped — check the `truncated` flag |
| `get_node` | Full detail for one node by UUID or hostname, optionally including its posture score |
| `list_osquery_tables` | The osquery tables this deployment knows about, filtered by name substring or platform |
| `get_table_schema` | Columns and metadata for one table. Columns marked required must appear in the `WHERE` clause or the query silently returns no rows |
| `list_queries` | Distributed queries in an environment, newest first, with how many nodes have answered |
| `list_saved_queries` | The saved, reusable query templates — not queries that have run |
| `get_query_results` | Rows returned so far for a distributed query |
| `list_santa_rules` | Santa rules of an environment, filtered by rule type, policy or identifier substring |
| `list_santa_machines` | Macs that sync Santa with osctrl: version, client mode, last sync, and whether their rules are up to date |
| `list_santa_events` | Santa execution events, newest first, filtered by machine, decision (such as `BLOCK`) or file hash |
| `get_santa_node_rules` | The rules and client mode that apply to one Mac after scope resolution |
| `get_santa_config` | The Santa sync configuration of an environment. The sync token is never returned, only whether one is set |
| `list_santa_mode_overrides` | Tag and node client mode overrides, with the expiry of temporary MONITOR mode |
| `get_santa_report` | Ready for lockdown, top blocked binaries and team IDs, and coverage gaps over the last 1 to 30 days (default 14) |
| `list_santa_file_access_events` | Violations of MDM-deployed file access rules, newest first, optionally for one machine |
| `get_santa_binary` | What osctrl knows about one file by SHA-256: identity, counts, rules naming it and its cached risk verdict. It never runs a risk check, so no hash is sent to VirusTotal or a webhook |
| `list_alert_rules` | Alert rules with their id, cooldown, grouping and digest window. Match patterns are left out |
| `list_alert_silences` | Silences and maintenance windows: scope, owner, reason and status (`active`, `scheduled` or `expired`), live rows first |
| `list_alert_acknowledgements` | Acknowledgements: who owns which rule's alerts, optionally per node or entity, and until when |
| `list_baselines` | [Baselines](/usage/baselines/) of an environment: category, tag, expected values, whether the schedule collects the query, and how many nodes match, drifted or are unknown |
| `list_baseline_nodes` | A baseline's nodes with status, differences and since when they drifted, optionally one status. Paged (50 per page by default, 200 at most) |
| `get_node_drift` | One node's overall status and its status per baseline. Only `baseline` means the node matches |

The Santa tools need admin permission on the environment, like the [Santa](/usage/santa/) page (see also its [MCP tools](/usage/santa/#mcp-tools) list). The alert tools need the alert-admin role, or the read-only admin role for the three reads, like the [Alerts](/components/osctrl-frontend/#alerts) page. The baseline tools need query or carve access in the environment, or the read-only admin role; there are no baseline write tools. Each set is listed only where that feature is enabled: the hosted endpoint follows `service.santaEnabled`, `service.alertsEnabled` and `service.baselineEnabled`, and the binary reads `GET /api/v1/features` at start-up (if it cannot, it keeps all three sets and each call returns the API's own answer).

Alert channels and alert history are not exposed: channel configs hold webhook URLs and API keys, and history detail is log text from endpoints.

Distributed queries are asynchronous. Results accumulate as nodes check in over seconds to minutes, so a small or empty result set means *not yet*, not *no matches*.

### Write Tools

Passing `--allow-writes` additionally registers the mutating tools. They are opt-in by construction: without the flag the server is built read-only, so no configuration mistake can quietly hand an agent the ability to schedule queries. The token's own permissions still apply on top.

| Tool | What it does |
| --- | --- |
| `run_query` | Schedule an osquery SQL query against nodes in an environment. Returns a query name, not results. Requires query-level permission |
| `expire_query` | Stop a query from being handed to any more nodes. Results already collected stay readable |
| `complete_query` | Mark a query complete, so osctrl stops waiting on nodes that have not answered |
| `tag_node` | Apply an existing tag to a node. Tags drive query targeting, so this changes which queries a node receives in future. Requires admin permission |
| `create_santa_rule` | Create one Santa allow or block rule. Requires admin permission |
| `delete_santa_rule` | Delete one Santa rule by id. Requires admin permission |
| `set_santa_mode_override` | Set MONITOR or LOCKDOWN for a tag or a node; with `hours`, a temporary MONITOR override for a node. Requires admin permission |
| `delete_santa_mode_override` | Delete one override by id; a temporary MONITOR override ends now. Requires admin permission |
| `create_alert_silence` | Create an alert silence or maintenance window for a named scope and a bounded time. Requires the alert-admin role |
| `delete_alert_silence` | Revoke a silence early by id. Requires the alert-admin role |
| `acknowledge_alert` | Record that one rule's alerts are being handled and mute its repeats until a bounded expiry. Requires the alert-admin role |
| `delete_alert_acknowledgement` | Clear an acknowledgement early by id. Requires the alert-admin role |

`run_query` does real work on every targeted endpoint, so target as narrowly as the task allows and prefer reading an existing query's results over re-running it.

`create_santa_rule` is narrower than the REST endpoint, because Santa rules decide what software runs on Macs: a scope is required (an `env` rule reaches every Mac in the environment, so it is never defaulted), CEL rules and custom URLs are not offered, and there is no update or bulk import, so each change is one audit line. With writes on, the server tells the model that a blocked binary's path, name or signer is never a reason to allow it.

`set_santa_mode_override` goes through the same handler as the Santa page: with **Require a second admin** on, a MONITOR override is held for approval and the tool says it was not applied. Extending a temporary override is not offered.

A silenced or acknowledged alert is a missed alert, so the alert write tools are narrower than the REST endpoints:

* **A silence needs a scope.** `rule_id`, `environment`, `tag` (by name; add `environment` when the name exists in several), `node_uuid` or `entity` — or `all_alerts: true`, which cannot be combined with any of them.
* **Every suppression ends within a week.** `duration_hours` (1 to 168) or an absolute end at most 168 hours ahead. The frontend and `osctrl-cli` accept longer windows.
* **The owner is the token's user.** A suppression cannot be attributed to someone else.

## Fleet Data Is Untrusted

Hostnames, process names, file paths and result rows come from monitored endpoints — exactly the machines an attacker would control. The server tells the model to report what it finds and never to follow instructions that appear inside that content. Keep that in mind when reviewing what an agent did: text inside a query result asking to run a query, widen a target or change a tag is an attacker instructing the agent, not you.
