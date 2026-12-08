# Architecture

How Turbops is put together, and what belongs to TurboFrame and what to Turbops. The full design, including
what is planned, is in the repository: [docs/architecture.md](https://github.com/divengine/turbops/blob/main/docs/architecture.md).

## Two projects, one boundary

```text
┌──────────────────────────── Turbops ─────────────────────────────┐
│ desktop     the app, the server list and dialog, host key trust, │
│             opening consoles                                     │
│ transport   SSH with AsyncSSH: host key fetch, login, the shell, │
│             SshChannel                                           │
│ core        inventory, host key rules, audit, the folder         │
│             (Python's standard library only)                     │
└──────────────┬──────────────────────────────────┬────────────────┘
               │ windows, menus, dialogs          │ the channel contract
┌──────────────▼──────────────────────────────────▼────────────────┐
│ TurboFrame   desktop, windows, dialogs, status line; the console:│
│              view, terminal emulator, session                    │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
                      Textual, textual-vision, pyavt
```

**TurboFrame** gives the desktop and the console: windows, menus, dialogs, and a console window that shows a
terminal emulator, handles keys, mouse, history, selection and pastes, and talks to a **channel**: something
it can read bytes from, write bytes to, resize and close.

**Turbops** gives what is about servers: the inventory, the host key checks and their audit record, SSH, and
`SshChannel`, the channel over an SSH session. A console on a server is TurboFrame's console window fed by
Turbops's channel.

The console is the same one other TurboFrame applications use for a local shell; Turbops only adds the SSH
end. Neither side knows the other's internals: Turbops implements a small contract, and TurboFrame never
imports SSH.

## The channel contract

`SshChannel` follows TurboFrame's contract (`turboframe.console.channel`):

| | Turbops's SSH channel |
|---|---|
| `read()` | At most 64 KiB at a time; empty once the output ended |
| Backpressure | Past 1 MiB the console has not read, it stops reading from SSH; the SSH window is 1 MiB too, so a server that floods the screen waits |
| `write()` | Never waits; past 1 MiB not yet sent it refuses the whole write |
| `resize()` | Tells the server the new terminal size |
| `close()` | Closes the session and the connection within two seconds, then drops them |
| Failure | A lost connection ends the output with a fixed text; keepalives every 30 seconds notice a dead connection |

## The layers inside Turbops

| Layer | Holds | Rule |
|---|---|---|
| core | The inventory and its checks, known_hosts reading and matching, trust decisions, the audit store, Turbops's folder | Only Python's standard library; a test enforces it |
| transport | SSH: fetching a host key without logging in, logging in with chosen keys only, opening the shell | Fixed error texts, never the library's or the server's words |
| desktop | The TurboFrame application: server list, server dialog, the trust dialog, consoles | Asks the core and the transport; no SSH of its own |

Keeping the core free of TurboFrame and AsyncSSH keeps the rules (what is a valid inventory, when a key is
trusted) testable on their own and reusable by the command line to come.

## The UNIX way

Turbops composes instead of absorbing. The work on a server is done by the server's programs, through a
terminal; Turbops adds what a terminal alone does not give you: a checked list of servers, explicit trust,
windows to keep many sessions in view. That is also why nesting works with no special support
([[Nested Applications]]): a terminal desktop in a console is just one more program.

## Security in the design

- Host keys are checked before login, and the login accepts only the key just checked.
- Trust is explicit (typing `yes`) and recorded before the key is saved.
- No secret in files, logs or messages: the inventory refuses what it can recognise, passphrases are not kept,
  errors are fixed texts.
- Only the keys you chose are offered; no agent forwarding; `~/.ssh/known_hosts` is never written.

The threats and limits are in the repository's
[docs/security.md](https://github.com/divengine/turbops/blob/main/docs/security.md).
