---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 6): Shell Scripts, Env Vars, & Package Management'
description: 'Write your own Bash scripts and Python argparse CLIs, build stable box-drawing & Braille spinners, understand PATH security (./ vs ~/.local/bin), single vs double quotes, PS1 customization, mkcd, curl vs wget, and apt vs snap.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5223518
date: '2026-12-24T16:34:48Z'
---

Once you know the command-line basics, the next big leap is **bundling sequences of commands into reusable scripts and building your own tools**.

A shell script isn't an intimidating programming mystery — it is simply a **small piece of software you run from the command line**.

In this chapter, you will learn how to write and execute shell scripts, why `./` is required for security, how to write conditionals, arrays, smooth terminal spinners (plus upgrading to Python's `argparse`), quoting rules (`'...'` vs `"..."`), customizing `$PS1`, Ubuntu's built-in `~/.local/bin` PATH setup, and managing packages with `apt` and `snap`.

### Chapter 6 Demo Video (~2m / No Audio, EN & JA Subtitles)

{% youtube m-ttzFiYYpY %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. Creating and Running Your Own Shell Script

Let's automate a quick system status report:

```bash
#!/bin/bash
# Line 1 is the Shebang: tells the OS which interpreter runs this script.

echo "=== System Information Report ==="
echo "Current time: $(date)"
echo "Logged-in user: $(whoami)"
echo "Disk space:"
df -h /
```

Save this as `sysinfo.sh` and try running it immediately — you'll hit an error:

```bash
$ ./sysinfo.sh
bash: ./sysinfo.sh: Permission denied
```

- **Why:** Newly created files do not have execute permission (`x`) enabled (Ch. 4).
- **Fix:** Run **`chmod u+x sysinfo.sh`** (following the Principle of Least Privilege so only you have execute permission):

```bash
$ chmod u+x sysinfo.sh
$ ./sysinfo.sh
=== System Information Report ===
Current time: Sun Oct 25 ...
```

---

## 2. Leveling Up Scripts: Conditionals, Arrays, & Animations

### 1. Conditionals (`if`) and What `[` Actually Is

```bash
#!/bin/bash

TARGET_FILE="/etc/nginx/nginx.conf"

if [ -f "$TARGET_FILE" ]; then
    echo "OK: Found $TARGET_FILE."
else
    echo "ERROR: File does not exist!" >&2
    exit 1
fi
```

> **Note — Trivia: `[` Is Actually a Command, Not Just Syntax!**  
> In Bash, `[` is not mere punctuation — it is a real command (either a shell builtin or `/usr/bin/[`, equivalent to `test`). Run `type [` and you'll see `[ is a shell builtin`.  
> That's why **spaces around `[` and before `]` are mandatory**: the shell needs whitespace to separate the command name `[` from its arguments and closing `]` token!

### 2. Arrays and `for` Loops

```bash
#!/bin/bash

# Define an array (space-separated, NOT comma-separated)
SERVERS=("web01.example.com" "web02.example.com" "db01.example.com")

echo "Server count: ${#SERVERS[@]}"

for server in "${SERVERS[@]}"; do
    echo "Testing connection: $server ..."
    ping -c 1 "$server" > /dev/null 2>&1 && echo "  -> Alive!" || echo "  -> No response!"
done
```

### 3. Terminal Animations: Box-Drawing & Braille Spinners

To show progress without spamming newlines, overwrite characters in place using `\b` (backspace) or `\r` (carriage return). Here is a dual-mode spinner supporting a `--braille` / `-b` flag:

```bash
#!/bin/bash

if [ "$1" = "--braille" ] || [ "$1" = "-b" ]; then
    # Braille pattern (smooth circular rotation)
    SPIN=('⠋' '⠙' '⠹' '⠸' '⠼' '⠴' '⠦' '⠧' '⠇' '⠏')
    TYPE="Braille"
else
    # Box-drawing characters (rock-solid center alignment)
    SPIN=('│' '╱' '╌' '╲')
    TYPE="Box-drawing"
fi

echo -n "Processing (${TYPE})... "

for i in {1..20}; do
    for s in "${SPIN[@]}"; do
        echo -ne "\b$s"    # Move back 1 char and overwrite
        sleep 0.1
    done
done
echo -e "\bDone!"
```

```bash
# Default box-drawing spinner
$ ./spinner.sh

# Smooth Braille spinner
$ ./spinner.sh --braille
```

> **Note — Typography Aesthetics: Why Box-Drawing Characters Beat Hyphens (`-`)**  
> Classic ASCII spinners use `('\' '|' '/' '-')`, but in most monospace fonts a hyphen `-` sits low and narrow, making fast animations appear to jitter vertically.  
> Unicode **Box-drawing characters (`│`, `╱`, `╌`, `╲`)** are designed with uniform centering inside monospace cells, keeping rotation rock-steady. Modern CLIs (like Node's `ora` or Rust's `indicatif`) take this even further with Unicode **Braille Patterns (`⠋ ⠙ ...`)**.

> **Note — Going Further: Real Option Parsing with Python's `argparse`**  
> Checking `$1` works for one flag, but once your CLI needs multiple flags in any order, integer arguments, validation, and auto-generated `--help`, switching to **Python's standard `argparse` module** is far cleaner than complex Bash `getopts` boilerplate.  
> Save this complete standalone example as `spinner.py` and try it right away:
>
> ```python
> #!/usr/bin/env python3
> """
> spinner.py - Terminal spinner animation CLI (Python argparse example)
> """
>
> import argparse
> import sys
> import time
>
>
> def main():
>     parser = argparse.ArgumentParser(
>         description="Demo CLI tool displaying a smooth terminal spinner"
>     )
>     # Boolean ON/OFF flag (short -b and long --braille)
>     parser.add_argument(
>         "-b",
>         "--braille",
>         action="store_true",
>         help="Use Braille spinner pattern (default: box-drawing)",
>     )
>     # Option taking an integer value
>     parser.add_argument(
>         "-c",
>         "--count",
>         type=int,
>         default=20,
>         help="Number of animation loops (default: 20)",
>     )
>     args = parser.parse_args()
>
>     if args.braille:
>         spin = ["⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"]
>         spin_type = "Braille"
>     else:
>         spin = ["│", "╱", "╌", "╲"]
>         spin_type = "Box-drawing"
>
>     sys.stdout.write(f"Processing ({spin_type})... ")
>     sys.stdout.flush()
>
>     for _ in range(args.count):
>         for s in spin:
>             sys.stdout.write(f"\b{s}")
>             sys.stdout.flush()
>             time.sleep(0.08)
>
>     print("\bDone!")
>
>
> if __name__ == "__main__":
>     main()
> ```
>
> ```bash
> $ python3 spinner.py
> $ python3 spinner.py -b -c 10
> $ python3 spinner.py --help
> ```

#### Growing Progress Bar (`=`)

```bash
#!/bin/bash

echo -n "Progress: ["
for i in {1..20}; do
    echo -n "="
    sleep 0.1
done
echo "] 100% Done!"
```

---

## 3. Why Do You Need `./` to Run Local Scripts?

Why do `ls` and `cat` work by name alone, while your own script requires `./sysinfo.sh`?
The answer lies in **`$PATH`** and **security**:

![How $PATH lookup vs explicit ./ execution works](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch06-path-execution.png)

### Why Current Directory (`.`) Is Excluded from `$PATH`
- When you type a bare command name, the shell searches only directories listed in `$PATH` (like `/usr/bin`).
- **The current directory (`.`) is intentionally omitted** to prevent Trojan-horse attacks: if someone dropped a malicious script named `ls` into a shared directory like `/tmp`, typing `ls` there would otherwise hijack the real `/usr/bin/ls`.
- Prefixing `./` explicitly tells the shell: *"Run the file inside my current directory (`.`)."*

---

## 4. Ubuntu's Elegant Design: Auto-Configured `~/bin` and `~/.local/bin`

Avoid the beginner anti-pattern of dumping personal scripts into `/usr/bin/` with `sudo`, which can clash with `apt` packages.
Instead, inspect Ubuntu's default **`~/.profile`**:

```bash
# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/.local/bin" ] ; then
    PATH="$HOME/.local/bin:$PATH"
fi
```

Ubuntu automatically adds `~/bin` and `~/.local/bin` to your `$PATH` if those directories exist!

```bash
# 1. Create your personal bin folder
$ mkdir -p ~/.local/bin

# 2. Move your script there (drop the .sh extension if you like)
$ cp sysinfo.sh ~/.local/bin/sysinfo

# 3. Re-login (or run: source ~/.profile)
$ sysinfo
# Runs from anywhere without ./ and without touching system folders!
```

---

## 5. Quoting Rules, Environment Variables, `PS1`, and Custom Functions

### 1. Single Quotes (`'...'`) vs. Double Quotes (`"..."`)

Understanding when the shell expands variables is critical:

```bash
$ FRUIT="Apple"

# 1. Double quotes ("..."): allows variable expansion
$ echo "My favorite fruit is $FRUIT"
My favorite fruit is Apple

# 2. Single quotes ('...'): disables ALL expansion (literal string)
$ echo 'My favorite fruit is $FRUIT'
My favorite fruit is $FRUIT
```

| Quoting | Variable Expansion (`$VAR`) | Command Substitution (`$(...)`) | Preserves Spaces | Best Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **Double Quotes `""`** | **Expanded** | **Executed & expanded** | Single argument | Text with variables, file paths with spaces |
| **Single Quotes `''`** | **Literal (not expanded)** | **Literal (not expanded)** | Single argument | Regexes, literal strings, `PS1` definitions |
| **Unquoted** | Expanded | Executed & expanded | **Splits on whitespace!** | Simple single-word values |

> **Warning — Golden Rule: Always Double-Quote Variables (`"$VAR"`)!**  
> If `$FILE` contains `My Document.pdf`, writing unquoted `cat $FILE` splits it into two separate arguments (`My` and `Document.pdf`) and fails. Always wrap variable expansions in double quotes (`"$FILE"`) to prevent word splitting.

### 2. Inspecting and Exporting Environment Variables

```bash
$ echo $USER    # Current username (e.g., akihiro)
$ echo $HOME    # Home directory path (e.g., /home/akihiro)
$ echo $PATH    # Executable search directories

$ printenv      # List all environment variables (or printenv PATH)

# Temporary export (lasts until terminal closes)
$ export MY_PROJECT="/home/akihiro/develop"
$ cd "$MY_PROJECT"
```

### 3. Practical Example: Shortening a Long Prompt with `PS1`

Long default prompts eat up half your terminal width during demos, screen sharing, or deep folder work:

```text
akihiro@akihiro-Lenovo-ideapad-330-15IKB:~/Documents/develop/git/akuroiwa/tutorial$
```

The left-hand prompt is controlled by **`PS1` (Prompt String 1)**:

```bash
$ export PS1='alice@wonderland:\w\$ '
alice@wonderland:~$
```

Common Bash prompt escape sequences:

| Escape | Expands To | Example |
| :---: | :--- | :--- |
| **`\u`** | Current username | `alice` |
| **`\h`** | Short hostname | `wonderland` |
| **`\w`** | Full current path (`~` for home) | `~` or `~/project` |
| **`\W`** | Basename of current folder only | `tutorial` |
| **`\$`** | `$` for regular user, `#` for `root` | `$` |

> **Note — Why `PS1` Must Use Single Quotes (`'...'`)**  
> Notice we wrote `export PS1='...'`, NOT `"..."`. If you used double quotes with `$()` or certain expansions, they would evaluate once at `export` time instead of dynamically on every prompt redraw. Using single quotes passes the raw escape template straight to Bash so `\w` updates every time you `cd`.

### 4. `~/.profile` vs. `~/.bashrc` Loading Order

![When ~/.profile vs ~/.bashrc is loaded at login and new terminal startup](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch06-profile-vs-bashrc.png)

1. **`~/.profile` (Read once on login):** Put session-wide environment variables (`PATH`, locale, `export ...`) here.
2. **`~/.bashrc` (Read on every new interactive terminal):** Put aliases (`alias ll='ls -alF'`) and custom shell functions here.

### 5. Useful Custom Function: `mkcd` (Create & Enter Safely)

Add this to `~/.bashrc` (or `~/.bash_aliases`):

```bash
mkcd() {
    dir="$*"
    mkdir -p "$dir" && cd "$dir"
}
```

> **Note — Why `dir="$*"` Is More Resilient Than `$1`**  
> If someone runs `mkcd My Project Folder` and forgets quotes, `$1` only captures `My`. Using **`"$*"`** joins all arguments back into a single string `"My Project Folder"`, and quoting `"$dir"` protects the spaces inside `mkdir -p` and `cd`.

> **Note — Shell Heritage:** `mkcd` wasn't invented by a single person — it's a beloved piece of shared Unix/Linux community folklore refined over decades (see [One Thing Well: mkcd-improved](http://onethingwell.org/post/586977440/mkcd-improved)).

### 6. Apply Changes Immediately with `source`

```bash
$ source ~/.bashrc
$ mkcd My Project
~/My Project$
```

---

## 6. Downloading Files: `curl` vs. `wget`

| Tool | Design | Best For | Common Options |
| :--- | :--- | :--- | :--- |
| **`curl`** | **Versatile transfer tool** — streams to `stdout` by default | Testing REST APIs, piping responses | `curl -O <URL>` (save remote filename)<br>`curl -o <name> <URL>`<br>`curl -s` (silent) |
| **`wget`** | **Download specialist** — saves to disk by default | Downloading large archives, mirroring | `wget <URL>`<br>`wget -c <URL>` (resume)<br>`wget -r <URL>` (recursive) |

```bash
$ curl -O https://example.com/data.tar.gz
$ wget https://example.com/data.tar.gz
```

---

## 7. Package Management: Deep Dive into `apt` and Modern `snap`

### 1. `apt` Cache & Essential Maintenance
`.deb` packages downloaded by `sudo apt install` are cached in **`/var/cache/apt/archives/`**.

- **`sudo apt clean`** (Essential before OS upgrades): Clears cached `.deb` files to free up gigabytes of space so `do-release-upgrade` never runs out of disk mid-upgrade.
- **`sudo apt autoremove`**: Safely removes orphaned dependency packages no longer needed.

### 2. Inspect Installed Files with `dpkg -L`

```bash
$ dpkg -L nginx
/.
/etc/nginx/nginx.conf    <-- Config files
/usr/sbin/nginx          <-- Executable binary
/var/log/nginx           <-- Log directory
```

### 3. Sandboxed Packages: `snap`

![Comparison between shared-library apt (.deb) and sandboxed snap packages](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch06-apt-vs-snap.png)

- Bundled with its own libraries in an isolated sandbox — zero dependency conflicts with OS libraries.
- Common commands: `snap list`, `snap find <keyword>`, `snap install <pkg>`, `snap remove <pkg>`, `snap refresh`.
- **`snapcraft`:** The official CLI tool for packaging your own apps as Snaps.

---

## Bonus Column: Fusing Shell Pipelines with AI (`aichat`)

Beyond writing scripts in Bash or Python (`#!/usr/bin/env python3`), modern CLI workflows can pipe terminal streams straight into LLMs using tools like Rust-based **`sigoden/aichat`** ([GitHub](https://github.com/sigoden/aichat)):
- Multi-provider support (OpenAI, Claude, Gemini, local Ollama/Llama.cpp).
- Accepts `stdin` directly from Unix pipes.

```bash
$ cat /var/log/nginx/error.log | tail -n 20 | aichat "Summarize the cause and fix for this error concisely"
```

In Chapter 7, we will tackle networking fundamentals: `ip -4 a`, `ip -br a`, `ss -tulpn`, `ssh-keygen`, `~/.ssh/config`, `rsync`, and `ufw`.

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
