# Day 09: Linux User, Group & Permission Management

## Lab Summary
Practiced role-based access control on an Ubuntu AWS EC2 instance (`devops-nginx-docker`, `ip-172-31-24-110`) by creating users and groups, assigning single and multiple supplementary groups, configuring shared directories with `chgrp`, `chown`, and `chmod 775`, and testing real file creation across users.

| Category | Details |
| --- | --- |
| EC2 Host | `devops-nginx-docker` (`ip-172-31-24-110`) |
| Users Created | `dev1` (`1001`), `lead1` (`1002`), `admin1` (`1003`), `qa1` |
| Groups Created | `developers` (`1004`), `admins` (`1005`), `project-team` (`1006`) |
| Shared Directories | `/opt/dev-project`, `/opt/team-workspace` |
| PDF Carousel | [View 4-Slide PDF Carousel](./day-09-linux-permissions.pdf) |

---

## Part 1 — Users, Passwords & Group Roles

### 1. Create Users & Set Password
```bash
sudo useradd -m dev1 && sudo useradd -m lead1 && sudo useradd -m admin1
getent passwd dev1 lead1 admin1
sudo passwd dev1
```

Real output:
```text
dev1:x:1001:1001::/home/dev1:/bin/sh
lead1:x:1002:1002::/home/lead1:/bin/sh
admin1:x:1003:1003::/home/admin1:/bin/sh
passwd: password updated successfully
```

### 2. Create Role-Based Groups
```bash
sudo groupadd developers && sudo groupadd admins && sudo groupadd project-team
getent group developers admins project-team
```

Real output:
```text
developers:x:1004:
admins:x:1005:
project-team:x:1006:
```

### 3. Assign Users to Groups & Verify
```bash
sudo usermod -aG developers dev1 && sudo usermod -aG developers,admins lead1 && sudo usermod -aG admins admin1
groups dev1 && groups lead1 && id admin1
```

Real output:
```text
dev1 : dev1 developers
lead1 : lead1 developers admins
uid=1003(admin1) gid=1003(admin1) groups=1003(admin1),1005(admins)
```

| User | Primary Group | Supplementary Groups |
| --- | --- | --- |
| `dev1` | `dev1` | `developers` |
| `lead1` | `lead1` | `developers`, `admins` |
| `admin1` | `admin1` | `admins` |
| `qa1` | `qa1` | *(created during Part 2 debugging)* |

---

## Part 2 — Shared Directories, Permissions & Multi-User Testing

### 1. Create Directories & Set `/opt/dev-project` Access
```bash
sudo mkdir -p /opt/dev-project /opt/team-workspace
sudo chgrp developers /opt/dev-project && sudo chmod 775 /opt/dev-project
ls -ld /opt/dev-project /opt/team-workspace
```

### 2. Test File Creation Across Users & Fix Real Errors
```bash
sudo -u dev1 touch /opt/dev-project/a.txt && sudo -u lead1 touch /opt/dev-project/b.txt && sudo -u qa1 touch /opt/team-workspace/q.txt
```

Errors hit and resolved live:
1. **`sudo: user 'qa1' not found`**
   - *Fix:* `sudo useradd -m qa1`
2. **`touch: cannot touch '/opt/team-workspace/q.txt': Permission denied`**
   - *Cause:* `/opt/team-workspace` was still owned by `root:root` with `drwxr-xr-x`.
   - *Fix:* `sudo chown qa1:qa1 /opt/team-workspace && sudo chmod 775 /opt/team-workspace`

### 3. Final Verification
```bash
sudo -u dev1 touch /opt/dev-project/a.txt && sudo -u lead1 touch /opt/dev-project/b.txt && sudo -u qa1 touch /opt/team-workspace/q.txt
ls -l /opt/dev-project /opt/team-workspace
ls -ld /opt/dev-project /opt/team-workspace
```

Real output:
```text
/opt/dev-project:
total 0
-rw-r--r-- 1 dev1  dev1  0 Dec 31 18:18 a.txt
-rw-r--r-- 1 lead1 lead1 0 Dec 31 18:18 b.txt

/opt/team-workspace:
total 0
-rw-r--r-- 1 qa1 qa1 0 Dec 31 18:18 q.txt

drwxrwxr-x 2 root developers 4096 Dec 31 17:59 /opt/dev-project
drwxrwxr-x 2 qa1  qa1        4096 Dec 31 18:18 /opt/team-workspace
```

---

## Permission Breakdown (`775` = `rwxrwxr-x`)

| Scope | Symbolic | Numeric | Meaning |
| --- | --- | --- | --- |
| Owner | `rwx` | `7` | Read, write, and enter directory |
| Group | `rwx` | `7` | Read, write, and enter directory |
| Others | `r-x` | `5` | Read and enter only (cannot modify) |

## Key Commands Reference

| Command | Purpose |
| --- | --- |
| `useradd -m` | Create user account with a home directory |
| `getent passwd` / `getent group` | Verify created users and groups with UIDs/GIDs |
| `passwd` | Set login password for a user |
| `groupadd` | Create a new Linux group |
| `usermod -aG` | Append user to supplementary group(s) without overwriting |
| `groups` / `id` | Inspect group memberships and numeric IDs |
| `chgrp` / `chown` | Update group or user:group ownership |
| `chmod 775` | Apply `rwxrwxr-x` permissions |
| `sudo -u` | Execute a command as another user to test access |
| `ls -ld` / `ls -l` | Inspect directory metadata and created files |

## Key Takeaways
- Always use `-aG` with `usermod` so existing supplementary groups aren't overwritten.
- `getent passwd` and `getent group` are quick, reliable ways to confirm user and group IDs.
- Testing real writes with `sudo -u` catches missing accounts and permission denials immediately—turning theory into practical troubleshooting.

## Evidence
- [View Full 4-Slide PDF Carousel](./day-09-linux-permissions.pdf) : Part 1 Graphic, SS1 (Users & Groups), Part 2 Graphic, and SS2 (Shared Directories & Live Debugging with both fixed errors outlined in red).