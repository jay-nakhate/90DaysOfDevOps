# Day 05 — Linux Troubleshooting Runbook (Ubuntu EC2)

Instead of jumping straight to restarting services when something breaks, today's lab focused on **collecting evidence layer by layer** on an Ubuntu EC2 instance and verifying the actual service response.

---

## Troubleshooting Flow

```text
Resources (CPU/RAM) → Storage (Disk/Logs) → Network & Ports → Services → Logs → Endpoint Check
```

---

## Lab Checks & Real Outputs

### 1. Memory & Load Snapshot

```bash
uptime
uname -a
top
free -h
```

**Observed on my EC2 instance (`free -h`):**
- Total RAM: `908Mi` | Used: `316Mi` | Buff/Cache: `282Mi` | **Available: `591Mi`**
- Swap: `0B`
- *What to check:* Always look at the `available` column rather than `free`—Linux uses spare RAM for disk caching and releases it when apps need it.

---

### 2. Disk Space & Log Directory Size

```bash
df -h
lsblk
sudo du -sh /var/log
```

**Observed on my EC2 instance:**
- Root volume (`/dev/root`): `6.7G` total, `2.3G` used, `4.4G` available (**`34%`** used)
- `/var/log`: **`18M`**
- *Why this matters:* A full disk (`100%` use) or bloated `/var/log` silently breaks writes, databases, and service restarts.

---

### 3. Network Interfaces & Listening Ports

```bash
ip addr
sudo ss -tulnp
ping -c 4 8.8.8.8
```

**Observed on my EC2 instance (`ss -tulnp`):**
- Port `22` (SSH) listening on `0.0.0.0:22` and `[::]:22`
- Port `80` (HTTP) listening on `0.0.0.0:80` and `[::]:80`
- *Tip:* Run `sudo ss -tulnp` (with `sudo`) so the `Process` column fills in exact owners like `nginx` and `sshd`.

---

### 4. Service Status & Logs

```bash
systemctl status nginx
journalctl -u nginx -n 20 --no-pager
dmesg | tail -n 20
```

- `systemctl status` confirms whether a unit is `active (running)` vs `failed` or `inactive`.
- `journalctl -u <service>` filters logs for one specific service to spot config or startup errors cleanly.
- `dmesg` catches kernel-level events such as out-of-memory (OOM) kills or disk I/O errors.

---

### 5. Endpoint Verification (`curl`)

```bash
curl -I http://localhost
```

**Observed on my EC2 instance:**
```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/html
Content-Length: 615
```

- Confirming `HTTP/1.1 200 OK` verifies the app isn't just "running"—it's actively answering HTTP requests.

---

## Quick Reference Summary

| Layer | Commands | Question it answers |
|---|---|---|
| System | `uptime`, `uname -a` | Is load unusually high? Which kernel/OS is running? |
| CPU & RAM | `top`, `free -h` | Is a process pegging CPU or exhausting memory? |
| Storage | `df -h`, `lsblk`, `sudo du -sh /var/log` | Is any partition or log directory nearly full? |
| Network | `ip addr`, `sudo ss -tulnp`, `ping` | Is the host reachable and listening on the right port? |
| Services | `systemctl status <service>` | Is the daemon active, stopped, or failed? |
| Logs | `journalctl -u <service>`, `dmesg` | What exact error happened before/during failure? |
| Response | `curl -I http://localhost` | Is the service genuinely returning a valid response? |

---

## Key Takeaway

> **Gather evidence first, fix second.** Checking each layer in order turns troubleshooting from guesswork into a repeatable process.

#90DaysOfDevOps : Day 05 