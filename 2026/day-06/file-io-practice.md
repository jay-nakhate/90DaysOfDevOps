# Day 06 — Linux File Operations & Permissions

Hands-on lab notes from practicing core file handling in Ubuntu EC2: creating files, redirecting output safely, inspecting contents, searching text, and updating permissions.

---

## Quick Reference

| Category | Command | Purpose |
|---|---|---|
| Create & Write | `touch practice.txt` | Creates an empty file (or updates its timestamp) |
| Create & Write | `echo "..." > practice.txt` | Writes output and **overwrites** existing content |
| Create & Write | `echo "..." >> practice.txt` | **Appends** output to the end without deleting old lines |
| Create & Write | `echo "..." \| tee -a practice.txt` | Prints output in the terminal **and** appends it to a file |
| Read | `cat practice.txt` | Prints the entire file contents |
| Read | `head -n 1 practice.txt` | Shows the first `N` lines |
| Read | `tail -n 1 practice.txt` | Shows the last `N` lines |
| Manage | `ls -l` | Lists files with permissions, owner, size, and timestamps |
| Manage | `cp src dst` | Copies a file |
| Manage | `mv src dst` | Moves or renames a file |
| Manage | `rm file` | Deletes a file |
| Search & Access | `grep "tee" practice.txt` | Filters lines matching a pattern |
| Search & Access | `wc -l -w -c practice.txt` | Counts lines, words, and bytes |
| Search & Access | `chmod +x practice.txt` | Grants execute permission |

---

## Lab Walkthrough

### 1. Creating & Writing Files

```bash
touch practice.txt
echo "Day 06 - Linux file ops" > practice.txt
echo "Appending a second line safely" >> practice.txt
echo "Using tee to log and display" | tee -a practice.txt
```

- Use `>` carefully—it replaces everything currently inside the file.
- Use `>>` whenever you want to keep existing lines.
- `tee -a` is useful for keeping live terminal visibility while still saving a copy to disk.

### 2. Reading & Inspecting Contents

```bash
cat practice.txt
head -n 1 practice.txt
tail -n 1 practice.txt
```

**Observed output (`cat practice.txt`):**
```text
Day 06 - Linux file ops
Appending a second line safely
Using tee to log and display
```

### 3. Copying, Renaming & Cleaning Up

```bash
cp practice.txt copy.txt
mv copy.txt backup.txt
rm backup.txt
ls
```

Confirmed `practice.txt` stayed intact while the temporary copy was renamed and removed.

### 4. Searching, Counting & Updating Permissions

```bash
grep "tee" practice.txt
wc -l -w -c practice.txt
chmod +x practice.txt
ls -l practice.txt
```

**Observed outputs:**
```text
# grep "tee" practice.txt
Using tee to log and display

# wc -l -w -c practice.txt
 3 17 84 practice.txt

# ls -l practice.txt (after chmod +x)
-rwxrwxr-x 1 ubuntu ubuntu 84 Dec 28 18:22 practice.txt
```

Permissions changed from `-rw-rw-r--` to `-rwxrwxr-x`, confirming execute (`x`) access was added.

---

## Key Takeaway

Small file commands show up everywhere when managing Linux servers. Knowing subtle behaviors—like `>` overwriting vs. `>>` appending, and using `tee -a` to both view and log output—prevents simple mistakes in daily work.

*Day 06/90 — Linux Fundamentals*