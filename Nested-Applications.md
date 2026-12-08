# Nested Applications

A Turbops console is a full terminal. Whatever runs in a terminal runs in it, and that includes complete
terminal desktops: Midnight Commander, other TurboFrame applications, and Turbops itself. One Turbops can open
a console on a server where another Turbops runs, which opens consoles of its own, and so on.

![Turbops inside a Turbops console: the outer desktop, the ops-desk console, and inside it a second desktop with its server list and htop on web-01](images/nested.png)

In the picture, from the outside in:

1. The **outer Turbops**, on your machine: its menu bar at the very top and its status line at the very bottom.
2. Its console `ops-desk: ops@ops.example.com`, an SSH session to the administration host.
3. Inside it, the **inner Turbops**, running on `ops.example.com`: its own menu bar, its own server list (read
   from `/home/ops/.config/turbops/hosts.toml` on that host) and its own status line.
4. The inner Turbops's console `web-01: deploy@web-01.example.com`, with `htop` running on `web-01`.

This was tested by hand against real servers with Turbops 0.0.1.

## How it composes

```text
your terminal
└── Turbops (your machine)                         reads your inventory and keys
    ├── console: SSH to web-01 ── bash, htop, mc...
    └── console: SSH to ops-desk
        └── Turbops (ops-desk)                     reads ops-desk's inventory and keys
            ├── console: SSH to web-01 ── bash, vim...
            └── console: SSH to db-01 ── psql...
```

Nothing special happens at any level: each console is a terminal, and the inner Turbops is just a program
drawing in it, as `htop` would. No VNC, no X11, no graphical server, no plugin, no integration between the two
programs. The same is true of any terminal desktop: [Divide](https://github.com/divengine/divide) or
[Turbodoo](https://github.com/divengine/turbodoo) on a server run in a console in the same way
([[Practical Workflows]]).

## Each level is its own

| | Outer Turbops (your machine) | Inner Turbops (the server) |
|---|---|---|
| Process | On your machine | On the server, started by your shell there |
| Inventory and trusted keys | Your `~/.config/turbops` | The server's `~/.config/turbops` |
| Login keys | Your agent or key files | The server's agent or key files |
| Host key checks | Against your known_hosts files | Against the server's |
| Its consoles | Connections from your machine | Connections from the server |

Your agent is never forwarded, so the inner Turbops cannot use your keys: it logs in with the keys on the
server. Closing the outer console ends the SSH session, and with it the inner Turbops and every connection it
had.

## Keyboard

Keys go from the outer Turbops to the console, and from there to whatever program is in front, inner Turbops
included. The outer desktop keeps only **Ctrl+]** for itself.

| You want to | Do |
|---|---|
| Type in an inner console | Just type: the inner console has the keyboard while it is in front |
| Use the outer desktop (its menu, Alt+number) | **Ctrl+]** |
| Use the inner desktop (its menu, its windows) | Click the inner desktop's menu bar or one of its windows with the mouse |
| Back to typing in the inner console | Click it |

Since the outer Turbops takes Ctrl+] first, the inner one never receives it from your keyboard; the mouse is the
way to reach the inner desktop. With more levels, the same holds at every level: Ctrl+] belongs to the
outermost Turbops.

Reaching the inner desktop with the mouse follows from how a console passes mouse events to the program in
it; the manual test did not cover it yet. Report it if it does not work for you.

## Mouse

The inner Turbops asks its terminal for mouse events, so the outer console passes your clicks, drags and wheel
to it: you can click the inner menus, move and resize the inner windows, and click the inner consoles. Hold
**Shift** to select text in the outer console instead (the selection then covers what the outer console shows,
inner frames included).

## Size

When you resize, zoom or tile the outer console, the server is told the new size and the inner Turbops redraws
its desktop to fit. Its windows keep their own sizes and places: use the inner **Window > Tile** to arrange them
again. Each level frames the next, so give the outer console room: zoom it (`[▲]`) when you work inside.

## Limits to know

- **Ctrl+] belongs to the outermost Turbops.** Reach inner desktops with the mouse.
- **Keys some terminals keep.** Key combinations your own terminal or a level in between keeps for itself never
  reach the inner program, as in any nested terminal.
- **Colours** are those of a 256-colour terminal at every level after the first.
- **Speed** depends on the connections in between: every level adds its network round trip to each keystroke.
- **This is not a jump host.** The inner Turbops makes its own connections; Turbops 0.0.1 does not connect
  *through* a host on its own (jump hosts are planned: [[Roadmap]]).
