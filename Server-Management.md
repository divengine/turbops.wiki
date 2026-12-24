# Server Management

Your servers live in one file, the inventory (`hosts.toml` in Turbops's folder). The **Servers** window shows
them, one a line: name, `user@address:port` and description, sorted by name. Its title shows which file it
reads.

![The server list](images/desktop.png)

## In the desktop

| To | Do |
|---|---|
| Add a server | **Insert**, or **Servers > Add** |
| Edit the selected server | **F4**, or **Servers > Edit** |
| Remove the selected server | **Delete**, or **Servers > Remove**, then confirm |
| Connect to it | **Enter**, or **Servers > Connect** |
| Check its host key without logging in | **Servers > Check host key** |
| Bring the list back, if you closed it | **Servers > List** |
| Read the file again after editing it by hand | **Servers > Reload** |

![The Servers menu](images/menu.png)

## The server dialog

| Field | What to put | Notes |
|---|---|---|
| Name | `web-01`, `db.primary`, `files_old` | `a-z`, `0-9`, `.`, `_`, `-`; starts with a letter or digit; 64 at most |
| Address | `web-01.example.com`, `203.0.113.10`, `2001:db8::10` | A host name or IP address; no user, no port |
| Port | `22` | 1 to 65535 |
| User | `admin` | The remote account |
| Authentication | SSH agent, or Key file | See [[SSH Authentication]] |
| Key file | `~/.ssh/id_ed25519` | Only the path is saved, never the key. **Browse** starts in `~/.ssh`; in it, Backspace goes up a folder and Ctrl+H shows hidden files |
| Description | `PostgreSQL primary` | Free text, shown in the list. Never a secret |

![The server dialog](images/add-server.png)

**OK** checks everything before anything is written. If a value is wrong, the dialog stays open with what you
typed, and says what to fix. Renaming a server keeps its groups, profile and place in the file.

## How the file is saved

- **Checked whole first.** The new file must pass every rule of the inventory, or nothing is written.
- **Never over someone else's change.** If the file changed on disk since Turbops read it (you edited it in an
  editor meanwhile), nothing is written: **Servers > Reload**, then try again.
- **Written at once.** A new file replaces the old one in one step; the previous one is kept as
  `hosts.toml.bak`.
- **Comments are not kept.** The file is written in one plain layout. Values, groups, profiles, jump settings
  and the order of servers are kept.
- **Inherited values stay inherited.** A user, port or credential a server takes from a profile is not written
  on the server unless you change it in the dialog.

## Organizing many servers

The list is sorted by name, so names that start the same way stay together:

```text
db-01            admin@db-01.example.com:22          PostgreSQL primary
db-02            admin@db-02.example.com:22          PostgreSQL replica
office-files     ops@files.example.net:2222          File server
web-01           deploy@web-01.example.com:22        Public web server
web-02           deploy@web-02.example.com:22        Public web server
```

Settings many servers share go in **profiles** and **groups** in the file: a profile for the office's user and
key, a group of web servers that uses it. The dialog edits one server; profiles and groups are edited in the
file ([[Configuration]]). The list does not show groups yet.

## Editing by hand

The inventory is plain TOML; you can keep it in Git, copy it between machines or generate it. After editing it,
**Servers > Reload**. If Turbops cannot accept the file, the list says where the problem is, by place and
setting (such as `hosts.web1.port: must be a whole number from 1 to 65535`), never by value, and shows no
server until it is fixed. The format is in [[Configuration]].

Never put a password, passphrase or private key in the inventory. Turbops refuses the secrets it can
recognise, but it cannot recognise a password written in a description.
