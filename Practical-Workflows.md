# Practical Workflows

What you can do with Turbops today, with the commands you already know. Turbops gives you the windows, the
server list and the checked connection; the work is done by your servers' own tools.

Each workflow says how far it has been checked:

| Mark | Means |
|---|---|
| **Tested** | Done by hand against real servers with this release |
| **Pictured** | Done for this wiki's pictures, against demo servers on one machine |
| **Expected** | Not tried yet; follows from how Turbops works (a real terminal over SSH). Report it if it does not work |

## Several servers at once (Tested)

Open a console on each server you are working on, and tile them.

1. Select `web-01`, **Enter**. **Ctrl+]**, **Alt+1** back to the list.
2. Select `db-01`, **Enter**. Again for `web-02`.
3. **Ctrl+]**, then **Window > Tile**.

![The server list and three consoles, tiled](images/consoles-tiled.png)

Every console has its own SSH connection: a slow command in one does not hold the others, and closing one
leaves the rest open.

## Several sessions on one server (Expected)

Select the same server and press Enter again: each Enter opens a new, independent session. Typical layout: a
log being followed in one window, a shell in another, an editor in a third.

## Monitoring with htop, btop or bpytop (Tested with bpytop; htop Pictured)

```bash
htop            # or: btop, bpytop, top
```

Full-screen monitors draw at the console's size and redraw when you resize or tile. Their F-keys and mouse
work: every key goes to the program, and clicks too when it uses the mouse.

## Files with Midnight Commander (Tested)

```bash
mc                       # or: mc /var/www /var/log/nginx   (two panels)
```

![Midnight Commander on web-01](images/mc.png)

F-keys, Tab between panels, F3 to view, F4 to edit, F5 to copy, F10 to quit all go to mc. To give the keyboard
back to Turbops, use **Ctrl+]**, not F10.

## Editing with vim or nano (vim Pictured; nano Expected)

```bash
vim /etc/nginx/sites-available/example.conf
sudo nano /etc/ssh/sshd_config
```

![vim on web-01, with syntax colours](images/vim.png)

For a change you cannot afford to get wrong, keep a second console open on the same server before you
restart a service: if the change locks you out, the session you already have is still there.

## Logs and services (Expected)

```bash
sudo journalctl -u nginx -f                  # follow a service's log
tail -n 100 -f /var/log/nginx/error.log
less +F /var/log/syslog
sudo systemctl status nginx
sudo nginx -t && sudo systemctl reload nginx
```

A useful layout: on the left, the log being followed; on the right, the shell where you change and reload the
service. `sudo` asks its password in the console as it would in any terminal; Turbops does not see or keep it.

## Git and command-line tools (Expected)

```bash
cd /srv/app && git status && git log --oneline -5
git pull --ff-only
docker ps        # kubectl get pods, psql, redis-cli, mysql...
```

Anything interactive works as it does in your terminal: `git add -p`, `psql`'s prompt, a pager.

## Other terminal programs (Expected)

Any program that runs in an `xterm-256color` terminal: `tmux` or `screen` on the server (so that a session
survives a lost connection), `ncdu`, `lazygit`, `k9s`, `ranger`, `nmtui`. Turbops does not need to know them.

Programs that set the window's title or use the clipboard through escape codes (OSC 52) cannot do so: the
console refuses both ([[SSH Consoles]]).

## Divide and Turbodoo on a server (Expected)

[Divide](https://github.com/divengine/divide) and [Turbodoo](https://github.com/divengine/turbodoo) are
TurboFrame desktops too, so they run in a Turbops console like any terminal program, on the server where the
code lives.

| | Install on the server | What it needs there |
|---|---|---|
| Divide | A release binary for Linux (or `.deb`, `.rpm`, AppImage), or `pipx install git+https://github.com/divengine/divide.git` ([its Installation page](https://github.com/divengine/divide/wiki/Installation)) | PHP, to render with Div and run PHP files |
| Turbodoo | A release binary for Linux (or `.deb`, `.rpm`, AppImage), or the Python package ([its Installation page](https://github.com/divengine/turbodoo/wiki/Installation)) | The Odoo addons to work on; basedpyright for Python intelligence |

Then, in a console on that server:

```bash
divide ~/sites/my-generator
turbodoo ~/odoo/addons
```

The keyboard rules are those of [[Nested Applications]]: the program gets every key but Ctrl+].

## Turbops inside Turbops (Tested)

Install Turbops on a server, open a console there, and run `turbops`: a whole second desktop, with its own
server list and its own consoles, inside your console.

![Turbops inside a Turbops console](images/nested.png)

How it works, and what to expect from keys and the mouse: [[Nested Applications]].

## A server as your administration desktop (Tested)

Put Turbops on a server that reaches your infrastructure (an administration host on the private network) and
keep there the inventory, the trusted keys and the keys to log in. From anywhere, reach that one server, run
`turbops`, and work on the rest from there.

```text
your laptop                    admin host (Turbops installed)         private network
┌──────────────┐   SSH    ┌──────────────────────────────┐   SSH   ┌──────────┐
│ Turbops, or  │ ───────▶ │ turbops                      │ ──────▶ │ web-01   │
│ any terminal │          │  ~/.config/turbops/hosts.toml│ ──────▶ │ db-01    │
└──────────────┘          │  keys stay on this host      │ ──────▶ │ files-01 │
                          └──────────────────────────────┘         └──────────┘
```

You can reach the admin host from a Turbops console (as in the picture above) or from a plain `ssh` in any
terminal; the admin host's Turbops is the same either way. Its keys never leave it, since Turbops does not
forward agents. The servers behind it need not be reachable from your laptop at all.

This is not a jump host: each connection from the admin host is made by the Turbops running there. Native jump
hosts are planned ([[Current Limitations]]).
