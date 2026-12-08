---
title: Metrics
description: Instrumentation for osctrl operations, to assess performance at scale.
sidebar:
  order: 8
---

<figure class="component-hero diagram-hero">
  <img class="only-light" src="/img/components-metrics-light.svg" alt="osctrl-tls and osctrl-api reporting metrics" />
  <img class="only-dark" src="/img/components-metrics-dark.svg" alt="" aria-hidden="true" />
</figure>

The metrics component of **osctrl** provides instrumentation for the following operations:

* Receiving requests to osctrl-tls,
* Receiving requests to osctrl-api,
* Generating errors during normal operations in osctrl-tls and osctrl-api.

:::note
If the number of enrolled nodes is large enough, these metrics will generate valuable data to assess the performance of **osctrl**.
:::

The default provisioning of **osctrl** does install [InfluxDB](https://www.influxdata.com/products/influxdb-overview/) + [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) + [Grafana](https://grafana.com/) to act as the metrics component, but any monitoring solution that follows the push model, should work as well.

## Prometheus listener

With `metrics.enabled` (`--metrics-enabled`), each service serves `/metrics` on a separate listener: `127.0.0.1:9090` for osctrl-tls and `127.0.0.1:9091` for osctrl-api by default. See [Metrics Configuration](/configuration/#metrics-configuration).

## osctrl-api metrics

| Metric | Type | Meaning |
| --- | --- | --- |
| `osctrl_api_requests_total{method,route,status}` | counter | Requests handled |
| `osctrl_api_request_duration_seconds{method,route,status}` | histogram | Request duration |
| `osctrl_api_requests_in_flight` | gauge | Requests being served |
| `osctrl_api_retention_pruned_total{class}` | counter | Rows or objects removed by the [data retention](/configuration/#data-retention) worker; `class` is `santa_events`, `santa_requests`, `santa_changes`, `carves`, `queries`, `console_sessions` or `file_explorer_sessions` |

`route` is the matched route pattern (`unmatched` when none matched), never the raw path.

## Shared metrics

Both services export these when metrics are enabled:

| Metric | Type | Meaning |
| --- | --- | --- |
| `osctrl_db_pool_open_connections{role}` | gauge | Open database connections |
| `osctrl_db_pool_in_use_connections{role}` | gauge | Connections in use |
| `osctrl_db_pool_idle_connections{role}` | gauge | Idle connections |
| `osctrl_db_pool_max_open_connections{role}` | gauge | Pool limit (`maxOpenConns`) |
| `osctrl_db_pool_wait_count_total{role}` | counter | Times a caller waited for a connection |
| `osctrl_db_pool_wait_duration_seconds_total{role}` | counter | Time spent waiting for a connection |
| `osctrl_cache_hits_total{cache_name}`, `osctrl_cache_misses_total{cache_name}`, `osctrl_cache_evictions_total{cache_name}` | counter | In-process cache activity |
| `osctrl_cache_items{cache_name}` | gauge | Items held per cache |

`role` is `primary`, plus `read` when a [read replica](/configuration/#read-replica) is configured. A rising wait count means `maxOpenConns` is too low for the load.

## Tracing

Both services can also export OpenTelemetry traces over OTLP HTTP (`--tracing-enabled`, off by default). See [Service Configuration](/configuration/#service-configuration).

## osctrld metrics

With `--metrics-enabled` and `osctrld.enabled`, `osctrl-tls` also exports gauges and counters about hosts running [osctrld](/usage/osctrld-daemon/):

| Metric | Type | Meaning | Aggregate across replicas |
| --- | --- | --- | --- |
| `osctrld_osquery_down{environment}` | gauge | Nodes whose report is under 15 minutes old and says `osqueryd` is down | `max by (environment)` |
| `osctrld_osquery_behind{environment}` | gauge | Nodes below their effective osquery target (registered when the version library is enabled) | `max by (environment)` |
| `osctrld_osquery_rollout_paused{environment}` | gauge | 1 while the environment's latest rollout is paused | `max by (environment)` |
| `osctrld_rollbacks_total{environment,kind,stage}` | counter | Flags/extensions rollbacks reported by hosts | `sum` |
| `osctrld_osquery_upgrade_rollbacks_total{environment}` | counter | osquery upgrades rolled back | `sum` |

The gauges are read from the database ([read replica](/configuration/#read-replica) when one is configured), so every replica exports the same value; a database error exports nothing for that scrape. Pair an alert on them with an `absent()` rule if a database outage must not resolve it.

## osctrl-tls protection metrics

| Metric | Type | Meaning |
| --- | --- | --- |
| `osctrl_tls_log_backpressure_total` | counter | Log requests answered 503 because the in-flight log budget was full |
| `osctrl_tls_unknown_environment_total{handler}` | counter | Requests for an environment UUID that doesn't exist; the label is the handler name, never the UUID |
| `santa_auth_audit_dropped_total` | counter | Failed [Santa](/usage/santa/) authentications not written to the audit log because of the per-environment cap |

Request duration metrics are labelled by the registered route rather than the raw URL path, so unauthenticated requests can't create new label sets.
