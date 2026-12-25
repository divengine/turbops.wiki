# Keyboard Shortcuts

All the keys of Turbops 0.0.7. **Help > Keys** shows the main ones inside Turbops.

## Anywhere on the desktop

| Key | Does |
|---|---|
| F10 | Opens the menu bar |
| Alt+X | Exit (asks first when consoles are open) |
| Alt+1 ... Alt+9 | Brings up that window |
| Alt+0 | The window list, the one on top first (in a console, after Ctrl+]) |
| F6 | Brings up the next window |
| Alt+L | Opens a local console: a shell on this machine |
| Alt+R | Reconnects an ended console to its server, in the same window (coming in 0.0.8) |

## In the server list

| Key | Does |
|---|---|
| Up, Down, PageUp, PageDown, Home, End | Moves the selection |
| Enter | Connects to the selected server in a new console |
| Insert | Adds a server |
| F4 | Edits the selected server |
| Delete | Removes the selected server, after a question |

## In a console

| Key | Does |
|---|---|
| Any key | Goes to the server, F-keys and Alt combinations included |
| Ctrl+] | Gives the keyboard back to the desktop until you click the console |
| Shift+PageUp, Shift+PageDown | Scrolls the history |
| Drag (mouse) | Selects and copies; Shift+drag when the program uses the mouse |
| Mouse wheel | Scrolls the history; Shift+wheel when the program uses the mouse |

## In menus

| Key | Does |
|---|---|
| Left, Right | The previous or next menu |
| Up, Down | Moves in the menu |
| Enter | Runs the entry |
| The highlighted letter | Runs that entry |
| Esc | Closes the menu |

## In dialogs

| Key | Does |
|---|---|
| Tab, Shift+Tab | Next or previous field |
| Enter | The default button (OK) |
| Esc | Cancel |
| Space | Presses the focused button or picks the focused choice |

## Menu entries without a key

| Entry | Does |
|---|---|
| Servers > Check host key | Checks the selected server's key without logging in |
| Servers > Health | The selected server's health (or the console's on top); Refresh, Every |
| Servers > Tunnels | The open tunnels and their traffic; in it, Delete closes the selected one |
| Servers > Close all connections | Ends every server session, tunnel and health window, after a question (coming in 0.0.8) |
| Servers > List | Brings the server list back |
| Servers > Reload | Reads the inventory file again |
| Window > List | The window list, as Alt+0 |
| Window > Tile | Arranges the windows side by side |
| Window > Cascade | Staggers the windows, the one on top in front |
| Window > Dock list | The server list at the left edge, or free again |
| Window > Close | Closes the active window |
| Help > Keys, Help > About | The keys; the version and the inventory in use |

## Keys in nested desktops

When another Turbops (or another TurboFrame desktop) runs inside a console, the outer Turbops takes Ctrl+]
first. See [[Nested Applications]] for how to reach the inner desktop.
