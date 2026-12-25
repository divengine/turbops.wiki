# SSH Consoles

A console is a window with a terminal in it, connected to one server over SSH. It is a real terminal
(`xterm-256color`), so anything that runs in a terminal runs in it: a shell, `top`, `less`, an editor, a file
manager, another terminal desktop.

![A console on web-01](images/console.png)

## Opening one

Select a server in the list and press **Enter** (or **Servers > Connect**). In order:

1. **Host key**: checked against your known_hosts files; a new key is trusted only when you type `yes`
   ([[Host Key Verification]]).
2. **Credential**: the agent's keys, or the key file and its passphrase ([[SSH Authentication]]).
3. **Login and shell**: each has 15 seconds.
4. **Window**: it opens only once the shell is open. A refusal is said in a dialog and leaves no empty window.

A server behind a bastion is reached through it, each hop checked the same way ([[Jump Hosts]], from 0.0.8).

Each console is its own SSH connection. Open as many as you need, on the same server or others: one for a log,
one for an editor, one for a shell.

## Typing

Every key goes to the server, F-keys and Alt combinations included, so programs like Midnight Commander and
htop get their own keys. The one exception:

| Key | Does |
|---|---|
| **Ctrl+]** | Gives the keyboard back to the desktop: F10, Alt+number, F6 (and Alt+0) work again. Click the console to type in it again |

## History, selection, copy and paste

| Do | To |
|---|---|
| Shift+PageUp, Shift+PageDown, or the mouse wheel | Scroll back through the history (5000 lines) |
| Drag with the mouse | Select text; it is copied when you release the button. Dragging past an edge scrolls |
| Paste from your terminal (as you usually paste there) | Sends the text to the server |

A paste that would press Enter by itself (text with a line break) is confirmed first, so a stray paste does not
run commands on a server. New output brings the view back to the bottom.

The copy reaches your system clipboard through your terminal (OSC 52). Most modern terminals allow it; some
need it turned on.

Programs that use the mouse (Midnight Commander, htop) get your clicks, drags and the wheel; hold **Shift** to
select text or scroll the history instead.

## Size

A console follows its window: resize it with the mouse, zoom it, or tile the desktop, and the server is told
the new size, so shells wrap and full-screen programs redraw to fit. A console opens at 80 x 24 and takes the
window's size once it is shown.

## A local console

*Since 0.0.2.*

**Servers > Local console**, or **Alt+L**, opens a shell on the machine Turbops runs on, in the same kind of
window, with no SSH: no server, no key and nothing in the inventory.

- The shell is yours: `$SHELL` (or `/bin/sh`) on Linux, `%COMSPEC%` (usually `cmd.exe`) on Windows, running
  as you, in your home folder.
- Its title starts with `Local:` and says whose shell on which machine it is, `Local: you@your-machine`, so it
  is never mistaken for a server's.
- Typing, history, selection, size and closing work as in a server's console; its history keeps 1000 lines.
- It can be open next to server consoles, and as many as you like.
- In web mode, when it comes, it is off: there it would be a shell on the machine serving Turbops.
- On Linux, 0.0.2 had two problems in local consoles, both fixed in 0.0.3: it could not start a shell when
  Turbops ran on a Python installed by uv, and a program writing to a closed pipe printed "Broken pipe"
  ([[Troubleshooting#the-local-console]]).

## Several consoles

![Three consoles and the server list, tiled](images/consoles-tiled.png)

- **Window > Tile** arranges them; **Alt+number** or **F6** moves between them (after **Ctrl+]** when you are
  in a console). **Window > Cascade** staggers them and **Window > List** (**Alt+0**)
  picks one by name; in a console that has the keyboard, Alt+0 goes to the program.
- Each console's title says which server and user it is: `web-01: deploy@web-01.example.com`.
- Consoles are independent: closing one, or losing its connection, does not touch the others.

## When a session ends

- **You exit the shell** (`exit`, Ctrl+D): the window stays and says how the shell ended, with its status,
  until you close it.
- **The connection is lost**: the window says "The connection was lost." Keepalives every 30 seconds notice a
  dead connection after three missed answers.
- **You close the window** (Window > Close, or its `[■]` box): the session is closed within two seconds.
- **You exit Turbops** with consoles open: it asks first, then closes every session.

Turbops does not reconnect on its own. To start again, select the server and press Enter.

## Reconnecting, and closing every connection (coming in 0.0.8)

- **Servers > Reconnect (Alt+R)**, on a console whose session ended: the same server again, in the same window
  place, size and number. It is an ordinary connection: the key is checked again (through the jump hosts too) and
  the credential asked again. If it fails, a dialog says why and the ended console stays as it was. On a console
  still connected it only says so.
- **Servers > Close all connections** asks first, naming how many console sessions, tunnels and health windows are
  open. Then it ends every server console's session (the windows stay, ready for Alt+R), closes every tunnel
  (`keep` ones too) and closes the health windows with their own connections. Local consoles are not touched.

## What the program on the server cannot do

The console keeps some things from the program it runs:

- It cannot read or set your clipboard (OSC 52 from the server is refused).
- It cannot change the window's title.
- It cannot flood the desktop: past 1 MiB of output not yet drawn, Turbops stops reading until it catches up.

Errors are fixed texts, never words from the server. See [[Troubleshooting]].
