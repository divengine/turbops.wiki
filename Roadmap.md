# Roadmap

**Everything on this page is planned, not available.** What works today is in [[Home]] and
[[Current Limitations]]. The order can change; the repository's
[docs/roadmap.md](https://github.com/divengine/turbops/blob/main/docs/roadmap.md) is the reference.

## Done: the first delivery (0.0.1)

A usable SSH client: download Turbops, add your servers, check their host keys and work on them in console
windows, on Linux and Windows.

## Done: 0.0.2

A local console (a shell on your own machine, from TurboFrame), Options > Colors, the server list in a cyan
window, and TurboFrame 0.5.1.

## Done: 0.0.3

TurboFrame 0.5.3: local consoles start on Pythons installed by uv, and their programs end quietly on a closed
pipe, as in any terminal (both on Linux).

## Done: 0.0.4

TurboFrame 0.6.1, Window > List (Alt+0) and Window > Cascade. Alt+0 stays the program's in a console that
has the keyboard.

## Done: 0.0.5

Window > Dock list: the server list at the left edge, with Tile and Cascade beside it. Its place, docked or
not, is kept for the next start.

## Done: 0.0.6

TurboFrame 0.7.0. Tunnels: ports forwarded through a server (`ssh -L`, `ssh -R`), declared per host in the inventory, opened
with its console, listed with their traffic in Servers > Tunnels, each in the audit record ([[Tunnels]]).

## Done: 0.0.7

The health panel: Servers > Health shows a server's load, memory, disks, failed units, journal errors,
containers and certificates, read over SSH with standard commands, refreshed on demand or at an interval
([[Health Panel]]).

## Done: 0.0.8

Jump hosts: servers reached through a bastion, each hop's key checked and each login signed from your machine,
no agent forwarded ([[Jump Hosts]]).

Connections in the audit record: each login attempt as `connection.open`, ended as closed, lost, or with the
fixed reason it was not opened (a blocked key, a refused key, no answer in time). Never the server's own words.

Reconnect (Alt+R) an ended console in its place, and close every connection at once ([[SSH Consoles]]).

The command line: `turbops hosts list`, `show` and `check`, as text or JSON for scripts ([[Command Line]]).

Passwords: `credential = "password:"`, asked each time and never kept ([[SSH Authentication]]).

The system keyring: `credential = "keyring:SERVICE/NAME"`, a password, or with `key = PATH` a key file's
passphrase, read from the keyring and never written ([[SSH Authentication]]).

Operations and saved commands: commands declared in the inventory with their effect, shown before they run,
confirmed as their effect asks, run apart with an honest "unknown" result or typed in a console without Enter,
each in the audit record ([[Saved Commands]]).

The audit record: every operation, inventory changes included, `turbops audit list` with filters and JSON,
365 days kept unless `audit_days` says otherwise, and a leak test in CI ([[Audit Record]]).

## Next, towards 0.1.0

| Step | What |
|---|---|
| Web mode | Turbops in a browser on the same machine, with a token; consoles on unless `web_consoles` is false. Accounts with a sign-in, each with its own folder (`--web-config`). Merged for the next version ([[Web Mode]]) |
| Speed under load | Measured by hand |
| Packaging and wiki for 0.1.0 | Acceptance by a person on Linux and Windows, native and web |

## Later

The design leaves room for an optional helper on servers and for several nodes, after 0.1.0. They are ideas,
not plans with dates.

## Decided against, for 0.1

- Reading `~/.ssh/config`: hosts come from the inventory.
- A plugin architecture: reuse goes through separate libraries.

Ideas and requests: [issues](https://github.com/divengine/turbops/issues).
