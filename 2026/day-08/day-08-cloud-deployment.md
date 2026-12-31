# Day 08: Cloud Server Setup with AWS EC2, Docker & Nginx

## Lab Summary

Provisioned a fresh Ubuntu EC2 instance (`devops-nginx-docker`, `t3.micro`, `eu-west-1a`) to practice package management, `systemd` service verification, deploying a custom HTML webpage via Nginx over HTTP (port `80`), inspecting access logs, and managing file ownership.

| Item | Value |
| ----- | ----- |
| Instance Name | `devops-nginx-docker` |
| Instance ID | `i-0a7850221b8620663` |
| Instance Type | `t3.micro` |
| Region / AZ | Europe (Ireland) — `eu-west-1a` |
| Status Checks | `3/3 checks passed` |
| Private Hostname | `ip-172-31-24-110` |
| Docker Version | `29.1.3-0ubuntu4.1` (`active`, `enabled`, PID `2792`) |
| Nginx Version | `1.28.3-2ubuntu1.16` (`active`, `enabled`, PID `3745`) |
| Custom Webpage | `/var/www/html/index.html` (served over HTTP port `80`) |

## Step-by-Step Commands

### 1. Update Packages & Install Services Separately

```bash
sudo apt update
sudo apt install docker.io -y
sudo apt install nginx -y
```

### 2. Verify Docker and Nginx Services

```bash
systemctl is-active docker && systemctl is-enabled docker
systemctl status docker --no-pager | head -8

systemctl is-active nginx && systemctl is-enabled nginx
systemctl status nginx --no-pager | head -8
```

### 3. Deploy Custom HTML Webpage on Nginx

```bash
sudo cp /var/www/html/index.nginx-debian.html /var/www/html/index.nginx-debian.html.bak
# Write custom dark-mode status page to /var/www/html/index.html
sudo nginx -t && sudo systemctl reload nginx
curl -sI http://localhost | head -1
```

### 4. Inspect Access Logs & Update Ownership

```bash
tail -n 10 /var/log/nginx/access.log
sudo cp /var/log/nginx/access.log ~/access.log
sudo chown ubuntu:ubuntu ~/access.log
ls -l ~/access.log
```

## Real Outputs Captured

### Service Verification

* **Docker**: `active` and `enabled` (`docker.service`, `Main PID: 2792 (dockerd)`, `Tasks: 9`)
* **Nginx**: `active (running)` and `enabled` (`nginx.service`, `Main PID: 3745 (nginx)`, `Memory: 3.5M (peak: 7.6M)`)

### Custom Webpage Verification

* Replaced the default Nginx welcome page with a custom dark-mode status page (`Day 08 — Cloud Server Live`) displaying the instance name, region, Nginx version, and Docker version.
* Confirmed live over HTTP (port `80`) from a web browser after allowing HTTP inbound traffic on the EC2 Security Group.

### Log Handling & Ownership

* Live `/var/log/nginx/access.log` entries captured standard `200 OK` requests alongside automated scanner probes (`Infrawatch/1.0`) returning `404` on paths such as `/favicon.ico`, `/mcp`, `/api/mcp`, and `/sse`.
* Copied log verified in `/home/ubuntu/access.log`:

```text
-rw-r----- 1 ubuntu ubuntu 1353 Dec 30 16:57 /home/ubuntu/access.log
```

### Transferring Logs to Local Machine (Reference)

Run from a local terminal when pulling the copied log over SSH:

```bash
scp -i <your-key>.pem ubuntu@<EC2_PUBLIC_IP>:~/access.log .
```

## Issues Hit & Fixes

* **`Failed to start nginx.service: Unit nginx.service not found.`** — Encountered on the fresh instance (`ip-172-31-24-110`) before Nginx was installed. Fixed by running `sudo apt install nginx -y` first, then enabling and starting the service.
* **No console output on `cp` and `chown`** — Both commands succeed silently on Linux; verified with `ls -l ~/access.log` to confirm `ubuntu:ubuntu` ownership and file size (`1353` bytes).
* **Keeping public details safe** — Excluded the AWS Account ID, IAM username, public IPv4 address, and public DNS from shared screenshots.

## Key Takeaways

* Installing and verifying Docker and Nginx separately keeps troubleshooting straightforward on a fresh server.
* Checking both `is-active` and `is-enabled` confirms a service is running now and configured to survive reboots.
* Replacing the default `/var/www/html/index.html` and reloading Nginx (`nginx -t && systemctl reload nginx`) verifies end-to-end HTTP delivery cleanly.
* Public port `80` attracts automated scanners quickly, so inspecting `/var/log/nginx/access.log` early is a strong operational habit.
* Copying logs and updating ownership (`chown`) cleanly prepares files for inspection or secure transfer via `scp`.

## Evidence

* [View Full 5-Slide PDF Carousel](./day-08-cloud-server.pdf) — Cover Image, EC2 Console, Live Nginx Webpage, SS1 (`docker` & `nginx`), and Combined SS2 + SS3 (`systemctl` status & access logs).