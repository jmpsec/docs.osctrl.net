---
title: osctrl-frontend
description: The React operator frontend for managing osctrl through osctrl-api.
sidebar:
  order: 4
---

<figure class="component-hero diagram-hero">
  <img class="only-light" src="/img/components-osctrl-frontend-light.svg" alt="Operators reaching the frontend through nginx, which calls osctrl-api" />
  <img class="only-dark" src="/img/components-osctrl-frontend-dark.svg" alt="" aria-hidden="true" />
</figure>

The osctrl-frontend component is the operator UI for **osctrl**. It provides the browser experience for managing environments, nodes, queries, saved queries, carves, tags, users, settings and posture data.

It replaces the old `osctrl-admin` interface. New operator-facing improvements are built here, as a React single-page application that talks to [osctrl-api](/components/osctrl-api/) instead of rendering pages from a separate admin service.

In production, the frontend is built into static files and served by nginx or another static web server. API calls go to `osctrl-api`, usually through the same nginx entry point, so the browser can use same-origin cookies and keep the deployment simple.

## Tech Stack

The frontend is built with:

* React 19 and TypeScript 7,
* Vite 8 for development and production builds,
* TanStack Router, Query and Table for routing, API state and data grids,
* Tailwind CSS 4 and Radix UI primitives for the interface,
* react-hook-form and zod for forms and validation,
* Monaco Editor for query editing,
* Apache ECharts for charts,
* Vitest, Testing Library and Playwright for tests.

For local development, the Vite server runs from the `frontend/` directory and proxies `/api/*` requests to `osctrl-api`. In the Docker development stack, nginx exposes the frontend at `https://localhost:8444`.

## Live updates

When `service.eventsEnabled` is enabled on both `osctrl-api` and `osctrl-tls`, the frontend opens `/api/v1/events` streams for the views that benefit from quick refreshes: queries, carves, the node console, file explorer, alerts, service-command status, dashboard counters and node lists.

These events are lightweight invalidation hints. The frontend still uses REST for the real data and keeps polling fallbacks, so deployments can leave live updates off until Redis and proxy settings are ready for long-lived SSE connections.

## Dashboard

The dashboard summarizes the environments you can access. These panels cover the environment picked in the dashboard:

* **Node activity** stacks hourly status logs, query results, config and query requests over 12 hours, 24 hours or 7 days, with reported errors on top. Drag across the chart to zoom. Markers show when queries and carves were launched and when the configuration changed. They come from the audit log, so users who can't read the full audit log only see their own. A data table and an event list give the same information as text.
* **Fleet activity** is a heatmap of events per hour over the last 24 hours for up to 50 nodes, the most recently seen ones, listed busiest first. Routine check-ins count as events. It can be shown as a table.

**Fleet composition** shows nodes by platform. With several environments, select one to focus on it. The osquery version counts cover only the environments you can access.

## Nodes table

Drag a column border to resize it, or focus the border and use the arrow keys. Double-click the border or press Enter to reset all columns. Widths are saved in the browser.

### Saved views

**Save view** keeps the current filters, search, sort order and page size under a name, for the environment you are in. Your views are private. Environment admins can tick **Share with everyone who can see this environment**, and are the only ones who can replace or delete a shared view. Saving with a name that is already taken replaces that view.

A view holds no nodes: opening it runs the list with your own access. There can be up to 100 shared views per environment, and 100 private ones per user.

### Archive many nodes

Environment admins can select nodes and press **Archive…**. A preview lists each node and warns about the ones that are still active, since they will enroll again. Nothing changes until you confirm, and any node that could not be archived is listed afterwards. The same is available with [`osctrl-cli node archive`](/usage/osctrl-cli/node/#archive-nodes).

## Environment inactivity

Each environment config page can override the inactive-node threshold used by node filters, health, dashboard counts and inactive-node alerts. The default is inherited from the global `api/inactive_hours` setting, and the **Use global default** action removes the environment override.

## Auto-archive

Environment admins can turn on **Auto-archive** in the **Settings** tab of the environment config page, to archive nodes after 7 to 3650 days without a check-in. It is off by default. Before saving, it shows how many nodes would be archived within the hour. An archived node is removed from osctrl. If it comes back, it enrolls again and [gets its tags and history back](/usage/osctrl-cli/node/#hosts-that-come-back). See [auto-archive](/usage/osctrl-cli/environment/#auto-archive) for which nodes are kept.

## Schedule and packs

The **Schedule** and **Packs** tabs of the environment config page open as forms, where you can add, edit and remove scheduled queries and packs without writing JSON. **Edit as JSON** switches to the editor. Both change the same unsaved text, which is saved with the same button, and the forms keep the keys they don't show.

* A query has its SQL, interval, result type (changes or snapshot), platforms, minimum osquery version and percentage of hosts.
* **Only hosts tagged** limits a scheduled query or a pack to hosts with any of the ticked tags. Upgrade every `osctrl-tls` to 0.7.3 before using it. See [send queries only to tagged hosts](/usage/osctrl-cli/environment/#send-queries-only-to-tagged-hosts).
* **Import pack** reads an osquery pack file, and **Export** downloads a pack as one.
* Pack discovery queries are edited as JSON.

## Query status

The **Query status** tab of the environment config page shows environment admins how each scheduled and pack query did over the last 24 hours or 7 days: how many hosts reported out of those that can run it, when the last result came, and which error hosts hit. **View** opens the results across all hosts, newest first, with up to 20 rows of each.

Queries that are not snapshots send results only when something changed, so a host without results may be fine. The tab reads the logs in the database and stays empty when logs go only to another destination. See [schedule-status](/usage/osctrl-cli/environment/#schedule-status) for what is counted.

## Configuration history

The **History** tab of the environment config page lists the last 50 versions of the environment's osquery configuration, with who changed which sections and when. Environment admins can compare a version with the current configuration and restore it. A restore is recorded as a new version, so it can be undone. Flags are not part of the history. See [configuration history](/usage/osctrl-cli/environment/#configuration-history) for the CLI commands.

## Query warnings

The environment config page lists the saved scheduled and pack queries that osquery may not be able to run: broken SQL, empty queries, and tables or columns that osquery doesn't have. Pack discovery queries are checked too. The queries are never run, and a warning never stops a save.

Tables are checked against the list in [`osquery.tablesFile`](/configuration/#osquery-configuration) plus the environment's ATC tables. The list has gaps, such as `yara`, and doesn't know the tables that [extensions](/usage/osquery-extensions/) add, so ignore a warning about a table you know is there. Only the first statement of a query is checked.

## Query results

The query page shows a progress bar with how many targeted nodes succeeded, returned an error or haven't answered. Results with `pid` and `parent` columns, such as `SELECT pid, parent, name, path, cmdline FROM processes`, can also be shown as a **Process tree** per host, as a diagram or a list. The tree covers the results on the current page. The diagram draws up to 400 processes; the list has them all.

## Carve files chosen by a query

When you don't know the exact path of a file, **Choose files with a query** on the new carve page opens the query editor with a template that carves every path an inner query returns, for example by hash:

```sql
SELECT * FROM carves
WHERE carve = 1 AND path IN (
  SELECT path FROM hash
  WHERE path LIKE '/tmp/%'
    AND sha256 = '<sha256>'
);
```

Any on-demand query that selects from `carves` with `carve = 1` is recorded as a carve, and its files are listed with the other carves. It needs query access and the [full carve tier](/usage/rbac/#per-environment-access) in the environment.

## Node console

Each node detail page can open a live interactive console that runs osquery against that single node in real time. It's gated by the `osquery.console` [configuration](/configuration/#osquery-configuration) key on `osctrl-api` (and `query: true`) — disabled by default.

Besides `pwd`, `cd <path>`, `ls [path]`, `get <path>` (carve a file), `ps`, `sql <select ...>`, `osquery` (switch to raw query mode), `help` and `clear`, the console supports these built-in commands:

| Command | Arguments | What it queries |
|---|---|---|
| `hash` | `<path>` | File hashes (`hash`) |
| `mime` / `magic` | `<path>` | File type (`magic`) |
| `curl` | `<url>` | HTTP(S) request (`curl`) |
| `ports` | | Listening ports |
| `sockets` | | Open sockets (`process_open_sockets`) |
| `lsof` | `<pid>` | Open files for a process |
| `env` | `<pid>` | Environment variables for a process |
| `routes` | | Routing table |
| `dns` | | DNS resolvers |
| `users` | | Local users |
| `loggedin` | | Logged-in users |
| `sudoers` | | Sudoers |
| `autoruns` | | Autostart executables |
| `cron` | | Crontab entries |
| `launchd` | | launchd jobs (macOS) |
| `services` | | Services (Windows) |
| `tasks` | | Scheduled tasks (Windows) |
| `certs` | | Installed certificates |
| `diskenc` | | Disk encryption status |
| `os` | | OS version |
| `sysinfo` | | System info |
| `uptime` | | System uptime |
| `packages` | | Installed packages (platform-dependent) |
| `extensions` | | Browser extensions |
| `firewall` | | Firewall rules (platform-dependent) |

Type `.tables`/`.exit` inside `osquery` mode to list tables or return to the console.

The console prints the command list once warm-up finishes. **Tab** completes the command name (press it again to list several matches; in `osquery` mode only dot-commands are offered), and **↑**/**↓** step through earlier commands, starting with the session history. Tab on an empty line still moves focus.

## File explorer

Each node detail page also offers a **File Explorer** tab: a tree view of that node's filesystem, browsed live over osquery. It's gated by the `osquery.fileExplorer` [configuration](/configuration/#osquery-configuration) key on `osctrl-api` (and `query: true`) — disabled by default.

Opening the tab creates a file explorer session for that node, rooted at the platform default (`/` on Linux/macOS, `C:\` on Windows), and closes it when you leave the page. Expanding a directory dispatches a hidden distributed query (`select ... from file where directory = ...`) and renders the results as child rows; selecting a file dispatches a `stat`-style query (`select ... from file where path = ...`) and shows its path, type, size, mode, uid/gid, and modified/accessed/changed times in the details pane.

From the details pane you can carve the selected file directly — it starts a regular [carve](/usage/osctrl-cli/carve/) for that path on the node and links to the resulting carve once it's created.

The file explorer reuses the same session-priming and query-acceleration mechanism as the [node console](#node-console): opening the tab also dispatches a lightweight `osquery_info` query so live version/uptime metadata shows in the header, and its presence in the node's queue can trigger accelerated polling when `osquery.accelerated` is enabled.

## Alerts

The **Alerts** page (nav item hidden unless enabled) lets an operator define rules that watch osquery traffic and node liveness, and dispatch matches to notification channels. It's gated end-to-end by `service.alertsEnabled` — disabled by default, and changing it requires restarting `osctrl-api` and `osctrl-tls`. See the [Alerts CLI reference](/usage/osctrl-cli/alert/) for the equivalent `osctrl-cli alert` commands.

A rule watches one **source**:

| Source | Fires on |
|---|---|
| `result_log` | Scheduled-query result rows matching the rule's pattern |
| `status_log` | osquery daemon status messages, filtered by severity (`error`/`warning`/`any`) |
| `query_log` | On-demand distributed query results |
| `node_inactive` | A node crosses the environment's inactive-hours threshold (periodic sweep, not log-driven) |
| `node_recovered` | A previously-inactive node is seen again (only evaluated when such a rule exists) |
| `vuln_finding` | A node gains an open confirmed [vulnerability finding](/usage/vulnerabilities/) |
| `baseline_drift` | A node stops matching a declared [baseline](/usage/baselines/#alerts). Needs `baselineEnabled` |
| `santa_event` | A [Santa](/usage/santa/#events-in-log-sinks-and-alert-rules) execution event matching the rule's pattern |
| `santa_file_access` | A Santa file access rule violation matching the rule's pattern |

For log-based sources, `matchType` is `substring` (case-insensitive) or `regex`, and an optional `matchField` narrows the match to one field instead of every column in the row. A rule can be scoped globally, to one environment, or pinned to a single node — the node detail page shows which rules currently cover it and why. Repeat matches are deduplicated by a per-rule cooldown (15 minutes by default). **Group by** sets what the cooldown keeps apart: `detail` (default; rule, entity and matched detail), `entity`, `node`, or `rule` (one notification per rule fleet-wide). A **digest** window (1 to 1440 minutes) buffers matches per group in Redis and sends one summary with the match count when the window closes, checked every 30 seconds; Santa approval requests with Slack buttons are never digested, and without Redis matches are sent immediately.

Seven channel types are available, each with its own dynamic config form and a "test" button to send a synthetic notification before saving:

* **Webhook** — HTTPS/HTTP POST of the alert as JSON, optionally HMAC-signed (`secret`). The URL is treated as a secret and shown as `***` after saving; refuses to target loopback/private/link-local addresses unless `allowPrivateTargets` is set, and retries transient failures with backoff.
* **Email** — SMTP delivery (`host`, `port`, `username`, `password`, `from`, `to`, `starttls`).
* **Slack** — bot message (`token`, `channel`); with `signingSecret` set, Santa approval requests get Approve and Deny buttons; point the Slack app's interactivity request URL at `https://<osctrl-api>/api/v1/slack/interact/<channel id>`.
* **Microsoft Teams** — incoming webhook (`url`, treated as a secret).
* **PagerDuty** — Events API v2 trigger (`routingKey`, `severity`), with a stable dedup key per rule and entity.
* **Opsgenie** — Alert API create (`apiKey`, `priority` `P1`–`P5`), with a stable alias per rule and entity.
* **AWS SNS** — publish to a topic (`topicArn`, `region`) with the default AWS credential chain; no AWS keys are stored.

Webhook, Teams, PagerDuty and Opsgenie share the private-target check and make up to three attempts on connection errors, `429` and `5xx`; Slack and SNS have no retry loop of their own. There is no per-provider rate limiter: size the cooldown or digest for the provider's quota.

The **Rules**, **Channels**, **History** and **Suppressions** tabs cover rule/channel CRUD, a log of dispatched and muted alerts, and silences and acknowledgements; an **Apply** action hot-reloads the current rules/channels into `osctrl-tls` without a restart.

The **Suppressions** tab mutes alerts without editing rules:

* **Silences** mute every match in a time window, scoped by environment, rule, tag, node and matched entity; empty fields widen the scope. A start time in the future makes it a **maintenance window**. A tag scope matches nodes carrying the tag at match time, and a silence naming a deleted tag matches nothing.
* **Acknowledgements** record who is handling one rule's alerts, optionally for one node or entity, and mute its repeats until an expiry. They can be created from a History row and cannot be scoped by tag.

Both are listed as active, scheduled or expired, need the alert-admin role to create or revoke, and apply at once on every `osctrl-tls` replica without **Apply**. A muted match reaches no channel and does not consume the cooldown; History shows it as `silenced` or `acknowledged` with the owner, at most once per suppression, rule and entity per cooldown window. Revoking keeps the row for audit. Alert admins can list tags (`GET /api/v1/tags`) so the tag scope picker works without the read-only admin role.

## Baselines

With `baselineEnabled`, each environment gets a **Baselines** page for [baseline drift detection](/usage/baselines/). It lists the baselines with how many nodes match, drifted or are unknown, and warns when the schedule doesn't collect a baseline's query. Selecting one lists its nodes with the differences found and how long they have been drifting. Environment admins create and edit baselines there, and can fill the expected values from a node's latest result.

Node detail pages get a **Baselines** tab, and the node list a **Drifted** filter that combines with the status and platform filters. All of them need a query or carve [tier](/usage/rbac/#per-environment-access) in the environment, or the read-only admin role.

## Log Sinks

The **Log Sinks** page manages where osquery logs (status, result, query, carve metadata/data) and Santa events (`santa`, `santa.file_access`) get exported, live — gated by `service.logSinksEnabled` (default `true`). It's the operator-facing side of the same `logger:` YAML section documented in [Configuration](/configuration/#log-sinks): that YAML only seeds this table on first boot, and from then on this page (or the `/api/v1/log-sinks` API) is the source of truth.

An operator can run multiple sinks at once, enable/disable each independently, scope them per environment, and route specific data categories to specific sinks — a form per sink type is generated dynamically from the sink type registry, so adding a new sink type needs no frontend changes. Each sink's row shows a live byte/export counter. A sink edited here is marked as DB-sourced and stops picking up further YAML changes until it's deleted or explicitly **reverted**; a **clone** action copies a working sink set from one environment to another; **Apply** hot-reloads `osctrl-tls`'s exporters in place — faster than the Service Config API's restart-based apply, but it can drop logs that were mid-flight to a replaced exporter.

## Auth Providers

The **Auth Providers** page — gated by `service.authProvidersEnabled` (default `true`) — lets an operator review, test, and edit the SAML and OIDC settings documented in [Auth providers](/usage/auth-providers/) from the UI instead of only through YAML, including fetching an IdP's SAML metadata by URL and reverting a provider back to its YAML-seeded values.

At v0.5.8 this is a management layer over the **existing single-SAML/single-OIDC login model**, not concurrent multi-provider login: the actual `/api/v1/auth/{oidc,saml}/...` login routes are still built once at startup from the classic `saml.enabled`/`oidc.enabled` YAML flags, the same as before this page existed. Treat it as a live editor and test bench for that one active SAML config and one active OIDC config, not as a way to run several independent SAML/OIDC providers side by side yet.

## Roles and access

Navigation, pages and controls follow the signed-in user's [global roles and per-environment tiers](/usage/rbac/), read from `/api/v1/users/me`; the server stays authoritative. The **Users** page edits roles, query/carve tiers and tag grants, the **Tags** page marks tags sensitive, and the environment config page has a **Sensitive paths** tab.

## Health

With `healthEnabled`, the **Health** page shows component status and whether this release is up to date. Superusers can press **Check now** to repeat the version check, at most once a minute. The button is hidden with `versionCheck: false`.

## Posture

With `postureEnabled`, the **Posture** tab of a node has a **Risk by category** chart: the share of possible risk points in each category, where lower is better. It follows the checks selected for the score.

## Santa

With `santaEnabled`, environment admins get a **Santa** page per environment with Rules, Events, Machines, Requests, Reports, File access, Changes and Settings tabs, plus a binary detail view for each file hash. Approvers who are not environment admins see only the Requests tab. The Reports tab exports the report as CSV or JSON and can apply LOCKDOWN to selected machines as node overrides. Node detail pages of macOS nodes show a Santa mode overrides panel to environment admins. Users whose software was blocked get a standalone request page outside the application shell, and approvers get a decision page for the links in request notifications. See [Santa sync server](/usage/santa/).
