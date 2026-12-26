# Troubleshooting

Turbops's messages are fixed texts. Find yours below.

## Starting

| Symptom | Cause | Fix |
|---|---|---|
| `GLIBC_2.35 not found` (or another version) | The Linux system is older than the executable supports | Use a system with glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36), or install from source ([[Installation]]) |
| The executable does not start from `/tmp`, or says it cannot run a file there | Each start unpacks the program to a temporary folder; on some servers `/tmp` does not allow running programs | Point `TMPDIR` at a folder that does: `TMPDIR=~/.cache turbops` |
| Windows: "Windows protected your PC" | The executable is not signed yet | "More info", then "Run anyway", after checking the download against `SHA256SUMS` |
| Lines and colours look broken on Windows | The old console window | Use Windows Terminal |
| It starts slowly | The executable unpacks itself first, a second or two | Normal |
| `turbops --check` does not say `ok` | A part did not load | Report it with the full output ([issues](https://github.com/divengine/turbops/issues)) |

## The server list

| Message | Cause | Fix |
|---|---|---|
| "The inventory has a problem; nothing is shown until it is fixed:" and a list | `hosts.toml` breaks a rule | Fix each place named, then **Servers > Reload** ([[Configuration]]) |
| "Select a server in the list first." | No server selected | Select one in window 1 |
| "Fix the inventory file first, then Servers > Reload." | The inventory has a problem | As above |
| "file: changed since it was read; reload it and try again" | You edited it in an editor meanwhile | **Servers > Reload**, then edit again |

## The local console

| Symptom | Cause | Fix |
|---|---|---|
| Linux: the local console says "The program could not start: posix_spawn: setsid unavailable" | Turbops runs on a Python installed by uv (`uv tool install`, or a uv-managed Python), and TurboFrame 0.5.1 in Turbops 0.0.2 could not start programs there | Fixed in 0.0.3 (TurboFrame 0.5.3): update Turbops ([[Installation]]) |
| Linux: `yes \| head -1` (or any program writing to a closed pipe) prints "Broken pipe" | Programs in a local console started with SIGPIPE ignored, inherited from Python | Fixed in 0.0.3 (TurboFrame 0.5.3): the program ends quietly, as in any terminal. Update Turbops ([[Installation]]) |

## Host keys

| Message | Cause | Fix |
|---|---|---|
| "Unknown server key" | First connection to this host and port | Compare the fingerprint, then type `yes` ([[Host Key Verification]]) |
| STOP: changed, revoked, conflicting key | The server shows a key you did not trust | Find out why before anything else. If the server was reinstalled, remove the old key and trust the new one ([[Host Key Verification]]) |
| "Lines of known_hosts not used (N): ..." | Lines Turbops cannot read in a known_hosts file | Fix or remove the lines named (file and line number) |
| "Not yet": "... goes through ... Jump hosts come in a later version of Turbops." | The server has a `jump` setting, in 0.0.7 or earlier | Update to 0.0.8 or later ([[Jump Hosts]]), or connect from a host that reaches it ([[Practical Workflows]]) |
| "The jump host did not open the way on: ..." | The jump host refuses forwarding (`AllowTcpForwarding no`) or cannot reach the next hop | Allow forwarding on the jump host, or check that it reaches the server's address and port ([[Jump Hosts]]) |
| "...: its jump hosts are not all in the inventory." | A `jump` names a host that is missing or has problems | Fix `hosts.toml`, then Servers > Reload ([[Configuration]]) |
| "The server and Turbops share no key exchange or host key algorithm." | A very old or unusual SSH server | Update the server's OpenSSH |

## Connecting

| Message | Cause | Fix |
|---|---|---|
| "No answer within 15 seconds." | The server or a firewall does not answer | Check address, port and network; try `ssh -p PORT user@address` |
| "The server could not be reached (...)" | Name not found, connection refused, no route | Check the address and port; is SSH running there? |
| "No SSH agent is running, or Turbops cannot reach it." | No agent in Turbops's environment | Start the agent and Turbops from the same session (`SSH_AUTH_SOCK` set); on Windows, start the OpenSSH Authentication Agent service ([[SSH Authentication]]) |
| "The SSH agent does not hold the key chosen for this server." | The fingerprint in `agent:SHA256:...` is not loaded | `ssh-add` the key |
| "The SSH agent did not answer." | The agent is stuck or busy | Restart the agent |
| "The key file does not exist." | Wrong path | Edit the server (F4) and pick the file with Browse |
| "The passphrase is not the key's." | A typo | Try again; after three wrong passphrases Turbops stops asking |
| "The key file is not a private key Turbops can read." | A public key, or an unsupported format | Point at the private key (not `.pub`) |
| "The server refused the key for USER." | The key is not authorized for that user | Check the user, and that the public key is in that user's `~/.ssh/authorized_keys` on the server |
| "The server refused to open a shell." | The account has no shell, or the server forbids it | Check the account on the server |
| "The server showed another host key than the one just checked. Not connected." | The key changed between the check and the login | Connect again; if it repeats, treat it as a changed key |
| "Not yet": "... logs in with a keyring credential ..." | Turbops 0.0.7 or earlier does not read the keyring | Update to 0.0.8 or later ([[SSH Authentication]]) |
| "No system keyring is available here ..." (since 0.0.8) | No Secret Service runs (Linux), or none is reachable | Start GNOME Keyring or KWallet in your session, or use another credential |
| "The system keyring is locked, and was not unlocked." (since 0.0.8) | You dismissed the unlock prompt | Connect again and unlock it |
| "The system keyring did not answer within 60 seconds." (since 0.0.8) | The unlock prompt waited, or the keyring is stuck | Connect again; restart the keyring service if it repeats |
| "The system keyring holds no secret for service ... and name ..." (since 0.0.8) | Nothing stored under that name, or a typo | `keyring set SERVICE NAME`, or fix the entry in the server dialog |
| "The passphrase in the system keyring is not the key file's." (since 0.0.8) | The stored secret is wrong, or `key` points at another file | Store the right passphrase again |

## In a console

| Symptom | Cause | Fix |
|---|---|---|
| F10 or Alt+number do nothing | The console has the keyboard: every key goes to the server | **Ctrl+]** first |
| Typing does nothing in the console | The desktop has the keyboard | Click the console |
| "The connection was lost." | The network dropped, or the server closed it | Close the window, select the server, Enter. Use `tmux` on the server to keep work across drops |
| A paste asks for confirmation | It contains a line break and would run commands | Confirm only if you mean it |
| Copy does not reach the clipboard | Your terminal does not allow OSC 52 | Turn it on in your terminal's settings, or use tmux's own clipboard support |
| A full-screen program draws badly after a resize | It did not redraw | Most redraw with Ctrl+L |
| Inner Turbops: Ctrl+] goes to the outer one | The outermost Turbops keeps Ctrl+] | Use the mouse on the inner desktop ([[Nested Applications]]) |

## Still stuck

Open an [issue](https://github.com/divengine/turbops/issues) with your system, `turbops --version`, the exact
message and what you did. Never paste keys, passphrases, or your real host names and addresses if they are
private.
