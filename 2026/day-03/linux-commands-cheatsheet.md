# Day 03 — Everyday Linux CLI Reference

Personal notes from practicing the Linux commands that come up most often when navigating servers, reading logs, and debugging issues. Grouped by task so it's easier to scan when I actually need a command.

---

## Navigation & File Handling

| Command | What it does | Quick note |
|---|---|---|
| `pwd` | Prints the current working directory | Handy when jumping across deep paths |
| `ls -la` | Lists all files including hidden ones | Shows permissions, owner, and size |
| `mkdir -p app/logs` | Creates a directory (and parents if needed) | Avoids errors if parent dirs don't exist |
| `find /var/log -name "*.log"` | Searches for files by name | Swap `-name` for `-iname` to ignore case |
| `rm -rf <target>` | Deletes a directory and everything inside | Double-check the path before hitting Enter |

---

## Permissions & Ownership

| Command | What it does | Quick note |
|---|---|---|
| `chmod 755 deploy.sh` | Sets `rwx` for owner, `r-x` for group/others | Use `chmod +x` when you just need execute |
| `chown appuser:appgroup config.yaml` | Updates file owner and group | Often needed after uploading files via `sudo` |

---

## Disk, Memory & System Health

| Command | What it does | Quick note |
|---|---|---|
| `df -h` | Shows mounted filesystem disk usage | `-h` keeps sizes readable (GB/MB) |
| `du -sh *` | Prints total size of each item in current dir | Useful for tracking down what filled a disk |
| `free -m` | Displays RAM and swap usage in MB | Check the `available` column, not just `free` |
| `uptime` | Shows how long the box has been up + load average | Three numbers = 1m, 5m, 15m load |
| `hostnamectl` | Prints hostname and basic OS metadata | Quick sanity check on which host you're on |
| `top` | Live view of CPU, memory, and processes | Press `q` to quit, `M` to sort by memory |
| `htop` | Interactive, color-coded version of `top` | Easier to scroll, search, and kill processes |

---

## Processes & Background Jobs

| Command | What it does | Quick note |
|---|---|---|
| `ps -ef` | Lists all running processes with PIDs and parents | Pipe into `grep` to find a specific app |
| `kill <PID>` | Sends a graceful stop signal (`SIGTERM`) | Always try this before forcing a kill |
| `kill -9 <PID>` | Force-terminates an unresponsive process (`SIGKILL`) | Last resort when regular `kill` hangs |
| `pkill <name>` | Stops processes matching a name | Saves looking up the PID first |
| `jobs` | Lists background or stopped jobs in current shell | Shows job IDs like `[1]`, `[2]` |
| `bg` | Resumes a paused job in the background | Usually paired after pressing `Ctrl + Z` |
| `fg` | Brings a background job back to the foreground | Useful to inspect interactive output |

---

## Services & Log Inspection

| Command | What it does | Quick note |
|---|---|---|
| `systemctl status nginx` | Checks if a service is active and shows recent logs | Look for `active (running)` vs `failed` |
| `systemctl restart nginx` | Stops and starts a service | Needed after editing service config files |
| `tail -f /var/log/messages` | Streams new log lines as they arrive | Press `Ctrl + C` to exit |
| `grep -i "error" app.log` | Filters matching lines from a file | Add `-n` to include line numbers |

---

## Network Checks

| Command | What it does | Quick note |
|---|---|---|
| `ip addr show` | Displays network interfaces and IP addresses | Replaces older `ifconfig` on modern distros |
| `ping -c 4 google.com` | Tests basic reachability and latency | `-c 4` stops automatically after 4 packets |
| `traceroute google.com` | Maps each hop packets take to a destination | Helps spot where a connection drops |
| `curl -I https://example.com` | Fetches HTTP response headers only | Fast way to verify status codes (200/404/502) |
| `wget <url>` | Downloads a file directly from the terminal | Useful on headless servers with no browser |
| `netstat -tulnp` | Lists listening TCP/UDP ports and process IDs | Confirms whether an app bound to the right port |

---

## Remote Access & File Transfers

| Command | What it does | Quick note |
|---|---|---|
| `ssh ubuntu@<server-ip>` | Opens an encrypted shell on a remote host | Standard way to manage cloud VMs |
| `scp backup.tar.gz ubuntu@<server-ip>:/tmp/` | Copies files securely over SSH | Works both local-to-remote and remote-to-local |

---

## Automation & History

| Command | What it does | Quick note |
|---|---|---|
| `crontab -e` | Opens the user's scheduled jobs table | Verify schedules carefully before saving |
| `history` | Prints previously run commands in your shell | Saves retyping long one-liners |

---

## Quick Debugging Flow

When something feels off on a Linux box, this is the rough order I've started following:

1. Check overall load and memory (`uptime`, `free -m`, `top`).
2. Verify disk isn't full (`df -h`, then `du -sh *` if needed).
3. Check the service and its logs (`systemctl status`, `tail -f`, `grep`).
4. Confirm ports and connectivity (`netstat -tulnp`, `curl -I`, `ping`).

*90DaysOfDevOps — Day 03*