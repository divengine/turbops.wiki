# SSH Authentication

Turbops logs in with keys: the keys of your SSH agent, or a private key file; from 0.0.8 also with a password, or with a secret from the system keyring.
It never stores a key, a passphrase or a password, and it reads nothing of your SSH setup but the credential you
chose for the server.

## The choices

| In the dialog | In the inventory | Logs in with |
|---|---|---|
| SSH agent | `credential = "agent:"` (the default) | Any key the running agent holds |
| (file only) | `credential = "agent:SHA256:..."` | Only the agent's key with that fingerprint, as `ssh-add -l` shows it |
| Key file | `credential = "file:~/.ssh/id_ed25519"` | That private key file |
| Password (coming in 0.0.8) | `credential = "password:"` | The server's password, asked each time you connect |
| Keyring (coming in 0.0.8) | `credential = "keyring:SERVICE/NAME"` | The server's password, read from the system keyring |
| Keyring and key file (coming in 0.0.8) | `credential = "keyring:SERVICE/NAME"` and `key = "PATH"` | That key file, its passphrase read from the system keyring |

## The SSH agent

The agent holds your unlocked keys, so you type a passphrase once per session, not once per connection.

**Linux**

```bash
eval "$(ssh-agent)"          # if your desktop session does not start one
ssh-add ~/.ssh/id_ed25519
ssh-add -l                   # the keys and their fingerprints
turbops
```

Start Turbops from a shell where `SSH_AUTH_SOCK` is set, or Turbops will say "No SSH agent is running, or
Turbops cannot reach it."

**Windows**: the **OpenSSH Authentication Agent** service (set it to start automatically in Services, then
`ssh-add` in PowerShell). Pageant is not supported: AsyncSSH reaches it only through pywin32, which the
Windows executable does not carry. With only Pageant running, use a key file instead.

To use one key of several, put its fingerprint in the inventory: `credential = "agent:SHA256:..."`, copied
from `ssh-add -l`. The agent has 10 seconds to answer. Turbops lets it go once logged in, and never forwards it
to the server.

## A key file

Choose **Key file** in the server dialog and give the private key's path, or pick it with **Browse**. Only the
path is saved. `~` works in paths.

If the key has a passphrase, Turbops asks for it when you connect:

![The passphrase dialog](images/passphrase.png)

- It is hidden as you type, used to read the key, and not kept. The line is emptied whether you accept or
  cancel.
- A wrong passphrase is asked again, three times at most.
- It is asked each time you connect. For fewer questions, load the key in the agent instead.

The key formats are those AsyncSSH reads, among them OpenSSH's own (`-----BEGIN OPENSSH PRIVATE KEY-----`,
including passphrase-protected Ed25519 keys) and PEM.

## A password (coming in 0.0.8)

Keys are safer, but a lab or local server may only have a user and password. Choose **Password** in the server
dialog, or write `credential = "password:"` in the inventory: nothing goes after the colon, so the password is
never in the file.

- It is asked each time you connect, hidden, used for that one login and not kept.
- It is sent only after the server showed the host key you trust ([[Host Key Verification]]): a server with
  another key never gets it.
- Both password and keyboard-interactive logins work, as most servers ask for passwords one of the two ways.
- Behind [[Jump Hosts]], each hop with a password asks for its own.

## The system keyring (coming in 0.0.8)

To log in without typing, keep the password, or a key file's passphrase, in your system's keyring: on Linux the
Secret Service (GNOME Keyring, KWallet), on Windows the Credential Manager. Turbops reads it and never writes
it, so you store the secret yourself, under a service and a name of your choice. With the `keyring` command
(from the Python package of that name), or your system's own tool:

```text
keyring set turbops lab-root        # asks the secret, hidden
```

Then choose **Keyring** in the server dialog and write `turbops/lab-root` as the entry, or in the inventory:

```toml
[hosts.lab]
address = "192.168.1.20"
user = "root"
credential = "keyring:turbops/lab-root"     # the password

[hosts.app]
address = "app.example.test"
user = "deploy"
credential = "keyring:turbops/deploy-key"
key = "~/.ssh/deploy_ed25519"               # the keyring holds this key file's passphrase
```

In the dialog, a key file next to **Keyring** means the keyring holds that file's passphrase.

- The secret is read when you connect, used for that one login and dropped. It never appears in a message or
  in the audit record.
- The keyring may ask you to unlock it first; it has 60 seconds to answer.
- A password from the keyring, like a typed one, is sent only after the host key checked out.
- When there is no keyring, it is locked, it holds nothing under that name, or the passphrase is not the key
  file's, the connection is refused, saying which ([[Troubleshooting]]).
- It works on each hop behind [[Jump Hosts]], in the [[Health Panel]], for [[Tunnels]] and in
  `turbops hosts check` ([[Command Line]]).

## What Turbops sends, and what it does not

- Only the keys you chose are offered. Default key files (`~/.ssh/id_*`) are not tried on their own.
- A password only for a server whose credential is `password:` or a `keyring:` password, and only once its host key
  checked out.
- `~/.ssh/config` is not read: user, port and key come from the inventory.
- No agent forwarding, so a server cannot use your agent.
- Logging in has 15 seconds, and opening the shell another 15.

## A new server: setting up the key

On your machine, if you have no key yet:

```bash
ssh-keygen -t ed25519 -C "you@laptop"
```

Then put the public key on the server, with your usual means (`ssh-copy-id`, your provider's panel, or
`~/.ssh/authorized_keys` by hand). Turbops does not copy keys to servers.

## When the server refuses

"The server refused the password for admin." means the user or the password is wrong, or the server does
not allow password logins (`PasswordAuthentication no` in its `sshd_config`).

"The server refused the key for admin." means the server did not accept any key offered for that user. Check
the user in the dialog, that the public key is in that user's `~/.ssh/authorized_keys` on the server, and,
with the agent, that `ssh-add -l` lists the key. More in [[Troubleshooting]].
