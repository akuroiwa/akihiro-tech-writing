---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 3): Mastering Processes from Traditional to Modern'
description: 'Understand Linux PIDs, background jobs (&), the client-server model, searching and stopping processes safely (ps/pgrep, kill vs pkill -f, why kill -9 is a last resort), and systemctl.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5273364
date: '2026-12-20T14:30:22Z'
---

Every running program or script on Linux is managed by the OS as a **Process**.

- "I don't know the PID of a program running in the background."
- "I want to safely stop a runaway Python script without killing anything else."
- "I need to start, restart, and verify Nginx or other web services."

In this chapter, you will learn how processes and the client-server model work, compare traditional Unix pipeline techniques with modern purpose-built commands (`pgrep`, `pkill`), and master safe service management via `systemctl`.

### Chapter 3 Demo Video (~2m30s / No Audio, EN & JA Subtitles)

{% youtube PJIDzTeL9V8 %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. What Is a Process? PIDs and Execution Modes

Whenever Linux starts a program, it allocates memory and assigns a unique **PID (Process ID)**.

![Linux kernel process tree starting from PID 1 systemd](./images/ch03-process-tree.png)

### Foreground vs. Background
- **Foreground:**
  - Normal command execution. It occupies your terminal until the command finishes.
- **Background:**
  - Append **`&`** to the end of a command to run it behind the scenes without blocking your prompt.

```bash
# Start sleep in the background for 100 seconds
$ sleep 100 &
[1] 20845    # [Job number] PID
$
```

---

## 2. The Client-Server Model

When operating Linux as a server, the fundamental communication pattern is the **Client-Server Model**.

![Client-server request and response model](./images/ch03-client-server.png)

- **Server (Provider):**
  - A program that waits silently in the background 24/7 to *serve* incoming requests. Background services like this are called **daemons** or **services** (e.g., Nginx, `sshd`).
- **Client (Requester):**
  - The program requesting a service (e.g., a browser fetching a webpage, or the `ssh` command connecting to a server).

---

## 3. Finding Processes: From `ps | grep` to `pgrep`

### 1. The Traditional Way: `ps aux | grep [name]`
A classic pipeline used for decades:

```bash
$ ps aux | grep python
akihiro   12345  12.5  2.1 450120 85200 pts/1  S+   21:00   0:05 python3 heavy_task.py
akihiro   12380   0.0  0.0  12140  2400 pts/1  S+   21:01   0:00 grep --color=auto python
```

- **Classic quirk:** The `grep` process itself matches the pattern and shows up in the results (line 2 above).
- **Classic trick:** Writing `ps aux | grep [p]ython` uses regex character-class syntax so `grep` no longer matches its own command line.

### 2. The Modern Way: `pgrep` (Purpose-Built Process Lookup)
On modern Linux, you don't need that workaround. Use **`pgrep`**:

```bash
# Get PIDs matching "sleep" with process names (-l)
$ pgrep -l sleep
20845 sleep

# Include full command-line arguments (-a)
$ pgrep -a sleep
20412 sleep 3600
20845 sleep 100
```

- `grep` never pollutes the output.
- **Real-world advantage:** As shown above, if another `sleep 3600` process was already running on the system, `-a` immediately reveals which PID belongs to the `sleep 100` you just started.
- **Script-friendly:** `pgrep -x my_service > /dev/null` returns exit status `0` if running and `1` if not, making `if` checks in shell scripts effortless.

---

## 4. Stopping Processes: `kill` vs. `pkill`

![Choosing between kill PID and pkill -f](./images/ch03-kill-vs-pkill.png)

### 1. `kill`: Precision Signaling by PID (Traditional & Reliable)
- Despite its dramatic name, `kill` simply **sends a signal to a specific PID**.
- By default, it sends **`SIGTERM` (signal 15: polite termination request)**.
- Because you pass the exact PID verified via `pgrep -a`, there is **zero risk of accidentally terminating another similarly named process**.

```bash
# Safely terminate only sleep 100 (PID 20845)
$ kill 20845
```

### 2. `pkill`: Terminate by Process Name or Command Line (Modern)
When you want to signal a process without looking up its PID manually, use **`pkill`**:

```bash
# Match against the full command line including arguments (-f)
$ pkill -f 'sleep 100'
```

- **`-f` (`--full`):** Matches against the entire command line (arguments included), not just the program name.
- **Why you must NOT just run `pkill -f sleep`:**  
  Running `pkill -f sleep` (or `pkill sleep`) would also kill unrelated processes like `sleep 3600`! Always quote the specific argument string (`'sleep 100'`) or target the exact PID with `kill <PID>`.

---

## 5. Warning: Why You Shouldn't Casually Use `kill -9`

When a process refuses to stop, online posts often suggest `kill -9 <PID>`. You must understand what **`-9` (`SIGKILL`)** actually does:

| Signal | Name | Mechanism & Impact |
| :--- | :--- | :--- |
| **`15` (Default)** | **`SIGTERM`** (Terminate) | **Polite shutdown request.**<br>The application catches this signal, flushes open files, closes DB connections, removes temp files, and exits cleanly. |
| **`9` (Forced)** | **`SIGKILL`** (Kill) | **Immediate kernel execution.**<br>The process cannot catch or ignore it; the kernel wipes it from memory instantly, skipping all cleanup. |

> **Warning — Production Rule of Thumb:**  
> Abusing `kill -9` can corrupt half-written databases/config files or leak shared resources.  
> 1. Always try standard **`kill <PID>`** (or `pkill`) first and wait a few seconds.  
> 2. Reserve **`kill -9`** strictly as a last resort when a process is completely deadlocked.

---

## 6. Managing System Services: `systemctl`

Official services such as web servers (Nginx, Apache) or databases (MySQL, PostgreSQL) should never be managed by raw `kill` commands — always use Ubuntu's service manager, **`systemctl`**:

```bash
# Start Nginx
$ sudo systemctl start nginx

# Stop Nginx
$ sudo systemctl stop nginx

# Restart after changing configuration
$ sudo systemctl restart nginx

# Check status and recent logs
$ sudo systemctl status nginx

# Enable auto-start on boot
$ sudo systemctl enable nginx
```

> **Note — Practical Tip: `restart` Is Silent! Verify Restarts via `MainPID`**  
> Following the classic Unix philosophy ("Rule of Silence"), `systemctl restart nginx` prints nothing on success.  
> To confirm a service actually restarted, compare its `MainPID` before and after:
>
> ```bash
> # 1. Check MainPID before restart (e.g., 1200)
> $ systemctl show --property=MainPID --value nginx
> 1200
>
> # 2. Restart the service (produces no output)
> $ sudo systemctl restart nginx
>
> # 3. Check MainPID after restart (e.g., 1450 -> PID changed!)
> $ systemctl show --property=MainPID --value nginx
> 1450
> ```
>
> `--property=MainPID --value` extracts just the numeric PID cleanly (you can also search with `systemctl show nginx | grep PID`).

Running `systemctl status` shows whether a service is `Active (running)` or `Failed`, along with recent error log lines at the bottom — making it the first step in service troubleshooting.

---

## 7. Real-Time Monitoring: `top` and `htop`

- **`top`:** Built into virtually every Linux system for real-time CPU/memory inspection (press `q` to quit).
- **`htop`:** An enhanced, colorized interactive process viewer (`sudo apt install htop`) with per-core CPU bars and easy keyboard filtering.

```bash
$ htop
```

---

## Chapter 3 Summary: Traditional vs. Modern

| Goal | Traditional | Modern (Recommended) | Why It Helps |
| :--- | :--- | :--- | :--- |
| **Find process** | `ps aux \| grep [p]ython` | **`pgrep -a python`** | Never matches `grep` itself; clean output |
| **Stop process** | Look up PID, then `kill <PID>` | **`pkill -f 'command args'`** | Targets full command line directly |
| **Manage services** | Manual start/stop scripts | **`sudo systemctl`** | Handles boot startup, dependencies, and status |
| **Monitor load** | `top` | **`htop`** | Colorized per-core CPU and memory bars |

In Chapter 4, we will demystify one of the biggest stumbling blocks for Linux newcomers: file permissions (`chmod`), `sudo` privilege escalation, and the binary switches hidden behind `755` and `644`.

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
