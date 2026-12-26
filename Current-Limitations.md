# Current Limitations

What Turbops 0.0.7 does not do yet. Some of it is planned ([[Roadmap]]); some is left out on purpose.

## Connecting

| Not yet | What happens | Instead, for now |
|---|---|---|
| Jump hosts (`jump` in the inventory) | The server is refused, saying why | Coming in 0.0.8 ([[Jump Hosts]]); until then, run Turbops on a host that reaches it ([[Practical Workflows]]) |
| Secrets in the system keyring (`keyring:`) | Refused when connecting in 0.0.7, saying why | Coming in 0.0.8 ([[SSH Authentication]]); until then, the SSH agent or a key file |
| Pageant on Windows | Not used as an agent | The OpenSSH Authentication Agent service, or a key file ([[SSH Authentication]]) |
| Passwords and keyboard-interactive login | Not offered in 0.0.7 | Coming in 0.0.8, asked each time ([[SSH Authentication]]); until then, keys |
| `~/.ssh/config` | Not read: user, port and key come from the inventory | Put them in the inventory |
| Host certificates (`@cert-authority`) | Such a server is blocked | Trust its host key directly |
| Agent forwarding, X11 forwarding, dynamic forwarding (`ssh -D`) | Not offered | |
| Port forwarding (`ssh -L`, `ssh -R`) | Declared per host in the inventory, opened with its console (since 0.0.6) | [[Tunnels]] |
| Copying files (SFTP, scp) | Not offered | `scp`/`rsync` from a console, or Midnight Commander's own SFTP link |
| Actions from the health panel (restart a service) | The panel only reads (since 0.0.7) | A console |
| Reconnecting on its own | A lost session stays lost; Turbops never logs in again without you asking | Enter on the server again, or from 0.0.8 Alt+R in the ended console ([[SSH Consoles]]); `tmux` on the server keeps your work |

## The desktop

| Not yet | Notes |
|---|---|
| Groups in the list | Groups and profiles work in the file, but the list shows every server, sorted by name |
| Search or filter in the list | |
| Editing groups, profiles and jump settings in the dialog | Edit `hosts.toml` by hand |
| Settings other than the colours | Options > Colors keeps the theme; nothing else is set in the program |
| Saving and restoring the open consoles | |
| Web mode (Turbops in a browser) | Planned, with SSH consoles off unless turned on |

## Operations

| Not yet | Notes |
|---|---|
| Command line for servers (list, check, with JSON) | Only `--version`, `--check`, `--home` in 0.0.7; `turbops hosts list`, `show` and `check` coming in 0.0.8 ([[Command Line]]) |
| Saved commands, previewed and confirmed | Coming in 0.0.8: run apart, or typed in a console without Enter ([[Saved Commands]]) |
| A full audit of every operation | Recorded today: keys trusted and tunnels opened; coming in 0.0.8: each connection, saved command and inventory change, `turbops audit list` and a 365-day retention ([[Audit Record]]) |

## Platforms and packaging

| Not yet | Notes |
|---|---|
| macOS, Linux on arm64 | No executables yet; install from source |
| Linux older than glibc 2.35 | The executable does not run; install from source |
| Signed executables | Windows may warn on the first run |
| Packages (`.deb`, `.rpm`, `.msi`), an updater | Replace the executable to update |

## Nesting

Turbops inside Turbops works, with the limits in [[Nested Applications]]: Ctrl+] always goes to the outermost
Turbops, and the inner desktop is reached with the mouse.

## Left out on purpose

- **No plugins.** Turbops composes with your servers' own programs instead.
- **Never writing `~/.ssh/known_hosts`.** Your other SSH tools are not changed by what you trust in Turbops.
- **No secrets in files.** Passphrases are asked and not kept; the inventory holds references only.
