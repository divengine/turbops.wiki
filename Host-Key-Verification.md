# Host Key Verification

Before logging in anywhere, Turbops makes sure the server is the one you trust. Every server has a host key;
the first time you meet it you check it, and from then on Turbops connects only when the server shows that
same key.

## Where trusted keys come from

| File | Turbops |
|---|---|
| `~/.ssh/known_hosts` (Windows: `%USERPROFILE%\.ssh\known_hosts`) | Reads it, never writes it |
| `known_hosts` in Turbops's folder | Reads it, and adds the keys you trust in Turbops |

So the servers you already reach with `ssh` connect at once, and what you trust in Turbops does not change
your other SSH tools. Both files are read every time.

## What happens when you connect

Turbops asks the server for its key (without logging in) and compares it with both files:

| The key is | When | Turbops |
|---|---|---|
| Correct | Trusted for this host and port | Connects; the status line shows the fingerprint |
| Unknown | Nothing is known about this host and port | Asks you |
| Changed | The host is known with other keys | Blocks |
| Revoked | In a `@revoked` line, for any host | Blocks |
| Conflicting | The files trust it and another key of the same type for this host | Blocks |
| Unsupported | A `@cert-authority` line names this host | Blocks: certificates are not checked yet |

Then, at login, the connection accepts only the key just checked: if the server shows another one in between,
Turbops stops before logging in.

## Trusting a new key

![The unknown key dialog](images/host-key.png)

The dialog shows the server, the key's type and its SHA-256 fingerprint. Compare it with a fingerprint you got
another way, for example on the server's console or from whoever runs it:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Only typing `yes` trusts it. Anything else, or Cancel, saves nothing. When you accept:

1. The files are read again; if the key is no longer unknown, nothing is saved.
2. The trust is recorded in Turbops's audit table (`turbops.db`): who, when, the host and the fingerprint. If
   that cannot be written, the key is not trusted.
3. The key is added to Turbops's own `known_hosts`.

**Servers > Check host key** does the same without logging in: useful to trust a server before its first
login, or to see that a key still matches.

## When a connection is blocked

A **STOP** dialog says why. Do not work around it before you know the reason: a changed key is what a
man-in-the-middle looks like, and also what a reinstalled server looks like.

If you know the server was reinstalled or its key was rotated:

1. Get the new fingerprint another way, as above.
2. Remove the old key: from Turbops's own `known_hosts` with an editor (one line per key), and from
   `~/.ssh/known_hosts` with `ssh-keygen -R web-01.example.com` (or `-R "[files.example.net]:2222"` for
   another port).
3. Connect again: the key is now unknown, and Turbops asks.

## How lines are matched

As OpenSSH does: names separated by commas, `*` and `?` patterns, `!` to exclude, `[host]:port` for a port other
than 22, and hashed names (`|1|...`); names are compared without regard to case. A line Turbops cannot read is
not used, and is reported with its file and line number (never its text) in the question and the STOP dialogs.

## Not yet

- Host certificates (`@cert-authority`) are not checked: such a server is blocked.
- Servers behind a jump host are not checked or connected in 0.0.7. From 0.0.8 their keys are checked through the
  jump host, the same way ([[Jump Hosts]]).
