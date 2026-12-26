# Health Panel

> Since Turbops 0.0.7.

A server's state at a glance: load, memory, disks, failed systemd units, the last errors in the journal,
containers, and when certificates end. Turbops reads it over SSH with standard commands; nothing is installed on
the server and nothing changes there.

## Opening it

**Servers > Health** opens a window for the server selected in the list, or for the one whose console is on top.
There is one window per server: asked again, the open one comes up.

```
 Health: web1
 ops@web1.example.test: needs attention. Read at 14:02:10, on demand.
   Load: 0.42 0.51 0.48 on 4 CPUs
   Memory: 2.1 GiB available of 3.8 GiB (55%)
       swap: 12 MiB used of 1 GiB
!! Disks: 2 file systems
!!     /: 96% used, 1.6 GiB free of 39.2 GiB
       /srv: 40% used, 59 GiB free of 98.3 GiB
   Failed units: none
!  Errors in the journal (last 20, this boot): 2 shown
!      2026-12-24T09:12:01+0000 web1 kernel: EXT4-fs warning (device sda1)
!      2026-12-24T10:40:22+0000 web1 sshd[812]: error: kex_exchange_identification
   Containers: docker: 1 of 1 running
       web: Up 3 days (healthy) (nginx:1.27)
   Certificates: 1 looked at
       443: ends on 2027-03-01, in 67 days
 [ Refresh ]  [ Every: on demand ]
```

- `!` is worth a look, `!!` needs attention. The marks read the same without colour.
- **Refresh** reads it again.
- **Every** changes how often it reads by itself: on demand, every 30 seconds, every minute, every 5 minutes.

## Which connection it uses

- **With the server's console open**, the panel reads on that console's connection. Closing the console leaves
  the connection open until the panel closes too.
- **Without a console**, the panel connects on its own, with no shell, after the same host key check and login
  as a console ([[Host Key Verification]], [[SSH Authentication]]). That connection closes with the window.

When the connection ends, the panel says so and reads no more: close it and open it again. Exit closes them all.

## What it reads

| Section | Command | Worth a look | Needs attention |
|---|---|---|---|
| Load | `cat /proc/loadavg`, `nproc` | Last minute above the CPUs | |
| Memory | `cat /proc/meminfo` | Less than 10% available | Less than 5% |
| Disks | `df -P -k` (without tmpfs and similar) | 90% used | 95% |
| Failed units | `systemctl list-units --state=failed` | | Any |
| Errors in the journal | `journalctl -b -p err -n 20` | Any | |
| Containers | `docker ps -a`, or `podman` without docker | Exited with a status other than 0 | Unhealthy, restarting |
| Certificates | `openssl s_client` on the server | Ending within 21 days, or not read | Expired |

Each command runs without a terminal, with no sudo, in the C language, within 15 seconds.

## When a command cannot answer

| Shown | When |
|---|---|
| not available | The server lacks the command: no systemd, no docker and no podman, no openssl |
| not permitted | The user may not run it or see it all: the journal without the `adm` or `systemd-journal` group, docker without the `docker` group |
| could not be read | It failed in another way |
| no answer in time | It took more than 15 seconds |
| nothing declared | Certificates, when the host lists none |

None of these is an error: the rest of the panel is read all the same. To see the whole journal, add the user
to `adm` (Debian, Ubuntu) or `systemd-journal`; for Docker, to `docker`. Rootless podman lists only the user's
own containers.

## Certificates

List the TLS services to look at under the host, in the inventory ([[Configuration]]):

```toml
[hosts.web1]
address = "web1.example.test"
user = "ops"
tls = [443, "mail.example.test:993"]
```

- A port alone is the server's own: openssl asks for it on `localhost`, with the host's address as the name, so a
  server with several sites answers for that one.
- `HOST:PORT` is asked as the server reaches it, with that name.
- At most 16 per host. Certificate files are not read: they usually need root.

## What is kept

Nothing. What the commands print is shown and then dropped: no file, no log, no audit record. The panel only
reads, so its readings add nothing to the audit record. Since 0.0.8, a connection the panel opens on its own is
recorded like any other connection (when, which server, closed or lost), never what it read. Text from the server is cleaned of control characters before it
is shown.

Restarting a service and other actions from the panel are not there yet ([[Roadmap]]).
