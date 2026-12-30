---
title: "osctrl-cli"
description: "osctrl-cli is the CLI for osctrl."
sidebar:
  order: 3
---

`osctrl-cli` is the CLI for **osctrl**. Its purpose is to execute actions in **osctrl** without having to access the backend directly or open the operator frontend. It can be very handy to automate actions in scripts or similar.

Execute `./osctrl-cli help` to show the main help of the program:

```properties
$ ./osctrl-cli help
NAME:
   osctrl-cli - CLI for osctrl

USAGE:
   osctrl-cli [global options] [command [command options]]

DESCRIPTION:
   CLI for osctrl, a fast and efficient osquery management

COMMANDS:
   shell, console, interactive, repl  Interactive shell session (Metasploit-style) — access nodes, queries, carves, ...
   tui, dashboard                     Full-screen TUI dashboard — fleet health, platforms, environments, queries, audit
   audit-logs                         Get all audit logs for actions performed in osctrl
   alert                              Commands for the alerting system
   baseline, bl                       Commands for baseline drift detection (needs --baseline-enabled on osctrl-api)
   santa                              Commands for the Santa sync server
   carve                              Commands for file carves
   check-api                          Checks API token
   check-db                           Checks DB connection
   migrate                            Apply all pending database migrations (with --db)
   backup                             Copy the database, and carves in S3, to a file (with --db). The file holds every secret of osctrl
   restore                            Put a backup into a database without osctrl data (with --db)
   environment, env                   Commands for TLS environment
   login                              Login into API and generate JSON config file with token
   node                               Commands for nodes
   query                              Commands for queries
   settings                           Commands for settings
   tag                                Commands for tags
   user                               Commands for users
   help, h                            Shows a list of commands or help for one command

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
   --help, -h                         show help
```

When using the API (`--api`) and the URL or token is missing from the flags, environment and config file, `osctrl-cli` asks for them interactively; the token is read without echo. Without a terminal it fails with an error naming the missing value instead of prompting.

Each command has its own help and it is displayed appending `-h` to them. Each subcommand has its own help as well.
