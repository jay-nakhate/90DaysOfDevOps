# Day 10: Linux File Permissions & chmod Basics

## Lab Summary
Practiced Linux file permissions (`rwx`, `4-2-1` numeric notation, and symbolic `chmod` flags) and Bash script execution inside `~/day10` on AWS EC2 (`devops-nginx-docker`, `ip-172-31-24-110`).

| Item | Details |
| --- | --- |
| EC2 Host | `devops-nginx-docker` (`ip-172-31-24-110`) |
| Working Directory | `~/day10` |
| Files / Dirs Tested | `devops.txt`, `notes.txt`, `script.sh`, `project/` |
| PDF Carousel | [View 4-Slide PDF Carousel](./day-10-file-permissions.pdf) |

---

## Permission Model Reference

| Symbol | Meaning | Numeric Value |
| --- | --- | --- |
| `r` | Read | `4` |
| `w` | Write | `2` |
| `x` | Execute | `1` |

Common modes practiced:
- **`755` (`rwxr-xr-x`)** — Owner: full access; Group & Others: read and execute (scripts & directories)
- **`640` (`rw-r-----`)** — Owner: read & write; Group: read only; Others: no access (configs & logs)
- **`a-w`** — Symbolic flag removing write (`w`) permission for all (`u`, `g`, `o`), making a file read-only

---

## Part 1 — File Creation, `chmod 640`, `a-w` & Directory `755`

### Commands Run
```bash
mkdir -p ~/day10 && cd ~/day10
touch devops.txt && ls
echo "Hello DevOps" > notes.txt && cat notes.txt
chmod 640 notes.txt && ls -l notes.txt
chmod a-w devops.txt && ls -l devops.txt
mkdir project && chmod 755 project && ls -ld project
ls -l devops.txt notes.txt && ls -ld project
```

### Real Output
```text
-r--r--r-- 1 ubuntu ubuntu    0 Jan  1 10:32 devops.txt
-rw-r----- 1 ubuntu ubuntu   13 Jan  1 10:36 notes.txt
drwxr-xr-x 2 ubuntu ubuntu 4096 Jan  1 10:50 project
```

What changed:
- **`notes.txt`**: `-rw-rw-r--` → **`-rw-r-----`** (`640`)
- **`devops.txt`**: `-rw-rw-r--` → **`-r--r--r--`** (`a-w`, read-only for everyone)
- **`project/`**: `drwxrwxr-x` → **`drwxr-xr-x`** (`755`)

---

## Part 2 — Bash Script Execution & `Permission denied` Testing

### Commands Run
```bash
printf '#!/bin/bash\necho "Script running successfully!"\n' > script.sh
cat script.sh
./script.sh
ls -l script.sh
chmod +x script.sh && ./script.sh
chmod 755 script.sh
ls -l script.sh
```

### Real Output
1. Before adding execute permission:
```text
-bash: ./script.sh: Permission denied
-rw-rw-r-- 1 ubuntu ubuntu 48 Jan  1 10:56 script.sh
```

2. After `chmod +x script.sh` and `chmod 755 script.sh`:
```text
Script running successfully!
-rwxr-xr-x 1 ubuntu ubuntu 48 Jan  1 10:56 script.sh
```

---

## Key Commands Reference

| Command | Purpose |
| --- | --- |
| `ls -l` / `ls -ld` | Inspect file or directory permissions, owner, group, and size |
| `chmod 640 <file>` | Restrict file to owner `rw-`, group `r--`, others `---` |
| `chmod a-w <file>` | Remove write access for all users (read-only) |
| `chmod +x <script>` | Add execute permission so a script can run directly |
| `chmod 755 <path>` | Standard mode for executable scripts and accessible directories |
| `head -n 5 /etc/passwd` | Quick check of system user entries |

## Key Takeaways
- Linux treats `u` (owner), `g` (group), and `o` (others) separately using the `4-2-1` (`rwx`) model.
- A script cannot run with `./script.sh` until execute permission (`x`) is set—otherwise Bash returns `Permission denied`.
- Always check `ls -l` or `ls -ld` right after changing permissions to verify the exact mode bits.

## Evidence
- [View Full 4-Slide PDF Carousel](./day-10-file-permissions.pdf) : Part 1 Graphic, SS1 (`chmod 640`, `a-w`, `755`), Part 2 Graphic, and SS2 (Bash script & `Permission denied` outlined in a minimalist red box).