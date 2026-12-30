---
title: Backend
description: The centralized datastore where all osctrl data is stored.
sidebar:
  order: 7
---

<figure class="component-hero diagram-hero">
  <img class="only-light" src="/img/components-backend-light.svg" alt="osctrl-tls and osctrl-api reading and writing PostgreSQL and Redis" />
  <img class="only-dark" src="/img/components-backend-dark.svg" alt="" aria-hidden="true" />
</figure>

The backend component provides a centralized place where all the **osctrl** data is stored. In the diagram above, it is displayed with a [PostgreSQL](https://www.postgresql.org/) logo, and in fact, the default provisioning of **osctrl** does install PostgreSQL as backend. However, the code that handles database access uses [GORM](https://gorm.io/) so the changes to make **osctrl** work with a different backend solution would be minimal.

PostgreSQL, MySQL and SQLite are supported. SQLite needs 0.7.3 or later if you use the released binaries or images; see [Database configuration](/configuration/#database-configuration).

Each component uses the backend differently but all of them have read/write operations.

## Schema migrations

The schema is managed by versioned migrations recorded in the `schema_migrations` table. osctrl-api and osctrl-tls apply pending ones at startup, serialized by a database lock, and `osctrl-cli migrate` applies them by hand. See [Schema migrations](/configuration/#schema-migrations) and [osctrl-cli migrate](/usage/osctrl-cli/migrate/).

## Backup and restore

[`osctrl-cli backup`](/usage/osctrl-cli/backup/) copies the whole database, and carves in S3, to one file while the services keep running. `osctrl-cli restore` puts it into an empty database, which can be of another type.

## Data retention

Nothing is pruned by default except Santa events (30 days). Database logs, completed carves, query metadata and inactive sessions grow until a retention setting is set; see [Data retention](/configuration/#data-retention). Nodes stay until they are deleted, unless their environment [archives the ones that stop checking in](/usage/osctrl-cli/environment/#auto-archive).

## Read replica

The database can optionally have a read replica. When it is configured, [osctrl-api](/components/osctrl-api/) sends its read-heavy, staleness-tolerant queries (dashboard, node lists, audit log, posture and vulnerability views) and [osctrl-tls](/components/osctrl-tls/) its alert rule node scans and osctrld metrics to the replica and keeps everything else on the primary: writes, authentication, enrollment, and the query and carve lifecycle. Replication lag therefore only affects what the dashboard and lists display, never authorization or a read inside a write flow.

Replicas are not supported with SQLite. See [Read replica](/configuration/#read-replica) for the settings.
