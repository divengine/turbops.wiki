# Audit Record

**Coming in Turbops 0.0.8** for everything below; Turbops 0.0.7 records the keys you trust and the tunnels you
open.

Turbops keeps a record of what it did on your servers and to your inventory, in `turbops.db` in its folder
([[Configuration]]). It is local, readable only by you, and it holds no secrets and no free text: every field
has a type, and an error message from a server or a library is never stored. It is a record, not evidence: you
can edit or delete the file.

## What is recorded

| Operation | When | Its parameters |
|---|---|---|
| `host.trust` | A host key trusted ([[Host Key Verification]]) | Fingerprint, key type |
| `connection.open` | Each login: a console, the [[Health Panel]], a saved command, a check through a jump host | Purpose, credential kind (`agent`, `file`, `password`, `keyring`) |
| `tunnel.open` | A tunnel opened ([[Tunnels]]) | Name, side, ports, loopback, keep |
| `command.run` | A saved command run apart ([[Saved Commands]]) | The command's id |
| `command.send` | A saved command typed in a console | The command's id |
| `inventory.edit` | A server added, edited or removed in the server dialog | `add`, `edit` or `remove`; the old id when renamed |

Each record also has when it started and ended, who, the server, its port and the [[Jump Hosts]] it went
through, the effect (`read`, `change` or `destroy`), the result (`success`, `failure`, `cancelled` or
`unknown`), a reason code from a fixed list with typed details (an exit status, a fingerprint, seconds), the
SHA-256 of the inventory used, and the Turbops version.

**Never recorded:** passwords, passphrases, keyring secrets, keys, what you type or see in a console, a saved
command's words or output, values from the inventory, and messages from servers.

**A change waits for its record.** A trusted key, a tunnel, a saved command that changes something, and an
inventory change happen only once their record is written. If it cannot be written, they do not happen.

**Unknown is honest.** A record still open when Turbops stopped, or a command whose end was not seen, reads as
`unknown`, never as done.

Editing `hosts.toml` by hand is not recorded: Turbops does not see it happen.

## Reading it

```text
$ turbops audit list
STARTED (UTC)        OPERATION        EFFECT  HOST               RESULT   REASON                   PARAMETERS
2026-12-26 10:02:11  connection.open  read    db1 (via bastion)  success  -                        method=agent purpose=console
2026-12-26 10:05:40  command.run      change  db1 (via bastion)  failure  command_failed status=3  command=restart-nginx
```

The newest 50 records, oldest first. Filters:

| Option | Keeps |
|---|---|
| `--host ID` | That server's records, and those that went through it as a jump host |
| `--operation OP` | One operation from the table above |
| `--result RESULT` | `success`, `failure`, `cancelled` or `unknown` |
| `--since 2026-12-01` | Records started on that day (UTC) or later |
| `--limit N`, `--all` | The newest N; every one |
| `--json` | A JSON document for scripts ([[Command Line]]) |

`audit list` only reads: it creates nothing and deletes nothing.

## How long it is kept

When the desktop starts, it deletes the records that ended more than **365 days** ago. A record that never
ended stays. To keep them longer or shorter, add `audit_days` to `settings.json` in Turbops's folder:

```json
{
  "audit_days": 730
}
```

A whole number from 1 to 36500. Options > Colors keeps it when it saves the file.
