---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 5): I/O Redirection, Pipelines, & cron'
description: 'Master Linux file descriptors (0 stdin, 1 stdout, 2 stderr), I/O redirection (cat concatenation, heredocs, 2> /dev/null, 2>&1), pipelines (|), command chaining (&&, ||, ;), and cron scheduling without falling into the PATH trap.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5223510
date: '2026-12-23T14:17:05Z'
---

Two pillars of the Unix/Linux philosophy are **"Everything is a file (a stream of bytes)"** and **"Write small programs that do one thing well, and compose them together."**

In this chapter, you will learn how data streams move through **File Descriptors**, **I/O Redirection**, and **Pipelines**, plus how to automate recurring jobs with **`cron`** while avoiding the classic beginner pitfalls.

### Chapter 5 Demo Video (~1m30s / No Audio, EN & JA Subtitles)

{% youtube stPTas_EGOI %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. File Descriptors (FD): The Three Data Channels

Whenever Linux launches a process, the kernel opens **three standard streams** for it, numbered `0`, `1`, and `2` — called **File Descriptors (FDs)**:

![Linux File Descriptors: FD 0 stdin, FD 1 stdout, FD 2 stderr](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch05-file-descriptors.png)

| FD Number | Name | Short | Default Target | Purpose |
| :---: | :--- | :---: | :--- | :--- |
| **`0`** | **Standard Input** | `stdin` | Keyboard | Stream where commands read input data. |
| **`1`** | **Standard Output** | `stdout` | Terminal screen | Stream where commands print normal results. |
| **`2`** | **Standard Error** | `stderr` | Terminal screen | Stream where commands print errors and warnings. |

Even though normal output and error messages both appear on your screen by default, **the OS keeps FD 1 and FD 2 completely separate** — allowing you to redirect each stream independently.

---

## 2. Mastering I/O Redirection

Redirecting changes where a stream reads from or writes to.

### 1. `>` and `>>`: Save `stdout` (FD 1) to a File
- **`>` (Overwrite):** Creates the file if missing, or **truncates and overwrites** its entire contents if it already exists.
- **`>>` (Append):** Appends new output to the end of the file (ideal for logs).

```bash
# Write current date (overwrites)
$ date > timestamp.txt

# Append another line
$ date >> timestamp.txt
```

### 2. Joining and Creating Files with `cat` + Redirection
Combine `cat` (Ch. 2) with `>` to merge multiple files into one:

```bash
$ cat header.txt body.txt footer.txt > complete_document.txt
```

#### Creating Multi-Line Files Inline with Here Documents
Generate config files or scripts directly from the shell without opening an editor:

```bash
$ cat << 'EOF' > app.conf
server_name = "example.com"
port = 8080
debug = false
EOF
```

Everything between `<< 'EOF'` and the closing `EOF` is written verbatim into `app.conf` (quoting `'EOF'` prevents variable expansion inside the block).

### 3. `2>`: Capture Only Errors (`stderr` / FD 2)

```bash
# Keep normal output on screen, save errors only to error.log
$ ls -la /root 2> error.log
```

### 4. `2> /dev/null`: Discard Errors into the Black Hole
When noisy `Permission denied` errors clutter your search results, send FD 2 into Linux's special null device, **`/dev/null`**:

```bash
# 1. Without redirection: permission errors print to stderr (FD 2)
$ find /root -name ".bash*"
find: '/root': Permission denied

# 2. With 2> /dev/null: errors vanish cleanly!
$ find /root -name ".bash*" 2> /dev/null

# 3. With sudo: find real files without permission errors
$ sudo find /root -name ".bash*"
/root/.bashrc
/root/.bash_history
```

Anything written to `/dev/null` is immediately discarded by the kernel.

### 5. `> output.log 2>&1`: Merge `stdout` and `stderr` into One Log

```bash
$ python3 app.py > output.log 2>&1
```

Read this left to right:
1. **`> output.log`**: Point FD 1 (`stdout`) to `output.log`.
2. **`2>&1`**: Point FD 2 (`stderr`) to **wherever FD 1 is currently pointing** (`&1`).

> **Note — Modern Bash Shortcut (`&>`):**  
> In Bash, you can shorten `> output.log 2>&1` to **`&> output.log`** (e.g., `python3 app.py &> output.log`).

---

## 3. Pipelines (`|`): Chaining Commands Together

While redirection connects a command to a *file*, a **pipe (`|`)** connects the `stdout` of one command directly into the `stdin` of the next:

![Pipeline chaining cat access.log, grep '404', and wc -l](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch05-pipeline-example.png)

### Practical Pipeline Recipes

```bash
# 1. Count HTTP 404 lines in an access log
$ cat access.log | grep "404" | wc -l

# 2. Top 5 client IP addresses by request count
$ awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 5
```

---

## 4. Command Chaining & Control Operators: `&&`, `||`, `;`

![Comparison of &&, ||, and ; execution control operators](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch05-control-operators.png)

- **`&&` (AND — run next only on success / exit code `0`):**
  ```bash
  $ sudo apt update && sudo apt upgrade -y
  ```
- **`||` (OR — run next only on failure):**
  ```bash
  $ ping -c 1 8.8.8.8 > /dev/null || echo "No internet connection!"
  ```
- **`;` (Semicolon — run unconditionally in order):**
  ```bash
  $ date ; uptime
  ```

---

## 5. Scheduling Jobs Automatically with `cron`

Use Linux's built-in scheduler **`cron`** to run maintenance tasks automatically on a schedule.

### Key `crontab` Options

| Command | Action | Warning |
| :--- | :--- | :--- |
| **`crontab -e`** | Edit your user crontab | Prompts for an editor (like `nano`) on first run. |
| **`crontab -l`** | List registered jobs | Read-only and completely safe. |
| **`crontab -r`** | **Delete your entire crontab!** | **DANGER:** Deletes all jobs without confirmation — be careful not to hit `r` instead of `e`! |

> **Note — Where Are User Crontabs Stored?**  
> `crontab -e` saves entries under **`/var/spool/cron/crontabs/<username>`**. Never edit that file directly — always use `crontab -e` so permissions and daemon reload checks remain intact.

### The 5 `cron` Time Fields

![The 5 time fields of cron syntax: Minute, Hour, Day, Month, Day of Week](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch05-cron-fields.png)

```text
# Run backup.sh every day at 04:30 AM and log both stdout & stderr
30 4 * * * /home/akihiro/bin/backup.sh >> /home/akihiro/backup.log 2>&1

# Run connectivity check every 10 minutes
*/10 * * * * /home/akihiro/bin/check.sh
```

---

## 6. System-Wide `cron` Under `/etc/`

For root-level system jobs:
1. **`/etc/crontab` (Traditional):** Includes an extra **user** column (`min hour dom mon dow user command`):
   ```text
   0 3 * * * root /usr/local/bin/system_backup.sh
   ```
2. **`/etc/cron.d/` (Modern Modular Approach):** Drop standalone job files (e.g., `/etc/cron.d/my-app`) inside this directory instead of editing `/etc/crontab` directly — clean to deploy and clean to remove.
3. **Drop-In Periodic Folders (No Schedule Syntax Needed):**
   - `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/`
   - Simply place an executable script (`chmod +x`) inside, and `cron` / `anacron` runs it on schedule.

---

## 7. The Classic `cron` Beginner Trap: The Minimal `PATH`

"It works fine when I type `./backup.sh` in my terminal, but does nothing in `cron`!"

- **Why:** `cron` does **not** load your interactive shell configs (`~/.bashrc` or `~/.profile`), so its `PATH` is tiny (typically just `/usr/bin:/bin`).
- **How to prevent it:**
  1. **Always use absolute paths** for commands and scripts inside `cron` (e.g., `/usr/bin/python3` instead of `python3`).
  2. **Redirect output to a log file** (`>> cron.log 2>&1`) so errors don't disappear silently.

---

## Chapter 5 Summary

1. **File Descriptors:** `0` (`stdin`), `1` (`stdout`), `2` (`stderr`).
2. **Redirection:** `>` overwrites, `>>` appends, `2> /dev/null` silences errors, `2>&1` merges stderr into stdout.
3. **Pipelines (`|`):** Chain small focused commands into powerful data processors.
4. **`cron` Rules:** Check with `crontab -l`, edit with `crontab -e` (watch out for `-r`!), use `/etc/cron.d/` for system jobs, and always use absolute paths.

In Chapter 6, we will write reusable shell scripts (with smooth spinners and argument handling), explore Ubuntu's `~/.profile` and `$PATH`, compare `curl` vs. `wget`, and inspect `apt` and `snap`.

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
