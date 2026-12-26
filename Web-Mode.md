# Web mode

> Coming in the next version of Turbops (merged, not yet released). Turbops 0.0.8 has no web mode.

`turbops --web` opens the same desktop in a browser: the same windows, menus and keys, drawn by a terminal in
the page. It is served on this machine only.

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

## Not yet

Accounts with a sign-in (TurboFrame's hosted mode, `--web-config`) come in a later step.
