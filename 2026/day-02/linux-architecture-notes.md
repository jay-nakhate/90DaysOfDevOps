# Day 2 - Linux Architecture, Processes & systemd

## Focus for Today

Today's session was about looking under the hood of Linux—understanding how the system is layered, how running programs behave, and how services are managed.

---

## Linux Architecture Overview

At a high level, it helps to think of Linux in layers from hardware up to what you actually run on screen:

- **Hardware:** Physical CPU, memory, disks, and network interfaces.
- **Linux Kernel:** The core layer that talks to hardware and manages system resources.
- **User Space:** Where user tools, system libraries, and applications run.
- **Applications:** Programs and services you interact with or deploy.

### 1. The Kernel

The kernel sits between software and physical hardware so programs do not step on each other or access hardware unsafely.

Key areas it handles:

- Process scheduling and execution
- Memory allocation
- Filesystem operations
- Device drivers
- Network stack and packet routing

### 2. User Space

User space is where everyday tools and applications live—such as Bash, Git, Python, Docker, and Nginx.

Programs in user space do not touch hardware directly; they request actions from the kernel using system calls.

### 3. The Shell

The shell is your command-line interface to the operating system. When you type a command like `ls`, the shell parses it, passes the request through the system to run the program, and prints the result back to you.

### 4. `systemd`

On most modern Linux distributions, `systemd` is the init system and runs as **PID 1** (the first user-space process started by the kernel).

What it takes care of:

- Booting the system into its target state
- Starting, stopping, and supervising background services
- Automatically restarting crashed services when configured
- Reading service and system logs via `journalctl`

Commands I used to check and control services:

```bash
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
journalctl -u nginx
```

When checking `systemctl status nginx`, seeing `active (running)` alongside the main PID and recent log lines made it much easier to connect service state with the underlying process.

---

## Processes in Linux

Whenever a program runs, it becomes a **process**. Each process is tracked with details like:

- **PID:** Unique process identifier
- **PPID (Parent Process):** The process that spawned it
- **Resource usage:** How much CPU and memory it is consuming

### States You Commonly See

- **Running (R):** Actively executing on a CPU or waiting in the run queue
- **Sleeping (S):** Waiting for an event, I/O, or a signal to finish
- **Stopped (T):** Paused by a signal (such as `SIGSTOP` or job control)
- **Zombie (Z):** Finished executing, waiting for its parent process to read its exit status

---

## Commands I Practiced

```bash
ps aux          # Snapshot of active processes across the system
top             # Live view of CPU, memory, and process activity
systemctl       # Inspect and manage systemd units/services
grep            # Filter matching lines from command output or files
chmod           # Update read/write/execute permissions on files
```

Running `ps aux | grep <process>` gave me a quick way to check whether a service was actually running and see its PID and parent relationship without scanning the whole list by hand.

---

## What Stuck With Me Today

- The kernel mediates hardware access and core system resources.
- The shell translates what I type into actions the system executes.
- `systemd` starts at PID 1 and handles service lifecycle and logs.
- Every running program is a process with its own PID and state.
- Knowing how these pieces connect makes debugging real Linux issues far less guesswork.

---

## Reflection

Earlier, I ran basic commands mostly by habit without thinking much about what happened behind the scenes. Seeing how the kernel, shell, processes, and `systemd` fit together gives me a much clearer mental model for Linux administration, containers, and cloud troubleshooting later on.

**Day 2 wrapped up—moving on to Day 3.**