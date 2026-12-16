---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 0): Before Opening the Terminal'
description: 'An introduction to Ubuntu Linux shells (/bin/sh dash vs bash), command syntax (commands, options/flags, arguments), Tab completion, and man/info manuals.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5223509
date: '2026-12-16T14:20:10Z'
---

The "terminal" — a black screen with blinking green or white text.
In modern software development, cloud operations, and server administration, mastering shell commands is an indispensable foundational skill.

Moreover, with the rise of **AI coding agents (such as Google's Antigravity CLI and other autonomous coding tools)**, understanding the shell has become more important than ever.
How can an AI agent autonomously handle complex tasks like editing code, running tests, installing packages, and managing Git branches?
Because these agents typically carry an internal **Shell Command Execution Tool (Bash / Shell Execution Tool)** (on Linux and similar environments), issuing shell commands directly to the OS and reading `stdout` and `stderr` to decide their next move.
In other words, shell commands are no longer just a tool for manual typing — they are a **shared language for understanding what an AI agent is doing behind the scenes and pair-programming safely**.

Yet many introductory tutorials focus solely on memorizing command lists and flags. As a result, beginners are often left wondering:

- "When the screen freezes and stops responding, how do I exit safely?"
- "When I get `Permission denied`, I just slapped `sudo` in front of it without really knowing why."
- "There are multiple commands that look similar (`df` vs `du`, `kill` vs `pkill`) — which one should I use?"

This series is not just a command dictionary. It is a practical guide designed to teach **why** a command works, **what the OS is doing under the hood**, and **how to recover on your own** when things go wrong.

> **Companion Japanese Edition:** This series is the English adaptation of the Zenn Book [*実務で迷わない！Ubuntuシェル＆コマンドライン入門*](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial).

---

## 1. Target Environment: Why Standardize on Ubuntu?

All explanations and demonstrations in this series assume **Ubuntu**, one of the most widely used Linux distributions in the world.

Whether you are working on cloud VPS instances (AWS, GCP, etc.), Docker containers, or WSL2 (Windows Subsystem for Linux), the vast majority of Linux environments encountered in modern development are Ubuntu (or its parent, Debian).
Because package managers and default configuration files vary subtly across distributions, focusing specifically on Ubuntu lets us eliminate ambiguity and provide concrete, reproducible guidance.

---

## 2. What Is a Shell? `/bin/sh` (`dash`) vs. `bash`

When you open a terminal, the program that interprets the characters you type and translates them for the Linux kernel (the heart of the OS) is called a **Shell**.

On Ubuntu, there is a crucial distinction every beginner should know right away: **the shell you interact with in your terminal is NOT the same as the system's default script shell.**

### Coexistence of Two Shells on Ubuntu

![Comparison between /bin/bash interactive shell and /bin/dash system shell](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch00-shell-comparison.png)

1. **Interactive Shell: `bash` (Bourne Again Shell)**
   - This is the default shell running when you open a terminal and type commands interactively.
   - It provides rich human-friendly features such as command history search, Tab completion, and colored output.

2. **System Standard Shell: `dash` (Debian Almquist Shell)**
   - To speed up system boot times, Ubuntu links `/bin/sh` to `dash`, an ultra-lightweight POSIX-compliant shell.
   - `dash` starts up blazingly fast and uses very little memory, but it lacks `bash`-specific extensions (known as *bashisms*), such as arrays or `[[ ... ]]` conditional syntax.

> **Warning — Always Use `#!/bin/bash` in Your Shell Scripts!**  
> If you write `#!/bin/sh` on the first line (the *shebang*) of a script out of habit, Ubuntu executes it with `dash`. If your script uses any `bash`-only syntax, you will hit a puzzling bug where **commands work in your interactive terminal, yet fail with a syntax error when run as a script**.  
> Make it a habit to start your scripts with **`#!/bin/bash`**.

---

## 3. Anatomy of a Command: Command, Options/Flags, and Arguments

Every line you type in the terminal follows a clear grammar, much like a sentence in English.

Consider this command:

```bash
ls -la /var/log
```

It breaks down into three parts:

```text
ls          -la                 /var/log
──          ───                 ────────
Command     Option (Flag)       Argument (Operand)
[Verb]      [Adverb / Modifier] [Object]
```

### 1. Command: What to Do? [Verb]
- The name of the program itself.
- Examples: `ls` (list), `cp` (copy), `rm` (remove).

### 2. Option / Flag: How to Run It? [Adverb]
- Switches that fine-tune behavior or enable extra features, prefixed with hyphens (`-` or `--`).
- **Short Form (Short Option / Short Flag)**:
  - A single hyphen followed by one letter (e.g., `-l`, `-a`).
  - Multiple short flags can be bundled together: `-l -a` works identically to `-la` or `-al`.
- **Long Form (Long Option / Long Flag)**:
  - Two hyphens followed by a descriptive word (e.g., `--all`, `--human-readable`).
  - Very useful in shell scripts to keep code self-documenting when you revisit it later.

> **Note — Deep Dive: "Option" vs. "Flag"**  
> Engineers often use "option" and "flag" interchangeably, though formal specifications (POSIX / GNU conventions) and everyday usage distinguish them slightly:
> 1. **The `-` and `--` Symbols:** Formally called the *Option Prefix* or *Option Delimiter*.
> 2. **Original Meaning of "Flag":** Just like a boolean flag variable in code, a flag is an argument-less switch toggled ON/OFF (True/False) solely by its presence (e.g., `-a` in `ls -a` toggles hidden files).
> 3. **Options Taking Values:** Some options require an extra value (e.g., `head -n 5 file.txt`). Formally, these are options that take an *option-argument*.
> 4. **Everyday Usage:** In daily engineering and languages like Go (`flag` package) or Python (`argparse`), `-x` is widely called a **short flag** and `--xxx` a **long flag**.
>
> Throughout this guide, we generally refer to boolean ON/OFF switches as **flags** and the broader family (including value-taking modifiers) as **options**.

### 3. Argument (Operand): What to Act On? [Object]
- The file path, directory, URL, or string the command operates on.
- Examples: `memo.txt` in `cat memo.txt`, or `project` in `mkdir project`.
- You can pass multiple space-separated arguments (e.g., `cp source.txt backup.txt`).

---

## 4. Cut Typing by 90%: Tab Autocompletion

One of the most common beginner mistakes is typing long command or file names character by character — and making typos.
Experienced engineers rarely type full names manually. They let the **Tab** key do the work.

- **Autocomplete (Press `Tab` once):**
  - If only one candidate matches what you have typed so far, the shell fills in the rest instantly.
  - Example: Type `cd /va` and press `Tab` -> automatically expands to `cd /var/`.
- **List Candidates (Press `Tab` twice):**
  - If multiple files or subcommands share the same prefix, pressing `Tab` twice quickly prints all matching candidates.
  - Example: Type `systemctl res` and press `Tab` twice -> lists `restart`, `reset-failed`, etc.

Beyond speed, Tab completion serves as **real-time typo detection**: if pressing `Tab` does not complete your path, that file or command probably does not exist where you think it does.

---

## 5. Looking Things Up Locally: `man` and `info`

Before turning to web search, check the authoritative manuals built right into Ubuntu.

### 1. `man` Pages and Section Numbers

```bash
$ man ls
```

This opens the manual pager (press `q` to quit, `/` to search).

A key concept here is **section numbers**. Linux manuals are organized into numbered sections by topic:

| Section | Contents | Examples |
| :---: | :--- | :--- |
| **1** | **User commands (executables)** | `ls(1)`, `cp(1)`, `crontab(1)` |
| **2** | System calls (kernel functions) | `open(2)`, `fork(2)`, `chmod(2)` |
| **3** | C standard library functions | `printf(3)`, `malloc(3)` |
| **5** | **File formats and config syntax** | `/etc/passwd(5)`, `crontab(5)` |
| **8** | **System administration commands (daemons, etc.)** | `nginx(8)`, `sshd(8)`, `ufw(8)` |

> **Note — Disambiguating Shared Names with Section Numbers**  
> For example, `crontab` has two separate manuals: one for the command itself and one for the configuration file syntax:
> - `man 1 crontab` : How to run the `crontab` command
> - `man 5 crontab` : The `* * * * *` configuration file format specification
>
> Passing the section number jumps straight to the page you actually need.

### 2. `info` and Its Deep Connection to GNU Emacs

GNU tools (Bash, coreutils, GCC, etc.) often provide even richer, structured documentation via the **`info`** command:

```bash
$ info coreutils
```

Interestingly, the `info` system is closely tied to **GNU Emacs**.
GNU founder Richard Stallman originally built a hypertext documentation browser (`info` mode) inside Emacs and later spun it out into the standalone `info` terminal viewer. As a result, `info` navigation keys (`Enter` to follow a node link, `u` to go up, `n` for next) match Emacs conventions.

---

## 6. How to Follow This Guide & Video Demonstrations

Each chapter in this series focuses on one practical theme so you can learn step by step.

Every chapter comes with a **short silent video demonstration on YouTube (with English and Japanese CC subtitles)**. Watching the terminal screen react in real time alongside the text and diagrams makes it much easier to build intuition.

### Chapter 0 Demo Video (Tab Completion & `man` Sections)

{% youtube ot5FYxgKHS4 %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

### Full Series Video Playlist
- [Practical Ubuntu Linux CLI & Shell Guide (English Playlist)](https://www.youtube.com/playlist?list=PLb-nH-iXrp7A)

Let's move on to Chapter 1, where we learn how to escape a frozen terminal safely and speed up everyday navigation and history reuse.
