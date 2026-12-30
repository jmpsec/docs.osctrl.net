---
title: "Install from packages"
description: "Install osctrl on Debian, Ubuntu, RHEL, Fedora or Arch Linux from the signed repositories at packages.osctrl.net."
sidebar:
  order: 3
---

Since 0.7.2, every release is published to signed APT, dnf and pacman repositories at [packages.osctrl.net](https://packages.osctrl.net), so osctrl updates with the rest of the system.

| Package | Contents |
| --- | --- |
| `osctrl-tls`, `osctrl-api` | The service, its configuration and a systemd unit |
| `osctrl-cli`, `osctrl-mcp` | The command line tool and the MCP stdio server |
| `osctrl-frontend` | The built web UI and an nginx example that is installed but not enabled. Depends on nginx |
| `osctrl` | All of the above except `osctrl-mcp`, plus PostgreSQL, Redis or Valkey, and [`osctrl.target`](#single-machine-setup) to run everything on one machine. DEB and Arch Linux only |

Installing a package never starts osctrl.

## Add the repository

### Debian and Ubuntu

Debian 12 or later and Ubuntu 22.04 or later, on amd64 and arm64:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL -o /etc/apt/keyrings/osctrl.gpg https://packages.osctrl.net/osctrl.gpg
sudo curl -fsSL -o /etc/apt/sources.list.d/osctrl.sources https://packages.osctrl.net/osctrl.sources
sudo apt-get update
sudo apt-get install osctrl-tls osctrl-api osctrl-cli osctrl-frontend
```

### RHEL, Rocky Linux, AlmaLinux and Fedora

Version 8 or later of the RHEL family, and Fedora, on x86_64 and aarch64:

```bash
sudo curl -fsSL -o /etc/yum.repos.d/osctrl.repo https://packages.osctrl.net/rpm/osctrl.repo
sudo dnf install osctrl-tls osctrl-api osctrl-cli osctrl-frontend
```

dnf asks before importing the signing key. Compare its fingerprint with the one on [packages.osctrl.net/rpm](https://packages.osctrl.net/rpm/).

### Arch Linux

On x86_64 and aarch64. Take the key fingerprint from [packages.osctrl.net/arch](https://packages.osctrl.net/arch/):

```bash
curl -fsSL -o /tmp/osctrl.asc https://packages.osctrl.net/arch/osctrl.asc
sudo pacman-key --add /tmp/osctrl.asc
sudo pacman-key --lsign-key <fingerprint>
printf '[osctrl]\nSigLevel = Required\nServer = https://packages.osctrl.net/arch/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu osctrl-tls osctrl-api osctrl-cli osctrl-frontend
```

The pacman repository only has the latest release. The APT and dnf repositories keep earlier versions installable, starting with 0.7.2.

The packages can also be downloaded from the [release page](https://github.com/jmpsec/osctrl/releases).

## Single-machine setup

On Debian, Ubuntu and Arch Linux, the `osctrl` package sets up a complete deployment on one host. Install [osquery](https://osquery.io/downloads/) first if you want the machine to enroll itself, then:

```bash
sudo apt-get install osctrl
sudo systemctl enable --now osctrl.target
```

Starting the target:

1. creates the PostgreSQL role and database,
2. writes a JWT secret to `api.yml` if it has none, and a self-signed certificate for `localhost`,
3. applies the [database migrations](/configuration/#schema-migrations),
4. creates the environment named in `/opt/osctrl/config/setup.env` (`local`),
5. starts osctrl-tls, osctrl-api and a separate nginx instance (`osctrl-web`),
6. enrolls the machine with its own osqueryd, if osquery is installed.

Steps that are already done are skipped, so it is safe to start again. The system's own nginx, `/etc/osquery` and `osqueryd.service` are left alone.

Create the first administrator, with your own password:

```bash
sudo -u osctrl /opt/osctrl/bin/osctrl-cli --db --db-file /opt/osctrl/config/api.yml \
  user add --admin --username admin --fullname "osctrl admin" --environment local --password 'replace-me'
```

| Surface | URL |
| --- | --- |
| Web UI and `/api/*` | `https://127.0.0.1:8444` |
| osquery TLS endpoint | `https://127.0.0.1:8443` |

Both listen on loopback only. To reach osctrl from other machines, change the `listen` addresses in `/opt/osctrl/config/osctrl-web.conf` and use a certificate for the real hostname. Set `OSCTRL_HOSTNAME` in `setup.env` before the first start: it is only read when the environment is created.

To stop everything, keeping the data and leaving PostgreSQL and Redis running:

```bash
sudo systemctl disable --now osctrl.target
```

## Separate services

Without `osctrl.target`, review the configuration before starting anything. At minimum, set `jwt.jwtSecret` in `api.yml` (generate it with `openssl rand -hex 32`) and the database and Redis settings in both files:

```bash
sudo systemctl enable --now osctrl-tls.service
sudo systemctl enable --now osctrl-api.service
```

The packaged configuration assumes everything is local:

| Setting | Packaged value |
| --- | --- |
| Database | PostgreSQL over its Unix socket (`/run/postgresql`), as role `osctrl` with peer authentication |
| Redis | `127.0.0.1:6379` |
| osctrl-tls | `127.0.0.1:9000` |
| osctrl-api | `127.0.0.1:9002` |
| `trustedProxies` | `127.0.0.1/32` |

For the web UI, adapt `/opt/osctrl/config/nginx-frontend.conf.example` and enable it in nginx.

## Files

| Path | Contents |
| --- | --- |
| `/opt/osctrl/bin` | Binaries |
| `/opt/osctrl/config` | `tls.yml`, `api.yml` and their `.example` files, mode `0640`, group `osctrl` |
| `/opt/osctrl/data` | osquery table schemas |
| `/opt/osctrl/frontend` | Web UI |
| `/var/log/osctrl-tls`, `/var/log/osctrl-api` | For file log sinks. Service logs go to the journal |

The systemd units run as the unprivileged `osctrl` user in a sandbox: `/usr`, `/boot` and `/etc` are read-only, and so are home directories. Point file log sinks and other files a service writes somewhere else, such as its `/var/log` directory.

## Upgrade and remove

Upgrades keep your edited `tls.yml` and `api.yml`; compare them with the new `.example` files. They don't restart the services, so do that yourself:

```bash
sudo systemctl restart osctrl-tls.service osctrl-api.service
```

With the single-machine setup, restart `osctrl.target` instead.

:::note
[Back up the database](/usage/osctrl-cli/backup/) before upgrading. The services [migrate the schema](/configuration/#schema-migrations) at startup, and going back to an older release means restoring that backup.
:::

Removing a package stops and disables its service and keeps the `osctrl` user. The database is never deleted. Purging the `osctrl` package also deletes the generated certificate and key.
