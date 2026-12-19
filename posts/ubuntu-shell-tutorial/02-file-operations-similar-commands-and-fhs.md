---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 2): File Operations, Similar Commands, & FHS'
description: 'Understand the Linux Filesystem Hierarchy Standard (FHS) and learn when to choose df vs du, find vs locate, and cat vs less/lv/pager vs head/tail -f.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5273360
date: '2026-12-19T08:32:57Z'
---

As you start using Linux, you quickly run into commands with overlapping purposes:
- "I want to check disk space, but what's the difference between `df` and `du`?"
- "When looking for a file, should I run `find` or `locate`?"

In this chapter, you will learn the standard Linux directory map — **FHS (Filesystem Hierarchy Standard)** — along with practical rules for choosing between overlapping file tools and mastering Vim-compatible pagers (`less`, `lv`, `pager`).

### Chapter 2 Demo Video (~1m40s / No Audio, EN & JA Subtitles)

{% youtube MLufR5VClr0 %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. The Map of Linux: Filesystem Hierarchy Standard (FHS)

Unlike Windows, which separates drives into `C:\`, `D:\`, etc., Linux has no drive letters. Every file and mounted storage device lives inside **one unified tree rooted at `/`**.

The universal layout specification is the **Filesystem Hierarchy Standard (FHS)**.

### FHS Directory Tree

```text
/ (Root directory: starting point of everything)
├── bin -> usr/bin       # Essential user binaries (ls, cp, grep, etc.)
├── sbin -> usr/sbin     # System admin binaries (ip, ufw, etc.)
├── etc/                 # System-wide config files (nginx.conf, etc.)
├── home/                # Personal directories for regular users (/home/akihiro)
├── root/                # Home directory for the root superuser
├── var/                 # Variable data (logs, caches)
│   ├── log/             # System and application logs
│   └── cache/           # Package and app caches
├── tmp/                 # Temporary files (cleared on reboot, world-writable)
├── usr/                 # User-shared programs and libraries
│   ├── bin/             # Most installed command executables
│   ├── lib/             # Shared libraries
│   └── local/           # Locally compiled / custom tools
└── opt/                 # Optional third-party apps (Google Chrome, etc.)
```

### Key Directories You Will Actually Inspect

| Directory | Role | Typical Contents |
| :--- | :--- | :--- |
| **`/`** | Root | Top of the entire filesystem tree. |
| **`/usr/bin`** | User commands | Most binaries installed via `apt` (`python3`, `git`, `curl`, etc.). On modern Ubuntu, `/bin` is a symlink to `/usr/bin`. |
| **`/usr/sbin`** | Admin commands | System and network management tools (`nginx`, `sshd`, `ufw`). |
| **`/etc`** | Configuration | System-wide configs (`nginx.conf`, SSH config, `/etc/passwd`). |
| **`/home`** | User homes | Private workspace (`~`) per user, normally unreadable by other users. |
| **`/var/log`** | System logs | System, auth, and server logs (`syslog`, `auth.log`, Nginx logs). |
| **`/var/cache/apt/archives`** | Package cache | Temporary storage for `.deb` files downloaded by `apt`. |
| **`/tmp`** | Temporary space | Shared scratch area (protected by the Sticky Bit, covered in Ch. 4). |

Once this map is in your head, you immediately know where to look: `/etc` for configs, `/usr/bin` for installed tools, and `/var/log` when disk space suddenly fills up.

---

## 2. Checking Disk Space: `df` vs. `du`

When a server is running out of disk space, `df` and `du` are your primary tools — and they answer completely different questions.

![Comparison between df (filesystem level) and du (directory/file level)](./images/ch02-df-vs-du.png)

### 1. `df` (Disk Free): Overall Filesystem Usage
- **Role:** Shows total size, used space, available space, and usage percentage across mounted filesystems.
- **Everyday option:** **`df -h`** (`-h` = human-readable units like `KB`, `MB`, `GB`).

```bash
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   42G  5.5G  89% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
```

### 2. `du` (Disk Usage): Space Used by Specific Directories/Files
- **Role:** Measures how much space individual directories or files consume.
- **Everyday option:** **`du -sh *`**
  - `-s` (summary): Show only the total per item (don't list every nested file).
  - `-h` (human-readable): Format in `M`, `G`, etc.
  - `*`: Compare every item in the current directory.

```bash
$ cd /var
$ du -sh *
4.0K    backups
1.2G    cache
4.2G    log        <-- Found the disk hog!
120M    lib
```

> **Note — The Golden Disk-Debugging Combo:**  
> 1. Run **`df -h`** to find which mounted partition (such as `/`) is above 90%.  
> 2. Move into that directory and run **`du -sh * | sort -h`** to pinpoint the exact folder eating space.

---

## 3. Finding Files: `find` vs. `locate`

### 1. `find`: Live Filesystem Traversal (Accurate & Flexible)
- **How it works:** Walks the live directory tree right now, checking every entry.
- **Pros:** Always finds newly created files; supports rich filters by size, modification time, permissions, etc.
- **Cons:** Can take longer and generate disk I/O on huge directory trees.

```bash
# Find all .conf files under the current directory
$ find . -name "*.conf"

# Find huge log files over 100MB
$ find /var/log -size +100M
```

### 2. `locate`: Instant Index Database Search
- **How it works:** Queries a pre-built filename database (`mlocate.db` / `plocate.db`) updated periodically in the background.
- **Pros:** Searches hundreds of thousands of files across the whole OS in milliseconds.
- **Cons:** Brand-new files won't appear until the next index update (unless you manually refresh with `sudo updatedb`).

> **Note — Modern Ubuntu Usage:**  
> Newer Ubuntu installs may omit `locate` by default for footprint/security reasons. Use `locate` if installed for quick name lookups, and rely on **`find`** in scripts or whenever you need guaranteed up-to-date results.

---

## 4. Viewing Files: `cat` vs. `less` / `lv` / `pager` vs. `head` / `tail`

![Decision flow for choosing cat, less/lv/pager, head/tail, or tail -f](./images/ch02-file-viewing.png)

### 1. `cat` (Concatenate): Built for Joining Files
- `cat` comes from **Concatenate**. While people mostly use it to print one short file to the terminal, its original purpose is **reading multiple files sequentially and streaming them together**:

```bash
$ cat header.txt body.txt
```

- Combined with redirection (`>` in Ch. 5), it merges files cleanly (`cat part1.txt part2.txt > full.txt`).
- **Caveat:** Running `cat` on a 50,000-line log floods your terminal. Use a pager for long files.

### 2. `less`: The Standard Pager for Huge Files
- Displays files one screen at a time with full scrolling and search.
- Because `less` loads only the visible slice into memory, **even multi-gigabyte log files open instantaneously**.

### 3. `lv` and `pager`: Multilingual Support & System Defaults
- **`pager`:** On Debian/Ubuntu, `pager` invokes whichever pager is currently configured as the system default via **`update-alternatives`**.
- **`lv`:** A powerful multilingual pager (`sudo apt install lv`) capable of auto-detecting UTF-8, Shift_JIS, and EUC-JP encodings to prevent garbled Japanese/multibyte text.

> **Note — Switching System Defaults with `update-alternatives`:**  
> When multiple tools serve the same role (e.g., `nano`/`vim`/`emacs` for `editor`, or `less`/`lv` for `pager`), Ubuntu manages the system-wide default via `update-alternatives`. Run `sudo update-alternatives --config pager` or `sudo update-alternatives --config editor` to switch interactively.

### 4. Practical Bonus: `less` Uses the Same Keys as Vim (`vi`)!

| Key | Action | Vim Similarity |
| :---: | :--- | :--- |
| **`j`** / **`↓`** | Scroll down one line | Same as Vim cursor down |
| **`k`** / **`↑`** | Scroll up one line | Same as Vim cursor up |
| **`Space`** / **`Ctrl + f`** | Page forward | Same as Vim page forward |
| **`Ctrl + b`** | Page backward | Same as Vim page backward |
| **`G`** (uppercase) | Jump to **end** of file | Same as Vim bottom jump |
| **`g`** / **`1G`** | Jump to **top** of file | Same as Vim top jump |
| **`/keyword`** | Search forward (`n` next, `N` prev) | Identical to Vim search |
| **`q`** | Quit pager | Standard pager quit key |

Learning `less` automatically builds muscle memory for editing config files in Vim later.

### 5. `head` and `tail`: Slices & Live Log Watching
- **`head -n 10 file.txt`**: Print the first 10 lines.
- **`tail -n 10 file.txt`**: Print the last 10 lines.
- **`tail -f` (Follow):** Keep watching the end of a file and print new lines live as they are written (exit with `Ctrl + C`):

```bash
# Watch Nginx error logs in real time
$ sudo tail -f /var/log/nginx/error.log
```

---

## Chapter 2 Quick Reference

| Goal | Command | When to Choose |
| :--- | :--- | :--- |
| **Disk free space** | **`df -h`** | Check overall partition usage (%) |
| **Folder sizes** | **`du -sh *`** | Identify which folder consumes space |
| **Search files** | **`find <path> -name ...`** | Real-time, accurate, or attribute-filtered search |
| | **`locate <name>`** | Ultra-fast name search via pre-built index |
| **View text** | **`cat <file>`** | Short files (fits on one screen) |
| | **`less` / `lv`** | Long files (`j`/`k`/`/`, `q` to quit) |
| | **`tail -f <logfile>`** | Real-time log monitoring |

In Chapter 3, we will learn how to inspect, control, and manage running processes and system services (`pgrep`, `kill`, `pkill`, and `systemctl`).

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
