# Command Line

> Coming in Turbops 0.0.8. Turbops 0.0.7 has only `--version`, `--check` and `--home`.

Besides opening the desktop, `turbops` answers a few questions about your servers from the command line, as
text for you or as JSON for scripts. Nothing here changes a file, trusts a key, or opens a shell.

```text
turbops [--home FOLDER] hosts list [--json]
turbops [--home FOLDER] hosts show ID [--json]
turbops [--home FOLDER] hosts check ID [--json]
turbops [--home FOLDER] audit list [--host ID] [--operation OP] [--result RESULT] [--since DATE] [--limit N | --all] [--json]
```

| Command | Does | Network |
|---|---|---|
| `hosts list` | Every host in the inventory, with its profile applied | none |
| `hosts show ID` | One host, with where each setting came from, the jump hosts it goes through and its saved commands ([[Saved Commands]]) | none |
| `hosts check ID` | Asks the server for its host key and compares it with known_hosts | yes |
| `audit list` | The newest records of the audit record, with filters ([[Audit Record]]) | none |

These commands never create Turbops's folder, the inventory or the audit database.

## Checking a host key

```text
$ turbops hosts check web
web: 10.0.0.5:22
correct: the host key matches known_hosts.
ssh-ed25519 SHA256:...
```

The key is judged as in the desktop ([[Host Key Verification]]). The command never trusts a key: trust an
unknown one in the desktop, with **Servers > Check host key**, after comparing its fingerprint. It never logs in
to the server it checks.

Behind [[Jump Hosts]], each jump host's key must already be trusted, and Turbops logs in to each one with its
credential. A locked key file's passphrase is asked on the terminal; in a script, with no terminal, the check
stops and says so.

| Exit code | Meaning |
|---|---|
| 0 | Done; for `check`, the key is correct |
| 1 | Not done: no inventory, an inventory with problems, no such host, or the check could not be made |
| 2 | The command is written wrong |
| 3 | The key is unknown |
| 4 | The key is blocked: changed, revoked, conflict or unsupported |

## JSON for scripts

With `--json`, one JSON document goes to standard output, errors included. Each has `kind` (`turbops.hosts`,
`turbops.host`, `turbops.host.check` or `turbops.error`) and `version`. Within a version fields are only added,
so a script should ignore fields it does not know. Use `state` and `reason`, not `message`, which is for people.

```sh
# every host behind a jump host
turbops hosts list --json | jq -r '.hosts[] | select(.jumps != []) | .id'

# stop a script when a key is not the trusted one
turbops hosts check web --json > /dev/null || echo "web: check its host key"
```

The full schema is in the repository: [docs/cli.md](https://github.com/divengine/turbops/blob/main/docs/cli.md).
