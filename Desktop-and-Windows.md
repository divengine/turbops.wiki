# Desktop and Windows

Turbops is a TurboFrame desktop: a menu bar at the top, a status line at the bottom, and numbered windows in
between. If you have used Turbo Pascal, Midnight Commander or any Turbo Vision program, you already know it.

![The desktop with the Servers menu open](images/menu.png)

## The parts

- **Menu bar**: **Servers**, **Window**, **Help**. **F10** opens it; the highlighted letter picks an entry.
- **Status line**: the keys you can press now, and Turbops's short messages (a host key that matched,
  "Saved.", a hint when a command needs a selected server).
- **Windows**: the server list (window 1) and one window per console. Each has a number, shown on its frame.
- **Dialogs**: forms and questions, in front of everything until you answer.

## The menus

| Menu | Entry | Does |
|---|---|---|
| Servers | Connect (Enter) | Opens the selected server in a new console window |
| | Local console (Alt+L) | A shell on this machine, in a console window ([[SSH Consoles#a-local-console]]) |
| | Add (Ins), Edit (F4), Remove (Del) | Changes the inventory ([[Server Management]]) |
| | Check host key | Checks the selected server's key without logging in |
| | Health | The selected server's health, only read ([[Health Panel]]) |
| | Saved commands (since 0.0.8) | The server's saved commands from `hosts.toml`; runs one apart, or types it in its console without Enter, after the question its effect asks ([[Saved Commands]]) |
| | Tunnels | The open tunnels and their traffic; closes them ([[Tunnels]]) |
| | List | Brings the server list back |
| | Reload | Reads the inventory file again |
| | Exit (Alt+X) | Closes every console and exits, asking first if consoles are open |
| Window | List (Alt+0) | Every window, the one on top first: type to filter, Enter brings the chosen one up |
| | Tile | Arranges the windows side by side, filling the desktop |
| | Cascade | Staggers the windows, the one on top in front |
| | Next (F6) | Brings up the next window |
| | Close | Closes the active window (for a console, ends its session) |
| | Dock list | Keeps the server list at the left edge; again, frees it |
| Options | Colors | The theme and the colour depth |
| Help | Keys | The keys, in short |
| | About | The version and the inventory file in use |

## Windows with the keyboard

| Key | Does |
|---|---|
| Alt+1 ... Alt+9 | Brings up that window |
| Alt+0 | The window list: past nine windows too |
| F6 | The next window |
| Window > Tile | Side by side |
| Window > Cascade | Staggered |
| Window > Close | Closes the active window |

In a console, the keys go to the server. Press **Ctrl+]** first to give the keyboard back to the desktop, then
use F10, Alt+number or F6. Alt+0 in a console that has the keyboard goes to the program, like any other key.

## Windows with the mouse

| Action | Does |
|---|---|
| Click a window | Brings it up (and for a console, gives it the keyboard) |
| Drag the title bar | Moves the window |
| Drag a lower corner | Resizes it |
| The `[▲]` box on the frame | Zooms the window to the whole desktop; `[▼]` puts it back |
| The `[■]` box on the frame | Closes it |
| Click a menu | Opens it |

A console that is resized tells the server its new size, so the shell and full-screen programs redraw to fit.

## Arranging your work

**Tile** gives every window an equal part of the desktop: two consoles side by side, four in a grid.
**Cascade** staggers them so every title bar shows, and **Window > List** (Alt+0) finds a window by name
when there are many.

![Four windows tiled](images/consoles-tiled.png)

Some habits that work well:

- Keep the server list as window 1: **Ctrl+]**, **Alt+1**, pick a server, **Enter**, and you have a new
  console.
- Zoom (`[▲]`) the console you are working in, and tile again when you want to see everything.
- Close the server list (**Window > Close**) when you need the room; **Servers > List** brings it back.

## Docking the server list

**Window > Dock list** keeps the server list against the left edge, as tall as the desktop and 40 columns wide
the first time; drag its lower corner to change the width. **Tile** and **Cascade** then arrange the consoles
beside it, never over it, and it stays there when the terminal changes size. Choose **Dock list** again and the
list is free where it is. Closed while docked, **Servers > List** opens it docked again.

Turbops remembers the list's place for the next start: docked and how wide, or, when it was free, where it was
and its size. Consoles are not remembered: each session ends with Turbops.

## Colours and terminals

Turbops draws with the colours your terminal offers. Use a terminal with 256 colours or more (most Linux
terminals, Windows Terminal, tmux with `xterm-256color`). The old Windows console window draws lines and
colours poorly.

**Options > Colors** (since 0.0.2) picks the theme: the whole desktop takes
each one as you move through the list, OK keeps it for the next start, Cancel goes back. The colour depth
there (automatic, true colour, 256 or 16) is for a terminal that says less than it can, as often over SSH or
tmux, and applies from the next start. The server list is a cyan window: in the default theme black on cyan
with a white frame, the selected server cyan on black. Every theme draws it in its own colours.

Under `NO_COLOR` (since 0.0.6), a first start with no theme kept is phosphor-white, black and greys; a theme
chosen in Options > Colors still wins.

## Exiting

**Alt+X** or **Servers > Exit**. With consoles open, server or local, Turbops asks first, then closes every session, each within
two seconds.
