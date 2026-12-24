# Day 04 — Linux Processes, Services & Log Troubleshooting

Hands-on lab notes covering how to inspect running processes, manage `systemd` services, read logs without guessing, and trace a service issue from symptom to fix.

---

## Quick Command Summary

| Area | Command | What I look for |
|---|---|---|
| Processes | `ps aux \| head -n 15` | Process owner (`USER`), `PID`, `%CPU`, `%MEM`, and command |
| Processes | `pgrep -a ssh` | Fast PID lookup without scrolling through all processes |
| Processes | `top` | Real-time load average, CPU spikes, and memory pressure |
| Services | `systemctl list-units --type=service --state=running` | Confirming which services are currently active |
| Services | `systemctl status ssh` | `active (running)` vs `inactive`/`failed` plus recent log hints |
| Logs | `journalctl -u ssh -n 20` | Startup events, auth messages, and failure reasons |
| Logs | `tail -n 10 /var/log/syslog` | Most recent system-wide warnings or errors |
| Ports | `ss -lntp` | Confirming the service is actually bound to its expected port |

---

## Lab Notes

### 1. Inspecting Active Processes

```bash
ps aux | head -n 15
pgrep -a ssh
top
```

- `ps aux` gives a static snapshot of every process on the system. Piping into `head` keeps the terminal readable while checking top entries.
- `pgrep -a ssh` is much cleaner when you already know the process name and just want its PID.
- `top` updates live (press `q` to exit, `M` to sort by memory, `P` to sort by CPU).

### 2. Checking & Managing Services (`systemd`)

```bash
systemctl list-units --type=service --state=running
systemctl status ssh
```

- `list-units` shows all active services at a glance.
- `status` confirms whether the daemon is loaded, enabled on boot, and actively running (along with its Main PID and memory footprint).

> **Note:** On Ubuntu/Debian the unit is usually named `ssh`; on RHEL/CentOS/Fedora it's `sshd`.

### 3. Reading Logs

```bash
journalctl -u ssh -n 20 --no-pager
tail -n 10 /var/log/syslog
```

- `journalctl -u <service>` filters logs specifically for one `systemd` unit, which cuts out unrelated noise.
- `tail -n 10` (or `tail -f` for live streaming) gives a quick view of recent system events.

---

## Troubleshooting Runbook — SSH Service Check

| Field | Details |
|---|---|
| **Symptom** | Remote connection check fails / verifying SSH availability on the host |
| **Goal** | Confirm the process is running, clean in logs, and listening on port `22` |

### Investigation Steps

```bash
# 1. Check current service state
systemctl status ssh

# 2. Check recent logs for errors or unexpected stops
journalctl -u ssh -n 15 --no-pager

# 3. Verify the port is open and listening
ss -lntp | grep ':22'

# 4. Restart only if the service is stopped or config was updated
sudo systemctl restart ssh

# 5. Confirm recovery cleanly
systemctl is-active ssh
```

### Verification Result

- `systemctl is-active ssh` returned `active`.
- `journalctl -u ssh` showed the daemon started cleanly with no binding errors.
- `ss -lntp` confirmed SSH is listening on port `22`.

---

## Key Takeaways

- **Check before changing:** Always inspect status, logs, and listening ports before restarting or editing configs.
- **Process vs. Port:** A running process doesn't automatically mean traffic can reach it—checking `ss -lntp` separates a crashed app from a port or firewall issue.
- **Use `-n` and `--no-pager` with logs:** Keeps debugging fast and focused on the latest events.
- **Build small runbooks:** Logging *symptom → command output → fix* makes repeat issues way faster to solve later.

*#90DaysOfDevOps : Day 04*