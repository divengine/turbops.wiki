# Web mode

> Coming in the next version of Turbops (merged, not yet released). Turbops 0.0.8 has no web mode.

Turbops opens the same desktop in a browser: the same windows, menus and keys, drawn by a terminal in the page.
Two ways:

- `turbops --web`: for you, on this machine, at an address with a secret token.
- `turbops --web-config FILE`: for several people, each signing in with an account and each with a Turbops
  folder of their own ("For several people" below).

```text
turbops [--home FOLDER] --web [ADDRESS] [--res SIZE]
```

| Option | Does |
|---|---|
| `--web` | Serves on `127.0.0.1:8000` |
| `--web ADDRESS` | Another address on this machine: `:9090`, `127.0.0.1:9090`, `localhost`, `[::1]:9090` |
| `--res SIZE` | The terminal's size in cells, such as `120x40`; `auto` (the default) follows the browser window |

It prints the address to open, once, and serves until Ctrl+C:

```text
$ turbops --web
Serving Turbops at http://127.0.0.1:8000/?token=...
The address opens once, within 10 minutes; then that browser stays in for 12 hours. Restarting the server gives a new address and shuts every browser out.
Terminal size: the browser's window. Press Ctrl+C to stop.
```

## Who gets in

- **This machine only.** A network address is refused before anything is served. To use it from another
  machine, forward the port over SSH (`ssh -L 8000:127.0.0.1:8000`) and keep the server on loopback.
- **A secret token** in the address, printed once. Without it the server answers 403. A restart gives a new one.
- **Four tabs at most.** Each tab is Turbops started again, as you, with the same folder, inventory and audit
  record. Closing the tab ends that Turbops, with its consoles and tunnels.

Whoever opens the address has what you have at the desktop: your servers, your SSH agent and key files, and the
consoles. Do not give the address to anyone you would not give your seat to.

## What works in it

Everything the desktop does: server consoles and their tunnels, local consoles (a shell on the machine that
serves Turbops), the health panel, saved commands, the server dialog, host keys and the audit record.

To turn the consoles off in the web mode only, add this to `settings.json` ([[Configuration]]):

```json
{"web_consoles": false}
```

Then there is no Local console entry or key, connecting to a server says the consoles are off, and the tunnels
that open with a console do not open. The health panel and saved commands run apart still work. The desktop in
a terminal ignores the setting.

## For several people

`turbops --web-config FILE` serves Turbops to the accounts of `FILE`. Each browser tab first shows a sign-in
(account and password); Turbops starts only after it. `turbops web` writes and checks the file:

```text
turbops web configure FILE                guided creation or change of the file
turbops web config check FILE             checks it as the server would
turbops web user add ID --workspace WS    an account; its password is asked twice, only its hash is written
turbops web user passwd|disable|enable ID
turbops web workspace add ID ROOT
```

A small file, for this machine only:

```yaml
version: 1
server:
  listen: "127.0.0.1:8080"
  public_url: "http://127.0.0.1:8080"
  state: "/srv/turbops-web/state"     # the accounts' folders go here
workspaces:
  - id: ops
    root: "/srv/turbops-web/ops"      # each account needs one; Turbops does not use it
accounts:
  - id: alice
    name: Alice
    password: "$argon2id$..."         # written by turbops web user add, never by hand
    workspaces: [ops]
```

Then `turbops --web-config FILE`. The format is TurboFrame's hosted mode (its `docs/multiuser-web.md`).

- **Each account has its own Turbops folder**, `STATE/ACCOUNT/home/.config/turbops`: its own inventory, known
  hosts, audit record and settings. `--home` does not go with `--web-config`.
- **The server's SSH agent never reaches an account.** Accounts log in with key files in their own folder, or a
  password.
- **Server consoles** open, unless that account's `settings.json` says `"web_consoles": false`. **The local
  console** appears only if the file says `programs: allow`, which needs an isolation backend.
- **Isolation matters.** Without a backend (the default), every session runs as the user who started the server,
  so an account could read that user's files, a private key named by its full path among them. Run the server as
  a user of its own with nothing else in its home, or set `execution.isolation: bubblewrap` (Linux) with
  `execution.network: host`; without `network: host`, SSH reaches no server.
- **A network address needs TLS**, the file's own or a proxy's on this machine.
