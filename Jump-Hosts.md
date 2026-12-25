# Jump Hosts

> Coming in Turbops 0.0.8 (merged into the repository's main branch; not in a release yet).

Some servers can only be reached through another one: a bastion, or a gateway into a private network. Name that
host in the server's `jump` setting and Turbops goes through it, as `ssh -J` does.

```toml
[hosts.bastion]
address = "bastion.example.com"
user = "ops"

[hosts.db-01]
address = "10.0.0.12"        # as the bastion reaches it
user = "deploy"
jump = "bastion"
```

A jump host can have its own `jump`, up to 8 hops. A profile can set `jump` for many servers at once; `jump = ""`
on one of them means "direct" ([[Configuration]]).

## What happens when you connect

Each hop is a server like any other, done in order from the first jump host to the server you opened:

1. **Its host key** is checked against your known_hosts files under its own address and port: the address the
   jump host before it reaches, as OpenSSH does. A new key is trusted only when you type `yes`; the dialog says
   which jump host it came through. A changed, revoked or conflicting key stops the whole chain
   ([[Host Key Verification]]).
2. **Its own credential**, from its own entry: the agent, or a key file and its passphrase
   ([[SSH Authentication]]).
3. **The login** goes through the connection to the hop before it.

So a hostile or compromised jump host cannot pass off another machine as your server: the final server's key is
checked exactly as if you connected to it directly.

**No agent is forwarded** to any hop. Your agent or key file stays on your machine, and every login is signed from
there.

## Closing

Each connection owns the one it goes through. Closing the console, or losing its connection, closes the whole
chain. If any hop refuses, the hops already open are closed and a dialog says which one refused and why.

## The rest works through it too

- [[Tunnels]] open on the final connection.
- The [[Health Panel]] reads the server through its jump hosts.
- **Servers > Check host key** on a server behind a jump host logs in to the jump hosts first, checks the
  server's key through them, then closes them.
- The audit record of a connection, a trusted key or an opened tunnel lists the jump hosts it went through.

## The jump host must allow forwarding

Turbops asks the jump host to open a TCP connection onward (`direct-tcpip`). OpenSSH allows it unless
`AllowTcpForwarding no` is set. If the jump host refuses, or cannot reach the next hop, Turbops says:
"The jump host did not open the way on: it may not reach the server, or may not allow forwarding
(AllowTcpForwarding)."

## Not yet

- A jump connection is not shared: two consoles behind the same bastion log in to it twice.
- Each hop is a separate login, so a locked key file asks for its passphrase once per hop that uses it.
- `keyring:` credentials are refused on any hop, before any server is asked.
