---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 4): Permissions, sudo, & chmod''s Binary Switches'
description: 'Learn Ubuntu''s root lock philosophy (sudo -i vs sudo -H -s), why chmod 755/644/600 maps 3-bit binary ON/OFF switches to octal digits 0-7, chmod u+x vs +x, and /tmp''s 1777 Sticky Bit.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5223513
date: '2026-12-22T14:07:18Z'
---

Sooner or later, every Linux user hits the same wall:
- "I got `Permission denied` and can't save my file!"
- "A blog post told me to run `chmod 777`, so I did — but I have no idea what it actually changed..."

In this chapter, you will build a solid mental model of Linux permissions and privilege escalation. Most importantly, we will unpack **why `chmod` numbers like `755` and `644` are really 3-bit binary ON/OFF switches expressed in octal (0–7)**.

### Chapter 4 Demo Video (~1m20s / No Audio, EN & JA Subtitles)

{% youtube j5vGmr0J9vc %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. The `root` User and Ubuntu's Security Philosophy

Linux was designed from day one as a multi-user OS, strictly isolating which user can read, modify, or run each file.

### Who Is `root` (Superuser)?
- The all-powerful administrator account (User ID = `0`).
- `root` can read/edit/delete any file, kill any process, and create/delete accounts — meaning a single typo like `rm -rf /` can instantly destroy the entire system.

### Ubuntu's "Locked `root`" and `sudo` Model
Traditional Linux systems often relied on logging in directly as `root`. Ubuntu takes a safer approach:

![Traditional direct root login vs Ubuntu temporary sudo elevation](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch04-root-vs-sudo.png)

- **By default on Ubuntu, the `root` password is disabled (locked).**
- Authorized regular users temporarily borrow admin rights with **`sudo` (SuperUser DO)**. Every `sudo` invocation is logged to `/var/log/auth.log` for auditing.

---

## 2. `su` vs. `sudo` — And Ways to Open a `root` Shell

### 1. `su` (Switch User)
- Switches completely to another user (defaults to `root`), requiring **the target user's password** (so plain `su` to `root` won't work out of the box on Ubuntu while `root` is locked).

### 2. `sudo` (SuperUser DO)
- Prepends `sudo` to a command and asks for **your own user password**.

### 3. Entering a `root` Shell with `sudo`: Mind Your Environment Variables!
During maintenance involving dozens of admin commands, typing `sudo` repeatedly gets tedious. Ubuntu offers several ways to open a `root` shell — and they differ critically in how they handle your current directory and `$HOME`:

| Command | Working Directory | `$HOME` Value | Config Loaded | Practical Characteristics |
| :--- | :---: | :---: | :--- | :--- |
| **`sudo -i`** | **`/root`** | **`/root`** | `/root/.bashrc`<br>`/etc/profile` | **[Safest / Recommended]** Starts a clean `root` login shell without inheriting your user's environment variables. |
| **`sudo -s`** | Preserved | `/root` or `/home/user` | Existing shell config | Runs a `root` shell in your current directory, inheriting part of your environment. |
| **`sudo -H -s`** | **Preserved** | **Forced to `/root`** | Existing shell config | Stays in your current directory while cleanly switching **`$HOME` to `/root`**. |
| **`sudo su -`** | `/root` | `/root` | `/root/.bashrc` | Older idiom; behaves similarly to `sudo -i` but more verbose. |

> **Note — Practical Trap: Why `sudo -H` Matters**  
> If you run `sudo -s` (or `sudo npm install -g ...` / `sudo pip install ...`) while `$HOME` still points to `/home/akihiro`, tools can create **`root:root`-owned files inside `~/.cache/` or `~/.npm/`** in your personal home directory! Later, running tools as your normal user crashes with `Permission denied`.  
> Whenever you want to stay in your current folder without polluting your personal home directory, use **`sudo -H -s`** (`-H` = `--set-home`).

When finished in a `root` shell, press **`Ctrl + D`** (or type `exit`) immediately to return to your normal user.

---

## 3. The Three Permission Tiers: Who Gets What?

Running `ls -l` reveals a 10-character permission string on the left:

```text
-rwxr-xr-x  1  akihiro  developers  4096  Oct 25 21:00  script.sh
┬───┴───┴───
│ 1   2   3
│
└─ File type (- = regular file, d = directory)
```

After the first character, the 9 permission bits split into **three groups of three**:

1. **Owner / User (`u`):** Who owns the file (`akihiro` above)
2. **Group (`g`):** Which team/group owns it (`developers` above)
3. **Others (`o`):** Everyone else on the system

Each tier has three permissions:
- **`r`** (Read): View file contents / list directory entries
- **`w`** (Write): Modify or delete files / create entries in a directory
- **`x`** (Execute): Run as a program/script, or `cd` into a directory

---

## 4. The Core Secret of `chmod`: Binary Switches & Octal (0–7)

Why do we pass numbers like `755` or `644` to `chmod`?
Because **`r`, `w`, and `x` are three independent binary ON/OFF switches**!

### Three Switches and Their Bit Weights

In binary, ON is `1` and OFF is `0`:

![3-bit binary ON/OFF switches mapped to octal digits 0-7](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch04-chmod-binary-octal.png)

- **`r` (Read):** Most significant bit (`2^2` = **4**)
- **`w` (Write):** Middle bit (`2^1` = **2**)
- **`x` (Execute):** Least significant bit (`2^0` = **1**)

### Complete Binary-to-Octal Table (0–7)

With 3 ON/OFF switches, there are `2^3 = 8` possible combinations — matching **octal digits `0` through `7`**:

| Symbolic | Binary (Switches) | Sum (`4 + 2 + 1`) | Octal Digit | Granted Permissions |
| :---: | :---: | :---: | :---: | :--- |
| **`---`** | `0 0 0` | 0 + 0 + 0 | **0** | **No permissions** |
| **`--x`** | `0 0 1` | 0 + 0 + 1 | **1** | Execute only |
| **`-w-`** | `0 1 0` | 0 + 2 + 0 | **2** | Write only |
| **`-wx`** | `0 1 1` | 0 + 2 + 1 | **3** | Write + Execute |
| **`r--`** | `1 0 0` | 4 + 0 + 0 | **4** | **Read only** |
| **`r-x`** | `1 0 1` | 4 + 0 + 1 | **5** | **Read + Execute** |
| **`rw-`** | `1 1 0` | 4 + 2 + 0 | **6** | **Read + Write** |
| **`rwx`** | `1 1 1` | 4 + 2 + 1 | **7** | **Full permissions (Read, Write, Execute)** |

So `chmod 755` simply places the three octal totals side by side:

```text
         Owner (u)       Group (g)       Others (o)
         r w x           r - x           r - x
Binary:  1 1 1           1 0 1           1 0 1
Math:    4 + 2 + 1       4 + 0 + 1       4 + 0 + 1
Octal:       7               5               5
```

---

## 5. The 3 Permission Patterns You'll Use Daily

### 1. `chmod 755` (Scripts & Public Directories)
- Owner has full access (`7`); group and others can read and execute (`5`).
- Standard for executable shell scripts and web-served directories.

### 2. `chmod 644` (Config Files & Documents)
- Owner can read and write (`6`); everyone else can only read (`4`).
- Standard for `.conf`, `.txt`, `.md`, and non-executable files.

### 3. `chmod 600` / `chmod 400` (SSH Private Keys & Secrets)
- **Only the owner** has read/write (`600`) or read-only (`400`) access; group and others have zero access (`00`).
- SSH refuses to use a private key (`~/.ssh/id_rsa`) unless its permissions are `600` or stricter!

> **Warning — Never Just Run `chmod 777`!**  
> `777` (`rwxrwxrwx`) lets *any* local user overwrite, delete, or execute the file. Treat `chmod 777` as strictly off-limits in real systems.

---

## 6. Numeric vs. Symbolic Mode: `chmod +x` vs. `chmod u+x`

Besides numeric (octal) mode, `chmod` supports **symbolic mode** to add or remove individual permissions: `[who][operator][permissions]`.

- **Who:** `u` (User/Owner), `g` (Group), `o` (Others), `a` (All)
- **Operator:** `+` (add), `-` (remove), `=` (set exact)
- **Permissions:** `r`, `w`, `x`

### Why `chmod u+x` Is Safer Than `chmod +x`

| Command | Who Receives `x`? | Security Behavior |
| :--- | :--- | :--- |
| **`chmod +x script.sh`** | **All tiers (affected by `umask`)** | Omitting `u/g/o` can grant execute permission to group and others too. |
| **`chmod u+x script.sh`** | **Owner (you) only** | **[Recommended — Least Privilege]** Grants execute only to you, leaving group and others untouched. |

> **Note — Principle of Least Privilege:**  
> On shared servers, using `chmod u+x` ensures only you can run your personal or in-progress scripts.

---

## 7. Four-Digit Permissions: Special Bits & `/tmp` (`1777`)

Sometimes you see 4-digit permissions like `1777` or `4755`. That extra leading digit controls **special permission bits**:

![4-digit numeric permissions structure showing Special, Owner, Group, and Others](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch04-four-digit-permissions.png)

| Special Bit | Octal | Symbol | Purpose |
| :--- | :---: | :---: | :--- |
| **SUID** (Set User ID) | **`4`** | `s` | Runs the executable with the **file owner's** privileges (e.g., `passwd` updating `/etc/shadow`). |
| **SGID** (Set Group ID) | **`2`** | `s` | Runs with the file group's privileges, or makes new files in a folder inherit the folder's group. |
| **Sticky Bit** | **`1`** | **`t`** | **Anyone can create files in the directory, but only the file's owner (or `root`) can delete/rename it.** |

### Why `/tmp` Is Safe Even Though Everyone Can Write to It

```bash
$ ls -ld /tmp
drwxrwxrwt 15 root root 4096 Oct 25 21:00 /tmp
```

Notice the trailing **`t`** instead of `x` — that is the **Sticky Bit (`1777`)**. Without it, User B could delete User A's temp files in `/tmp`. With the Sticky Bit enabled, shared convenience and protection against accidental/malicious deletion coexist.

---

## Chapter 4 Summary

1. **Ubuntu Privilege Model:** `root` login is locked; regular users elevate via `sudo` (use `sudo -i` for a clean root login shell, or `sudo -H -s` to preserve `pwd` without polluting `$HOME`).
2. **Binary Switches:** `r` (`4`), `w` (`2`), `x` (`1`) are independent ON/OFF switches whose sums form octal digits `0–7`.
3. **Least Privilege:** Prefer `chmod u+x` over `chmod +x`, and avoid `chmod 777`.
4. **Sticky Bit (`1777`):** The `t` on `/tmp` lets everyone write files while preventing others from deleting your files.

In Chapter 5, we will master the flow of data in Linux: file descriptors, I/O redirection (`>`, `2> /dev/null`, `2>&1`), pipelines (`|`), and task automation with `cron`.

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
