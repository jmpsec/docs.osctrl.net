---
title: "migrate"
description: "osctrl-cli migrate: apply or revert versioned database migrations."
sidebar:
  order: 16
---

`osctrl-cli migrate` applies the versioned database migrations that `osctrl-api` and `osctrl-tls` also run at startup. It needs `--db`.

```properties
$ ./osctrl-cli migrate -h
NAME:
   osctrl-cli migrate - Apply all pending database migrations (with --db)

USAGE:
   osctrl-cli migrate [options]

OPTIONS:
   --down      Revert the most recent migration that defines a Down function
   --help, -h  show help

GLOBAL OPTIONS:
   --db, -d                           Connect to local osctrl DB using YAML config file (required by db-only commands: settings add, settings delete). DB-mode environment edits do not invalidate the shared Redis environment cache: osctrl-api/osctrl-tls may serve the old environment for up to 5 minutes. Query and carve runs clear the osctrl-tls query dispatch cache only when the --db-file has a redis section; otherwise nodes may get them up to 2 minutes late [$DB_CONFIG]
   --api, -a                          Connect to remote osctrl using JSON config file (the default; every command except settings add/delete also works with --db; ignored when --db is set) [$API_CONFIG]
   --api-file FILE, -A FILE           Load API JSON configuration from FILE (default: "osctrl-api.json") [$API_CONFIG_FILE]
   --api-url string, -U string        The URL for osctrl API to be used [$API_URL]
   --api-token string, -T string      Token to authenticate with the osctrl API [$API_TOKEN]
   --db-file FILE, -D FILE            Load DB YAML configuration from FILE [$DB_CONFIG_FILE]
   --db-host string                   Backend host to be connected to (default: "127.0.0.1") [$DB_HOST]
   --db-port int                      Backend port to be connected to (default: 5432) [$DB_PORT]
   --db-name string                   Database name to be used in the backend (default: "osctrl") [$DB_NAME]
   --db-user string                   Username to be used for the backend (default: "postgres") [$DB_USER]
   --db-pass string                   Password to be used for the backend (default: "postgres") [$DB_PASS]
   --db-max-idle-conns int            Maximum number of connections in the idle connection pool (default: 20) [$DB_MAX_IDLE_CONNS]
   --db-max-open-conns int            Maximum number of open connections to the database (default: 100) [$DB_MAX_OPEN_CONNS]
   --db-conn-max-lifetime int         Maximum amount of time a connection may be reused (default: 30) [$DB_CONN_MAX_LIFETIME]
   --insecure, -i                     Allow insecure server connections when using SSL
   --verbose, -V                      Increase output verbosity for debugging
   --output-format string, -o string  Format to be used for data output (default: "pretty") [$OUTPUT_FORMAT]
   --silent, -s                       Silent mode: suppress output and skip confirmation prompts
   --version, -v                      Print version information
```

* Applied versions are recorded in the `schema_migrations` table; migrations already in it are skipped, so running it again changes nothing.
* It applies every registered migration, including the tables of features that are disabled (alerts, posture, vulnerabilities, baselines, Santa, health). A service only creates the tables of the features it has enabled.
* Runs take a database lock (a PostgreSQL advisory lock, or `GET_LOCK` on MySQL; none on SQLite), so the CLI and several service replicas can start at once. A run that can't get the lock within 60 seconds fails.
* A migration whose recorded fingerprint differs from the binary's fails with `changed after it was applied; add a new migration version`.
* `--down` reverts only the most recently applied migration, and only if it defines a reverse step. The table-creation migrations have none, so on a 0.7.3 database `--down` fails with `has no Down function`. It is not a downgrade path: [restore a backup](/usage/osctrl-cli/backup/) to go back to an older release.

```shell
$ ./osctrl-cli --db -D db.yml migrate
Migrations applied
```
