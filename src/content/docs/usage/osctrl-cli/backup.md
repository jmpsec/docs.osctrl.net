---
title: "backup and restore"
description: "osctrl-cli backup and restore: copy the osctrl database, and carves in S3, to one file and back."
sidebar:
  order: 17
---

`osctrl-cli backup` copies the osctrl database, and carves in S3, to one file. `osctrl-cli restore` puts that file into an empty database. Both need `--db` and work the same on PostgreSQL, MySQL and SQLite, so a backup of one can be restored into another. Available since 0.7.3.

:::caution
A backup holds every secret of osctrl: enrollment secrets, password hashes, second-factor secrets, and the credentials of alert channels and log destinations. The file is not encrypted. Only the user who made it can read it, so encrypt it before it leaves the machine.
:::

## What is in a backup

Every osctrl table: environments, nodes, users and permissions, tags, queries, configuration history, settings, extensions with their files, carves, alerts, the audit log and the osquery logs. If carves are stored in S3, their files are copied from there too.

Keep these separately, because they are **not** in it:

| What | Why it matters |
| --- | --- |
| `api.yml`, `tls.yml`, or the flags and environment variables you use | The services need them to start. With a new JWT secret everyone signs in again and API tokens stop working |
| TLS certificates and keys of nginx or the services | Hosts only trust the certificate they were enrolled with |
| A separate logging database | `backup` reads one database, the one you give it |
| Redis | Holds caches and recent activity, which osctrl rebuilds |

## Make a backup

```properties
$ ./osctrl-cli backup -h
NAME:
   osctrl-cli backup - Copy the database, and carves in S3, to a file (with --db). The file holds every secret of osctrl

USAGE:
   osctrl-cli backup [options]

OPTIONS:
   --file string, -f string  New file to write, or - for standard output
   --skip-logs               Leave out the osquery status, result and query logs
   --skip-carves             Leave out the files of carves in S3
   --help, -h                show help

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

```bash
osctrl-cli --db --db-file /opt/osctrl/config/api.yml backup --file osctrl-2026-12-30.backup
```

* The backup is of one moment, and the services can keep running. On SQLite their writes wait for the backup and fail after five seconds, so stop the services if it takes longer than that.
* `--skip-logs` leaves out the osquery status, result and query logs, usually most of the database. The audit log stays in.
* `--skip-carves` leaves out the files of carves in S3 and keeps their records. Use it if the bucket has its own versioning or replication.
* An existing file is never replaced, and a backup that fails leaves no file.
* The database user only needs to read.

`--file -` writes to standard output, for example to encrypt the backup on the way:

```bash
set -o pipefail
osctrl-cli --db --db-file /opt/osctrl/config/api.yml --silent backup --file - | gpg --encrypt --recipient ops@example.com > osctrl.backup.gpg
```

Without `pipefail`, a failed backup looks like a good one.

### Daily backups

This keeps two weeks of backups, as `/etc/cron.daily/osctrl-backup`:

```bash
#!/bin/sh
set -e
cd /var/backups/osctrl
/opt/osctrl/bin/osctrl-cli --db --db-file /opt/osctrl/config/api.yml --silent backup --file "osctrl-$(date +%F).backup"
find . -name 'osctrl-*.backup' -mtime +14 -delete
```

Copy the files to another machine. A backup next to the database is lost with it.

### Carves in S3

Both commands read the [`carver` section](/configuration/#carver-configuration) of the file given to `--db-file`, or the `CARVER_*` environment variables of the services if the file has none. Without either, `backup` warns that the files in S3 are not in it.

* The files are downloaded after the database is read, so a long download doesn't hold the database. S3 may charge for it.
* The credentials need `s3:GetObject`, and `s3:ListBucket` to tell a missing file from a forbidden one. `restore` also needs `s3:PutObject`.
* Files that are missing in S3 don't stop the backup. It says how many there are, and [`osctrl-cli carve orphans`](/usage/osctrl-cli/carve/#carve-orphans) lists them.

## Restore a backup

```properties
$ ./osctrl-cli restore -h
NAME:
   osctrl-cli restore - Put a backup into a database without osctrl data (with --db)

USAGE:
   osctrl-cli restore [options]

OPTIONS:
   --file string, -f string  Backup file
   --dry-run                 Check the file and the database, and change nothing
   --skip-carves             Do not put the files of carves back in S3
   --help, -h                show help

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

1. Stop `osctrl-tls` and `osctrl-api`.
2. Create an empty database, with a user that can create tables. `restore` refuses a database that already has osctrl data, and never deletes any.
3. Use the version of `osctrl-cli` that made the backup, or a newer one. A newer one also applies its [migrations](/usage/osctrl-cli/migrate/).
4. Check the file and the database. This changes nothing:

   ```bash
   osctrl-cli --db --db-file /opt/osctrl/config/api.yml restore --file osctrl-2026-12-30.backup --dry-run
   ```

5. Restore:

   ```bash
   osctrl-cli --db --db-file /opt/osctrl/config/api.yml restore --file osctrl-2026-12-30.backup
   ```

6. Start with an empty Redis, so the services don't use what it remembers of the old database.
7. Put back the configuration files and certificates, and start the services.

Before writing anything, `restore` compares every table and carve file with the checksums in the backup. All rows go in together: if it fails, none stay and you can run it again.

Carve files go to the bucket in the `carver` section, which can be a different one. Files that are already there stay, and `restore` stops if one of them is different. With `--skip-carves` nothing is written to S3, and the records keep pointing to the old bucket.

Hosts keep their keys and carry on without enrolling again.

### After a restore

osctrl is back to the moment of the backup, so check what changed since then:

* **Users** disabled or removed since the backup can sign in again, with their old permissions.
* **Secrets** rotated since the backup are the old ones again.
* **Queries, carves and console sessions** that were active are active again, and hosts may run them a second time. Expire or complete those you don't want.
* **Hosts enrolled** since the backup are unknown and enroll again.

## Look inside a backup

The file is a gzipped tar. Its last entry has the osctrl version, the environments, and the rows and SHA-256 of each table and of the carve files:

```bash
tar -xzOf osctrl-2026-12-30.backup manifest.json
```

## Practice

Every few months, and after changing how you make backups, restore the newest one into a new database on a test machine. Start the services against it on addresses your hosts don't use, and use a separate bucket for carves in S3. Sign in and check the environments, the number of nodes, the newest audit log entries and a carve download. Write down how long it took, since that is how long osctrl would be down, then delete the database and the file.
