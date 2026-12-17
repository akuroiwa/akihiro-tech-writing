---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 1): Panic-Free Basics & History Management'
description: 'Master essential Linux terminal escape shortcuts (Ctrl+C, Ctrl+D, Ctrl+Z/fg), directory navigation (cd -, mkdir -p, cp -rf), and history superpowers (Ctrl+R, sudo !!, !$ vs $_, Alt+.).'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5273356
date: '2026-12-17T15:51:49Z'
---

What scares terminal beginners the most is getting stuck: **"text keeps scrolling nonstop," "the keyboard doesn't seem to respond," or "I can't get back to the prompt."**

In this chapter, you will learn the terminal's emergency escape hatches so you can stay calm in any situation, along with history shortcuts that dramatically accelerate command-line work and core file/directory manipulation rules.

### Chapter 1 Demo Video (~3m50s / No Audio, EN & JA Subtitles)

{% youtube eZd3-S_IY3Q %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. Emergency Escape: `Ctrl + C` vs. `Ctrl + D`

When a terminal stops responding, beginners reach for `Ctrl + C`, but it is essential to understand how it differs from `Ctrl + D`.

![Comparison between Ctrl+C (SIGINT) and Ctrl+D (EOF)](./images/ch01-ctrl-c-vs-ctrl-d.png)

### 1. `Ctrl + C`: Force-Interrupt the Running Process (`SIGINT`)
- **Role:** Sends the **`SIGINT` (Signal Interrupt)** signal to whatever program is currently running in the foreground, telling it to abort immediately.
- **When to use it:**
  - Stopping a continuous log watch (`tail -f`) or a stalled download.
  - Breaking out of an infinite loop or runaway script.
  - Discarding a long mistyped command line and getting a fresh prompt.

### 2. `Ctrl + D`: Signal End of Input (`EOF`) and Close Cleanly
- **Role:** Sends **EOF (End Of File)**, telling the program or shell "there is no more input coming."
- **When to use it:**
  - At an idle shell prompt, `Ctrl + D` tells the shell you are done and **cleanly logs out** (closing the terminal window or SSH session, just like typing `exit`).
  - Finishing standard keyboard input when reading with `cat`.

> **Memory Tip:**  
> - **`Ctrl + C`** = **C**ancel (abort current work)  
> - **`Ctrl + D`** = **D**one (input complete / exit)

---

## 2. Suspend and Resume: `Ctrl + Z` and `fg`

Have you ever meant to press `Ctrl + C`, accidentally hit `Ctrl + Z` instead, and panicked when `[1]+ Stopped ...` appeared?

```bash
$ nano test.txt
# Accidentally press Ctrl + Z here
[1]+  Stopped                 nano test.txt
$
```

### `Ctrl + Z` Means "Suspend," Not "Exit"
- `Ctrl + Z` sends `SIGTSTP`, **pausing (suspending)** the foreground program in the background rather than terminating it.
- The program is still alive in memory, waiting to resume.

### Bring It Back with `fg` (Foreground)
To return the suspended program to your screen, run **`fg`**:

```bash
$ fg
# Your nano editing session comes right back!
```

Once you know this, it becomes a handy workflow trick: press `Ctrl + Z` while editing a config file, run a quick check in the shell, and type `fg` to jump straight back into your editor.

---

## 3. Directory Navigation (`cd`) and Path Rules

Moving around the filesystem is second nature in the terminal.

```bash
$ pwd
/home/akihiro/project/src
```

### 1. Essential `cd` Shortcuts
- **`cd`** or **`cd ~`** (Return home):
  - Running `cd` with no arguments jumps straight back to your home directory (`/home/username`) from anywhere.
- **`cd ..`** (Move up):
  - Moves up one level to the parent directory (e.g., from `src` to `project`).
- **`cd -`** (Jump to previous directory):
  - **One of the best everyday time-savers.** Instantly toggles back to whichever directory you were in right before. Run `cd -` again to bounce back and forth between two distant directories.

### 2. Relative vs. Absolute Paths and `.`
When passing paths as arguments, you have two formats:
- **Absolute path:** Starts from root (`/`) or home (`~`), e.g., `/var/log/syslog`, `~/memo.txt`.
- **Relative path:** Relative to your current working directory:
  - **`.` (single dot):** The current directory itself.
  - **`..` (double dot):** One directory up (parent).

```bash
# Copy foo.txt from the parent directory into the current directory (.)
$ cp ../foo.txt .
```

### 3. Deep Directory Creation (`mkdir -p`) and Recursive Copy (`cp -rf`)
Create nested directories in one shot with **`mkdir -p`** (`--parents`):

```bash
# Create the full path even if parent directories do not exist yet
$ mkdir -p foo/bar/baz
```

Normally `mkdir foo/bar/baz` fails if `foo/bar` doesn't exist. With **`-p`**, all missing parent directories are created automatically, and no error is thrown if they already exist.

To duplicate an entire directory tree elsewhere, **`cp -rf`** is standard:

```bash
# Copy foo/bar/baz recursively into backup/
$ cp -rf foo backup/
```

- **`-r` (recursive):** Copies directories and all nested subdirectories/files.
- **`-f` (force):** Overwrites existing destination files without asking for confirmation.

While indispensable in automated scripts, `-f` can silently overwrite important files if you mistype a path — always double-check your destination.

### 4. Watch Out for Trailing Slashes (`/`)
When copying (`cp`) or syncing (`rsync`), **whether you include a trailing `/` on directory paths can change the outcome**:

```bash
$ cp -rf $HOME/foo ~/bar/
$ cp -rf $HOME/foo ~/bar
```

- If `~/bar` **already exists**:
  - Both commands place `foo` inside `bar` as `~/bar/foo`.
- If `~/bar` **does NOT exist yet**:
  - `cp -rf $HOME/foo ~/bar` (no trailing slash) copies `foo` **and renames the copied directory to `bar`** (`~/bar` becomes a copy of `foo`).
- With **`rsync`**, the difference is even sharper: `rsync -av src/ dst/` copies the *contents* of `src` directly into `dst/`, whereas `rsync -av src dst/` creates `dst/src/`. Be deliberate with trailing slashes!

---

## 4. Renaming (`mv`), Hidden Files (`.*`), and Backups (`*~`)

### 1. `mv` Handles Both Moving and Renaming
Linux doesn't use a separate everyday `rename` command for single files; **`mv` (Move)** does both.

```bash
# Rename old_name.txt to new_name.txt
$ mv old_name.txt new_name.txt
```

Under the hood, a filename is just a label pointing to underlying data. Moving a file to another directory and renaming it in the same directory are both just relabeling operations to the OS.

### 2. Files Starting with a Dot (`.*`): Hidden Files
Some files don't show up when you run plain `ls` — files and folders starting with **`.`** (like `.bashrc`, `.profile`, `.git/`).
These are mostly configuration files hidden by default so everyday file listings stay uncluttered. Use **`-a`** (`--all`) to see them:

```bash
$ ls -a
.  ..  .bashrc  .profile  .git  memo.txt
```

### 3. Files Ending with a Tilde (`*~`): Editor Backups
Ever noticed mysterious files like `config.txt~` or `#config.txt#`?
Editors like **GNU Emacs, nano, and gedit** automatically save the previous version of a file with a `~` suffix before overwriting it. If you accidentally delete content and hit save, you can recover from the `~` backup.

---

## 5. Clearing the Screen and Searching Command History

### 1. Clean Up the Screen: `Ctrl + L` vs. `clear`
- **`Ctrl + L`:** Instantly clears the screen and moves your prompt to the top **without erasing whatever command you are currently typing**.
- **`clear`:** Runs a command that scrolls/clears the terminal viewport.

### 2. Lightning-Fast History Search: `Ctrl + R`
Press **`Ctrl + R`** to interactively search your past command history:

```bash
# 1. Press Ctrl + R
(reverse-i-search)`':

# 2. Type part of the command you want (e.g., "doc")
(reverse-i-search)`doc': docker run -it --rm ubuntu:24.04 bash

# 3. Press [Enter] to run immediately, or [Right Arrow] to edit first
```

To cancel the search and return to an empty prompt, press **`Ctrl + C`**.

---

## 6. History Superpowers: `history` and `!` Expansion

Previously typed commands are saved and can be inspected with **`history`**:

```bash
$ history | tail -n 5
  501  cd /var/log
  502  ls -la
  503  systemctl restart nginx
  504  cat syslog
  505  history
```

### 1. Everyday Hero: `sudo !!` (Retry with Privileges)

```bash
$ systemctl restart nginx
Failed to restart nginx.service: Access denied

# Now type "sudo !!"
$ sudo !!
sudo systemctl restart nginx
[sudo] password for akihiro:
# Executed as root without retyping a single word!
```

`!!` expands to **the entire previous command**.

### 2. Reusing the Last Argument: `!$`, `$_`, and `Alt + .`
Frequently you create a directory and immediately `cd` into it, or inspect a file and then edit it. Don't retype long paths!

#### Method 1: Separate line -> `!$` (History Expansion)

```bash
$ ls -l /var/log/nginx/access.log
$ less !$
# Expands to: less /var/log/nginx/access.log
```

`!$` expands to the last argument of the previous history line.

#### Method 2: Same line (`&&`) or scripts -> `$_` (Special Parameter)

```bash
$ mkdir -p my_new_project && cd "$_"
```

> **Warning — Never Use `!$` on the Same Line!**  
> Writing `mkdir testdir && cd !$` does NOT work as expected!  
> History expansion (`!$`) is evaluated *before* the shell runs the line, so `!$` resolves to the last argument of the **previous line**, not `testdir`!  
> Whenever chaining commands on the same line with `&&`, use Bash's special variable **`$_`** (which holds the last argument of the preceding executed command).

#### Method 3: Visual Preview Before Running -> `Alt + .` (or `Esc` then `.`)
If you want to *see* what gets inserted before pressing Enter, **`Alt + .`** is safest:
- Type `vim ` and press `Alt + .` -> pastes the previous command's last argument right at your cursor.
- Keep pressing `Alt + .` repeatedly to cycle backward through older commands' last arguments.

### 3. Selecting Specific Arguments & Past Commands
- **`!^`**: First argument of the previous command
- **`!:2`**: Second argument of the previous command
- **`!*`**: All arguments of the previous command
- **`!git`**: Re-run the most recent command starting with `git`
- **`!503`**: Re-run command `#503` from `history`

---

## Chapter 1 Cheat Sheet

| Action | Shortcut / Command | What It Does |
| :--- | :--- | :--- |
| **Force Abort** | **`Ctrl + C`** | Interrupt running process (`SIGINT`) |
| **Clean Exit** | **`Ctrl + D`** | Send `EOF` / log out of shell |
| **Suspend / Resume** | **`Ctrl + Z`** -> **`fg`** | Pause process in background, bring back later |
| **Navigate** | **`cd`** / **`cd ~`** | Jump back to home directory |
| | **`cd ..`** | Move up one directory |
| | **`cd -`** | Toggle back to the previous directory |
| **Paths & Files** | **`cp ../foo.txt .`** | Copy using `.` (current directory) |
| | **`mv old.txt new.txt`** | Rename a file |
| **History** | **`sudo !!`** | Re-run last command with `sudo` |
| | **`!$`** | Last argument of previous line (next line) |
| | **`$_`** | Last argument of preceding command (same line with `&&`) |
| | **`Alt + .`** | Insert last argument interactively (tap to cycle) |
| **Search** | **`Ctrl + R`** | Reverse incremental history search |

In Chapter 2, we will untangle commonly confused command pairs (`df` vs `du`, `find` vs `locate`, `cat` vs `less`) and map out Linux's standard directory structure (FHS).

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
