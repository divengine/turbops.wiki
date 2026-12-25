# Tunnels

> Since Turbops 0.0.6.

A tunnel forwards a port through a server's SSH connection, as `ssh -L` and `ssh -R` do. Use it to reach a
database, an internal web panel or a test Odoo on a server from this machine, or to let a server reach a port of
this machine.

## Declaring tunnels

Tunnels are written in the inventory, under the host, one `[[hosts.ID.tunnels]]` table each ([[Configuration]]):

```toml
[hosts.db1]
address = "db1.example.test"
user = "ops"

[[hosts.db1.tunnels]]
name = "postgres"
listen = 15432                 # on this machine, loopback only: 127.0.0.1:15432
to = "localhost:5432"          # as db1 sees it

[[hosts.db1.tunnels]]
name = "odoo"
listen = "127.0.0.1:18069"
to = "10.0.0.7:8069"           # a machine db1 reaches
keep = true                    # stays open after the console closes

[[hosts.db1.tunnels]]
name = "preview"
side = "remote"                # db1 listens, this machine answers
listen = 8080                  # on db1, loopback only
to = "localhost:3000"          # as this machine sees it
```

| Key | Meaning |
|---|---|
| `name` | Required. An id, unique among the host's tunnels |
| `side` | `local` (the default, `ssh -L`): this machine listens. `remote` (`ssh -R`): the server listens |
| `listen` | Required. A port (loopback only), or `ADDRESS:PORT` with an IP address or `localhost` (`[ADDRESS]:PORT` for IPv6) |
| `to` | Required. `HOST:PORT`, as the other side sees it |
| `keep` | `true`: stays open after its console closes. Default `false` |
| `description` | Free text |

At most 16 tunnels per host. A mistake is reported by place, like the rest of the file:
`hosts.db1.tunnels[2].listen: must be a port, or ADDRESS:PORT ...`. The server dialog keeps a host's tunnels
when it saves the host; tunnels themselves are edited in the file.

## Using them

1. Select the server and press **Enter**. Its console opens, then its tunnels, on the same connection.
2. Use the port: with the example, `psql -h 127.0.0.1 -p 15432` on this machine reaches db1's PostgreSQL.
3. **Servers > Tunnels** shows what is open and its traffic.

A tunnel that cannot open (the port is in use here, or the server refuses to listen) is said in one dialog;
the others open.

## Loopback, and the question for other addresses

A port alone listens on loopback: only this machine (or, for `remote`, only the server itself) can connect. A
tunnel that listens on another address, such as `0.0.0.0:18069`, lets other machines through the server.
Turbops asks first, naming each such tunnel; **No** opens the others and leaves those closed.

## When they close

| What happens | Its tunnels |
|---|---|
| You close the console window | Close, but those with `keep` |
| You close a tunnel in Servers > Tunnels (Delete, or Close tunnel) | That one closes; a kept one lets the connection go |
| You exit Turbops | All close, kept ones too. Exit asks first when tunnels are open |
| The connection to the server is lost | All of that server's close |

## The Tunnels window

**Servers > Tunnels** lists the open tunnels, one a line: server and tunnel (`db1/postgres`), its side, where
it listens and where it goes, the connections now and in all, the bytes out and in, and `keep`. It updates every
second. **Delete**, or the **Close tunnel** button, closes the selected one.

## The record

Each tunnel is recorded in Turbops's audit record before it opens, as `tunnel.open`: the server, its name, side,
ports, whether it is loopback and whether it keeps. Addresses are not recorded. The record ends when the tunnel
closes: closed, could not listen, the connection was lost, or not confirmed. A tunnel whose record cannot be
written is not opened.

## Not yet

- Opening or closing a tunnel without its console, or adding one from the desktop.
- Through jump hosts in 0.0.7 (a host with `jump` is refused before connecting); from 0.0.8 they open on the final
  connection ([[Jump Hosts]]).
- Dynamic forwarding (`ssh -D`, SOCKS) and Unix sockets.
