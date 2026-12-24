# Getting Started

From download to your first console in a few minutes. More detail on each step: [[Installation]],
[[Server Management]], [[SSH Authentication]], [[Host Key Verification]].

## 1. Download

From the [latest release](https://github.com/divengine/turbops/releases/latest):

| File | For |
|---|---|
| `turbops-VERSION-linux-x86_64.tar.gz` | Linux, 64-bit, glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36 and later) |
| `turbops-VERSION-windows-x86_64.zip` | Windows 10 or 11, 64-bit |
| `SHA256SUMS` | The checksum of every file |

Nothing else is needed: no Python, no libraries.

## 2. Install and check

**Linux**

```bash
sha256sum -c --ignore-missing SHA256SUMS      # "OK" for the file you downloaded
tar xzf turbops-*-linux-x86_64.tar.gz
cd turbops-*-linux-x86_64
./turbops --check
mkdir -p ~/.local/bin && cp turbops ~/.local/bin/    # to run it from anywhere
```

**Windows** (PowerShell, in Windows Terminal)

```powershell
Get-FileHash .\turbops-0.0.7-windows-x86_64.zip      # compare with its line in SHA256SUMS
Expand-Archive .\turbops-0.0.7-windows-x86_64.zip -DestinationPath .
cd .\turbops-0.0.7-windows-x86_64
.\turbops.exe --check
```

`--check` loads the desktop, SSH and the console, then says `ok` and exits; it touches no folder. On Linux:

```text
turbops 0.0.7: ok (Python 3.12.16, Linux; TurboFrame 0.7.0, AsyncSSH 2.25.0)
```

The executable is not signed yet: Windows may warn the first time ("More info", then "Run anyway").

## 3. Start it

```bash
turbops
```

The first start creates Turbops's folder (`~/.config/turbops` on Linux, `%APPDATA%\turbops` on Windows) with an
empty inventory, and shows the server list: "No servers yet". Each start of the executable unpacks it to a
temporary folder first, which takes a second or two.

## 4. Add a server

Press **Insert** (or **Servers > Add**). Fill in:

- **Name**: how you call it, such as `web-01` (`a-z`, `0-9`, `.`, `_`, `-`).
- **Address**: its host name or IP address, without user or port.
- **Port**: 22 unless the server uses another.
- **User**: the account you log in with.
- **Authentication**: **SSH agent**, or **Key file** with the private key's path (**Browse** picks it).
- **Description**: optional, shown in the list.

![The server dialog, adding backup-01](images/add-server.png)

**OK** saves it to the inventory. If something is wrong, the dialog stays open with what you typed and says
what to fix.

## 5. Connect

Select the server and press **Enter**.

1. The first time, Turbops shows the server's **host key** fingerprint. Compare it with one you got another
   way (on the server: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`), then type `yes` and **OK**. If
   the key is already in your `~/.ssh/known_hosts`, there is nothing to ask.
2. If the key file is locked, Turbops asks for its **passphrase**. It is used once and not kept.
3. The console opens in a window, with your shell on the server.

![A console on web-01 next to the server list](images/console.png)

Every key you type goes to the server. **Ctrl+]** gives the keyboard back to the desktop, so that **F10** opens
the menu and **Alt+1** brings up the server list; click the console to type in it again.

## 6. Next

- Open more consoles: select another server and press Enter. **Window > Tile** puts them side by side.
- Learn the keys: [[Keyboard Shortcuts]], or **Help > Keys** in Turbops.
- See what you can do: [[Practical Workflows]].
- Exit with **Alt+X**. With consoles open, Turbops asks first, then closes every session.
