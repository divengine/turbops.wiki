# Saved Commands

**Coming in 0.0.8.** Commands you run often on your servers, declared once in `hosts.toml` and run from the
desktop, run apart or typed in the server's console, each one after the question its effect asks for, each one
in the audit record.

## Declaring them

In `hosts.toml`, a `[commands.ID]` table per command:

```toml
[commands.restart-nginx]
argv = ["systemctl", "restart", "nginx"]
effect = "change"
groups = ["web"]
timeout = 30
description = "Restart nginx"

[commands.disk-usage]
argv = ["df", "-h", "/srv/my data"]
effect = "read"
hosts = ["web1", "db1"]

[commands.clear-cache]
argv = ["rm", "-rf", "/srv/app/cache"]
effect = "destroy"
hosts = ["web1"]
```

| Key | Meaning |
|---|---|
| `argv` | Required. The command as a list of words |
| `effect` | Required. `read`, `change` or `destroy`: what it does to the server |
| `hosts`, `groups` | The servers it is offered for, by host id and by group id |
| `timeout` | Seconds it has to end, 1 to 3600; 60 when not set |
| `description` | Shown in the list |

**A list of words, not a line.** `["df", "-h", "/srv/my data"]` runs `df -h '/srv/my data'`: Turbops quotes each
word for the server's shell, once, so a space, a quote, a `$` or a `;` stays inside its word. For a pipe or a
redirection, run a shell on purpose:

```toml
argv = ["sh", "-c", "journalctl -p err -n 200 | tail -n 50"]
```

**The effect is yours to declare.** Turbops cannot tell what a command does; give it the strongest effect it
has.

**No secrets.** The words are in the file in plain text: never put a password or a token in them.

Reload the inventory (Servers > Reload) after editing it by hand. When the server dialog renames or removes a
server, the commands that name it follow it.

## Running one

Select a server in the list, or bring up its console, then **Servers > Saved commands**. The list shows the
commands offered for that server; below it, the one under the cursor exactly as the server will run it, with
its effect and time limit. **Run** asks first:

| Effect | Before it runs |
|---|---|
| `read` | Nothing |
| `change` | Yes or No, naming the command and the server; Enter says No |
| `destroy` | Type the server's id; anything else does not run it |

It runs without a terminal and with no input, in a window of its own, *Run: ID on SERVER*. It uses the
connection of the server's open console, or logs in on its own (host key, credential and [[Jump Hosts]] as for a
console) and logs out when it ends. The window shows the result and the output, as plain text: terminal colours
and other control sequences are dropped.

## Typing one in the console

**Type in console**, next to Run, types the command in the server's open console and **does not press Enter**.
You see the line at the prompt, and run it with Enter, change it first, or clear it. It asks the same question
as Run, since your Enter will run it. Open the server's console first (Enter in the server list); without one,
nothing is typed.

Turbops cannot tell what is in the console at that moment: the shell's prompt, or an editor, a pager or a
command still running. Without Enter, whatever the line lands in, nothing runs until you press it.

## Results

| You see | Means |
|---|---|
| Done: exit status 0. | It ended well |
| Failed: exit status N, or ended by a signal | It ended, and said it failed |
| Not run: the server refused to run a command. | It never started |
| Unknown: ... | Turbops did not see it end: no end within its time limit, the connection lost, or its window closed while it ran. It may have run to the end, or done part of its work |

**Unknown means unknown.** Turbops never calls such a command failed or done, and never runs it again by itself.
Look at the server before running it again. Exit and Servers > Close all connections tell you first when
commands are still running.

## What is recorded

Each run is in the audit record (`turbops.db`): the server, the command's id, its declared effect and its
result, with the exit status, the signal or the seconds. A command typed in a console is recorded as typed, never
as run: what happens after your Enter is not recorded. **Never the command's words or its output.** A
`change` or a `destroy` whose record cannot be written is not run, and not typed.

## Not yet

- The command line lists a server's saved commands (`turbops hosts show`, [[Command Line]]) but does not run them.
- No questions for arguments when it runs, and no running on several servers at once.
