# Day 07 — Linux File System Hierarchy & Scenario Troubleshooting

Hands-on lab notes covering where core Linux files live and applying that layout to common troubleshooting scenarios on an Ubuntu EC2 instance.

---

## Part 1 — Directory Hierarchy (FHS)

| Directory | Purpose | Examples | When I use it |
|---|---|---|---|
| `/` | Root of the entire filesystem | `/etc`, `/home`, `/var` | Starting absolute paths |
| `/home` | Standard user directories | `/home/ubuntu` | User scripts and personal files |
| `/root` | Admin (`root`) home directory | `.bashrc`, `.ssh` | Root-only configurations |
| `/etc` | System & service configs | `hostname`, `hosts`, `nginx/` | Checking or updating settings |
| `/var/log` | System, kernel & app logs | `syslog`, `kern.log`, `journal/` | Tracing errors and boot events |
| `/tmp` | Temporary scratch files | Build/runtime temp data | Short-lived files (cleared on reboot) |
| `/bin` | Essential OS binaries | `ls`, `cp`, `mv`, `bash` | Core commands required at boot |
| `/usr/bin` | User-level CLI binaries | `git`, `vim`, `python3` | Checking installed tools |
| `/opt` | Optional / third-party software | Custom apps | Manually installed packages |

### Quick Lab Tasks

```bash
sudo du -sh /var/log/* 2>/dev/null | sort -h | tail -5
cat /etc/hostname
ls -la ~
```

**Observed on my EC2 instance (`ip-172-31-17-88`):**
```text
# Top 5 largest log items
52K     /var/log/dmesg.0
124K    /var/log/kern.log
280K    /var/log/cloud-init.log
316K    /var/log/syslog
17M     /var/log/journal

# /etc/hostname
ip-172-31-17-88
```

`ls -la ~` confirmed regular files (`practice.txt`) alongside hidden dotfiles (`.bashrc`, `.bash_history`, `.profile`, `.ssh`, `.cache`).

---

## Part 2 — Scenario-Based Troubleshooting

### 1. Service Status & Startup Check (`nginx`)

```bash
systemctl status nginx --no-pager | head -10
systemctl is-enabled nginx
```

- Confirmed `nginx.service` is **`active (running)`** (`Main PID: 668`, `Memory: 4.6M`).
- `is-enabled` returned **`enabled`**, confirming it starts automatically on reboot.

### 2. Service Logs (`journalctl`)

```bash
journalctl -u nginx -n 10 --no-pager
```

- Reviewed clean `Starting` / `Started` / `Stopped` entries across two boots (`Dec 28` and `Dec 29`) with no startup errors.
- Add `-f` (e.g., `journalctl -u nginx -f`) when you need to follow live log lines during a restart or test.

### 3. High CPU / Process Inspection

```bash
ps aux --sort=-%cpu | head -6
```

- Sorting by `-%cpu` puts the heaviest CPU consumers right at the top instead of scrolling through every active process.
- Pair with `top` or `htop` for a live view, and `pgrep <name>` / `kill -15 <PID>` if a stuck process needs to be stopped gracefully.

### 4. Script Permission Fix (`backup.sh`)

```bash
echo '#!/bin/bash' > backup.sh && echo 'echo "Backup check OK"' >> backup.sh
ls -l backup.sh
chmod +x backup.sh
./backup.sh
```

**Observed output:**
```text
-rw-rw-r-- 1 ubuntu ubuntu 35 Dec 29 14:59 backup.sh
Backup check OK
```

- Verified the file started without execute (`x`) permission, updated mode with `chmod +x`, and confirmed `./backup.sh` ran cleanly.

---

## Key Takeaway

Knowing **where** configs, logs, and binaries live turns debugging into a predictable sequence:

```text
Check → Understand → Fix → Verify
```

*Day 07/90 — Linux Fundamentals*