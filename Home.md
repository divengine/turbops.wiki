# Turbops

**Your servers, in windows, in the terminal.**

Turbops is a desktop for looking after remote servers over SSH, drawn in the terminal. It lists your servers,
checks each server's host key before anything else, and opens each one in a console window: a real terminal
where `htop`, Midnight Commander, `vim` or another full-screen program runs as it would in any terminal. Open
as many consoles as you need, on one server or on many, tile them, move them, and close them.

![A quick tour: the server list, a console on web-01, a second on db-01, then four windows tiled with htop and Midnight Commander](images/tour.gif)

It is built on [TurboFrame](https://github.com/divengine/turboframe), the Divengine framework for desktop
applications in the terminal, in the spirit of the Borland tools: overlapping numbered windows, drop-down
menus, dialogs with shadows, and a status line that always shows the next key.

## What it is, and what it is not

Turbops does one thing: it gives you a workspace for your own infrastructure, the UNIX way. Each console is a
plain SSH session with a terminal; what you run there is up to you and your servers' own tools. Turbops does
not replace them, wrap them or reimplement them.

- **Not a terminal emulator.** Your terminal stays the one you use. Turbops runs inside it, and draws its own
  windows and consoles there.
- **Not an IDE.** It does not edit projects. Edit files with the editors on your servers.
- **Not a plugin platform.** There are no plugins and no integrations to install. A program that runs in a
  terminal runs in a Turbops console, and that includes other TurboFrame desktops and Turbops itself
  ([[Nested Applications]]).

## What it does today (0.0.8)

- **A list of your servers** from one small TOML file, edited in a dialog or by hand: [[Server Management]],
  [[Configuration]].
- **Host keys checked first.** A new key is trusted only when you type `yes`, and the trust is recorded first;
  a changed, revoked or conflicting key blocks the connection: [[Host Key Verification]].
- **Login with keys, a password or the system keyring**: the SSH agent or a key file, a password asked each time,
  or a secret read from the keyring; nothing is kept: [[SSH Authentication]].
- **Jump hosts**: servers behind a bastion, each hop's key checked, no agent forwarded: [[Jump Hosts]].
- **SSH consoles in windows**: several at once, on the same server or others, with history, selection and
  copy, and resizing that the server follows: [[SSH Consoles]], [[Desktop and Windows]].
- **Local consoles**: a shell on your own machine next to the server consoles (Alt+L):
  [[SSH Consoles#a-local-console]].
- **Many windows**: Tile, Cascade, a window list (Alt+0), and the server list docked at the left edge, its place
  kept for the next start: [[Desktop and Windows]].
- **Tunnels**: ports forwarded through a server, as `ssh -L` and `ssh -R`, with their traffic in a window:
  [[Tunnels]].
- **A health panel**: a server's load, memory, disks, failed units, journal errors, containers and
  certificates, read with standard commands and nothing installed: [[Health Panel]].
- **Saved commands**: declared in the inventory with their effect, shown before they run, confirmed as their
  effect asks, run apart or typed in a console: [[Saved Commands]].
- **An audit record** of every operation, with no secrets, and a command line for scripts: [[Audit Record]],
  [[Command Line]].
- **Themes**: Options > Colors, kept for the next start: [[Desktop and Windows#colours-and-terminals]].
- **Full-screen programs** over SSH: monitors, file managers, editors, other terminal desktops:
  [[Practical Workflows]].
- **One executable** for Linux and one for Windows, with the license texts of everything inside:
  [[Getting Started]].

What is not there yet is listed plainly in [[Current Limitations]]; what is planned, in [[Roadmap]].

## A look

| | |
|---|---|
| ![Four windows tiled: the server list, htop on web-01, a shell on db-01, Midnight Commander on web-02](images/consoles-tiled.png) | ![Turbops inside a Turbops console: the inner desktop with its own server list and htop on web-01](images/nested.png) |
| Four windows tiled: the list and three consoles | Turbops inside Turbops, over SSH |

The pictures in this wiki were made from the real program against demo servers with made-up names
(`*.example.com`).

## Start here

1. [[Getting Started]]: install, add a server, connect.
2. [[SSH Consoles]] and [[Keyboard Shortcuts]]: how to work in the windows.
3. [[Practical Workflows]]: what people do with it.

Turbops is free software under the GPL, version 3 or later. It is at an early stage: what this wiki describes
is in the current release; what is not, is said to be planned.
