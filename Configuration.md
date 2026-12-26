# Configuration

Turbops keeps everything in one folder, and your servers in one TOML file there. There is no other settings
file.

## Turbops's folder

| System | Folder |
|---|---|
| Linux and other POSIX systems | `$XDG_CONFIG_HOME/turbops`, or `~/.config/turbops` |
| Windows | `%APPDATA%\turbops` |
| Any, when set to an absolute path | `TURBOPS_HOME` |
| Any, for one run | `turbops --home FOLDER` |

The first start creates it, readable only by you on Linux. **Help > About** shows the inventory in use, and the
server list's title shows it too.

| File | What | Written by |
|---|---|---|
| `hosts.toml` | The inventory: your servers, groups and profiles | You, and the server dialog |
| `hosts.toml.bak` | The inventory before the dialog's last save | The server dialog |
| `known_hosts` | Host keys you trusted in Turbops, in OpenSSH's format | Turbops, when you type `yes` |
| `turbops.db` | The audit table: each key trusted, each tunnel opened and, since 0.0.8, each connection, saved command and inventory change ([[Audit Record]]) | Turbops |
| `settings.json` | The theme and colour depth (since 0.0.2); since 0.0.5 also the server list's place: docked and its width, or where it was; since 0.0.8, `audit_days` if you add it ([[Audit Record]]); in the next version, `web_consoles` if you add it ([[Web Mode]]) | Options > Colors, when you press OK; on exit (the list's place) |

Turbops also reads `~/.ssh/known_hosts` and never writes it. It does not read `~/.ssh/config`.

Several folders are useful when you keep separate sets of servers, for example one per customer:

```bash
turbops --home ~/work/customer-a/turbops
TURBOPS_HOME=/srv/ops/turbops turbops
```

## What you set where

| Setting | In the server dialog | In `hosts.toml` |
|---|---|---|
| Name, address, port, user, description | Yes | Yes |
| SSH agent, or a key file's path | Yes | Yes |
| A password, asked each time (since 0.0.8) | Yes | `credential = "password:"` |
| One key of the agent, by fingerprint | | `credential = "agent:SHA256:..."` |
| Groups and profiles | | Yes |
| Jump host | | Yes; connected through it since 0.0.8 ([[Jump Hosts]]) |
| Saved commands (since 0.0.8) | | `[commands.ID]` ([[Saved Commands]]) |
| A password or a key file's passphrase from the system keyring (since 0.0.8) | Yes | `credential = "keyring:SERVICE/NAME"`, and `key = "PATH"` for a passphrase |

## The inventory

```toml
version = 1

[profiles.default]
user = "admin"
credential = "file:~/.ssh/id_ed25519"

[profiles.office]
user = "ops"
credential = "file:~/.ssh/office_ed25519"

[groups.web]
description = "Public web servers"

[groups.office]
profile = "office"

[hosts.web-01]
address = "web-01.example.com"
user = "deploy"
groups = ["web"]
description = "Public web server (nginx)"

[hosts.db-01]
address = "db-01.example.com"
description = "PostgreSQL primary"

[hosts.files-01]
address = "files.example.net"
port = 2222
groups = ["office"]
description = "File server, office network"
```

Here `db-01` logs in as `admin` with `~/.ssh/id_ed25519` (the `default` profile), `web-01` as `deploy` with
the same key, and `files-01` as `ops` with the office key, on port 2222.

### Tables and keys

| Table | Key | Meaning |
|---|---|---|
| top | `version` | Required: the whole number `1` |
| `[hosts.ID]` | `address` | Required: a host name or IP address, without user or port |
| | `user`, `port`, `credential`, `jump` | For this host only |
| | `groups` | A list of group ids |
| | `profile` | A profile id |
| | `description` | Free text |
| | `tunnels` | Ports forwarded through its connection, `[[hosts.ID.tunnels]]` (since 0.0.6): [[Tunnels]] |
| | `tls` | TLS services whose certificates the health panel looks at, such as `[443, "mail.example.test:993"]` (since 0.0.7): [[Health Panel]] |
| `[profiles.ID]` | `user` | The remote user |
| | `port` | 1 to 65535 |
| | `credential` | Where the key is (below) |
| | `jump` | A host id to connect through, or `""` for none |
| | `description` | Free text |
| `[groups.ID]` | `profile` | A profile id |
| | `description` | Free text |

Ids use `a-z`, `0-9`, `.`, `_` and `-`, start with a letter or digit, and have at most 64 characters. Any other
key is an error, so a typo is not silently ignored.

### Which value applies

For `user`, `port`, `credential` and `jump`, the first that sets it wins:

1. The host's own value.
2. Its profile: the host's own `profile`; otherwise the profile its groups name (if they name different ones,
   that is an error: set `profile` on the host); otherwise the profile called `default`.
3. Built-in values: port 22, credential `agent:`, no jump.

There is no built-in user: a host that gets none is an error. Profiles do not inherit from other profiles, and
groups only name a profile.

### Credentials

| Value | Meaning |
|---|---|
| `agent:` | Any key in the SSH agent (the default) |
| `agent:SHA256:...` | One key in the agent, by its fingerprint as `ssh-add -l` shows it |
| `file:PATH` | A private key file; `~` works. A passphrase is asked when needed |
| `password:` | The server's password, asked each time you connect (since 0.0.8) |
| `keyring:SERVICE/NAME` | The server's password from the system keyring; with `key = PATH`, that key file's passphrase (since 0.0.8, [[SSH Authentication]]) |

`key` is a setting of its own, used only with a `keyring:` credential, and a profile can give it like any other
setting.

A credential says where the key or password is, never what it is. Nothing opens the file or asks the agent until you
connect.

## Errors in the file

All problems are reported together, each with its place, and the list shows no server until they are fixed:

```text
hosts.web1.port: must be a whole number from 1 to 65535
hosts.web1.#3: is not a known setting here
```

Messages name places and setting names, never values: an unknown key is shown by its position (`#3`, the
third key of `web1`), and broken TOML gives only a line and a column.

## No secrets

The inventory refuses keys whose names look like secrets (`password`, `passphrase`, `secret`, `token`,
`private_key`...) and any text with `PRIVATE KEY` or `-----BEGIN`. It cannot recognise a secret written as an
ordinary value, such as a password in a description. Keep secrets out of it: it is meant to be safe to copy,
share and keep in Git.
