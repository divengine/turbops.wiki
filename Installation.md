# Installation

The short path is in [[Getting Started]]. This page has the details.

## Platforms

| | Linux | Windows |
|---|---|---|
| Executable | x86_64, glibc 2.35 or later | 10 or 11, x86_64 |
| Built and checked | on Ubuntu 22.04 in CI | on Windows in CI |
| Terminal | any terminal with 256 colours (xterm-256color), also over SSH and inside tmux | Windows Terminal |

Linux and Windows are the supported systems. There are no macOS or arm64 executables yet; on another system,
install from source (below).

## The release files

Each [release](https://github.com/divengine/turbops/releases) has:

| File | What |
|---|---|
| `turbops-VERSION-linux-x86_64.tar.gz` | The Linux executable in a folder |
| `turbops-VERSION-windows-x86_64.zip` | The Windows executable in a folder |
| `turbops-VERSION-py3-none-any.whl`, `turbops-VERSION.tar.gz` | The Python package and its source |
| `SHA256SUMS` | The checksum of every file |

The folder in each archive:

| File | What |
|---|---|
| `turbops` or `turbops.exe` | The program: one file with everything it needs |
| `INSTALL.txt` | How to install and run it, in short |
| `LICENSE.txt` | Turbops's license (GPL-3.0-or-later) |
| `SOURCE.txt` | The commit it was built from |
| `licenses/` | The license of every package inside, Python's, and the parts built into them |

## Check the download

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

```powershell
Get-FileHash .\turbops-0.0.6-windows-x86_64.zip   # the hash must match its line in SHA256SUMS
```

Then `turbops --check` (Windows: `.\turbops.exe --check`) must say `ok`.

## Where to put it

**Linux.** Copy `turbops` to a folder on your `PATH`: `~/.local/bin` for you alone, or `/usr/local/bin` for
everyone on the machine. Keeping the unpacked folder (for example in `~/.local/opt/`) keeps the license texts
next to the program.

```bash
mkdir -p ~/.local/opt ~/.local/bin
tar xzf turbops-0.0.6-linux-x86_64.tar.gz -C ~/.local/opt
cp ~/.local/opt/turbops-0.0.6-linux-x86_64/turbops ~/.local/bin/
turbops --version
```

**On a server.** The same executable runs on a server you reach over SSH, as root or as any user. That is how
you use a server as an administration desktop ([[Nested Applications]]):

```bash
sudo tar xzf turbops-0.0.6-linux-x86_64.tar.gz -C /opt
sudo ln -s /opt/turbops-0.0.6-linux-x86_64/turbops /usr/local/bin/turbops
```

**Windows.** Keep the unzipped folder where you like, and run `turbops.exe` from Windows Terminal, or add the
folder to your user `PATH`. The executable is not signed yet, so SmartScreen may ask the first time.

## Updating and removing

There is no updater. Your inventory, trusted keys, their record and your settings live in Turbops's own
folder ([[Configuration]]), never next to the executable, so:

- **Update:** download the new archive, check it against `SHA256SUMS`, and put its executable in place of the
  old one. The folder stays and the new version reads it. Keep the old executable under another name if you
  want a way back.
- **Remove:** delete the executable and the folder it came in. Your inventory and trusted keys stay in
  Turbops's folder until you delete that too (`~/.config/turbops`, `%APPDATA%\turbops`, or your `--home`).
  `~/.ssh` is never written, so there is nothing to clean there.
- **From source:** `pip install --upgrade "turbops @ git+https://github.com/divengine/turbops"`, and
  `pip uninstall turbops`, in the same environment.

## From source

With Python 3.11 or later. Turbops is not on PyPI: do not run `pip install turbops`, that name belongs to
someone else.

```bash
python -m venv .venv && . .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install "turbops @ git+https://github.com/divengine/turbops@v0.0.6"
turbops --check
```

Or with the wheel of a release:

```bash
pipx install https://github.com/divengine/turbops/releases/download/v0.0.6/turbops-0.0.6-py3-none-any.whl
```

## The command line

| Command | Does |
|---|---|
| `turbops` | Opens the desktop |
| `turbops --home FOLDER` | Uses another folder for the inventory and trusted keys |
| `turbops --version` | Says which version is installed |
| `turbops --check` | Checks that the desktop, SSH and the console load, then exits; touches no folder |
| `turbops --help` | The options |
