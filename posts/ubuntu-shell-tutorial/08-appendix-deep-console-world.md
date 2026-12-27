---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Appendix): Deep Dive into the Console World'
description: 'Run GNU Emacs in the terminal (emacs -nw, Ctrl+x Ctrl+c, eshell), explore framebuffer consoles, fetch real GNU coreutils C source via apt source (deb822), learn Ubuntu 26.04''s Rust uutils coreutils transition, and try the classic tr HAL-8000 shift.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5223519
date: '2026-12-27T15:02:27Z'
---

Throughout Chapters 0–7, we built a practical foundation for working confidently in the Ubuntu Linux terminal.
In this appendix, we take a step back to enjoy three deeper, "connoisseur" corners of the Linux console world.

### Appendix Demo Video (~2m / No Audio, EN & JA Subtitles)

{% youtube kkGOWiXyUVk %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## Column 1: Running Emacs in the Terminal (`emacs -nw`)

Most beginners reach for `nano` or `vim` over SSH, yet the legendary half-century-old **GNU Emacs** also runs smoothly inside any terminal.

### 1. Launch Without a Window: `emacs -nw`
Pass **`-nw`** (`--no-window-system`) to launch Emacs directly inside your terminal (TUI):

```bash
$ emacs -nw config.txt
```

### 2. The Most Important Shortcut: Exiting Emacs Safely
New Emacs users often wonder how to quit. The exit sequence is:

```text
Press Ctrl + x, followed by Ctrl + c
```

If prompted to save changes, press `y` (save) or `n` (discard) to return cleanly to your shell prompt.

### 3. A Shell Inside Your Editor: `M-x eshell`
1. Inside Emacs, press `Alt + x` (or `Esc` then `x`).
2. Type `eshell` and press `Enter`.

`eshell` is a shell implemented in Emacs Lisp, seamlessly blending standard Unix commands with Emacs editing buffers.

---

## Column 2: Multilingual Framebuffer Consoles (`jfbterm` / `fbterm`)

Today most users interact with Linux through desktop terminal emulators or SSH clients that render Unicode/CJK fonts automatically.
However, on a pure Linux text virtual console (`TTY1–TTY6`) without a desktop environment, standard text mode cannot display Japanese or complex glyphs (turning them into blank boxes).

Historically, hackers solved this by writing directly to the video **Framebuffer**:
- **`jfbterm`** (Japanese Framebuffer Terminal): Popular in the 1990s–2000s for crisp console Japanese.
- **`fbterm`**: A modern successor supporting TrueType fonts and fast scrolling.

Running full multilingual typography directly on a bare-metal console without X11 or Wayland showcases the remarkable depth of Linux's lower layers.

---

## Column 3: Inside Open Source — Reading the Source Code of `coreutils`

Commands like `ls`, `cat`, `chmod`, and `mkdir` aren't opaque magic — they are open-source programs whose real source code you can download and read on Ubuntu in minutes.

In the accompanying video, we demonstrate the classic **C-language GNU `coreutils`** running on **Ubuntu 24.04 LTS**.

### 1. Prerequisite: Enable Source Repositories (`deb-src`)
Starting with Ubuntu 24.04, APT uses the **deb822** format in `/etc/apt/sources.list.d/ubuntu.sources`, with `deb-src` disabled by default.

#### Option A (Recommended for Desktop): Software & Updates GUI
1. Open **Software & Updates**.
2. Under **Ubuntu Software**, check **Source code**.
3. Close the dialog and click **Reload** when prompted.

> **Note — Under the Hood: `.save` Backup & `diff`**  
> When modified via the GUI, Ubuntu saves the previous file at `/etc/apt/sources.list.d/ubuntu.sources.save`. You can inspect the exact change with `diff`:
>
> ```bash
> $ diff -u /etc/apt/sources.list.d/ubuntu.sources.save /etc/apt/sources.list.d/ubuntu.sources
> ```
>
> ```diff
> -Types: deb
> +Types: deb deb-src
>  URIs: http://archive.ubuntu.com/ubuntu/
>  Suites: noble noble-updates noble-backports
>  Components: main restricted universe multiverse
> ```

#### Option B (CLI / Server): Edit Directly

```bash
$ sudo nano /etc/apt/sources.list.d/ubuntu.sources
# Change "Types: deb" to:
# Types: deb deb-src

$ sudo apt update
```

> **Warning — Why You Shouldn't Blindly Run `sed -i` One-Liners Here:**  
> Running `sudo sed -i '/^Types: /s/$/ deb-src/' ...` twice accidentally appends `deb-src deb-src`, breaking your sources file. Prefer the GUI or visual inspection in an editor.

### 2. Download the Real C Source Code

```bash
$ apt source coreutils
$ ls coreutils-*/src/
cat.c    chmod.c    cp.c    df.c    du.c    head.c    ls.c    mkdir.c ...
```

Open `coreutils-*/src/chmod.c` to inspect the actual bitmask math (`4`, `2`, `1`) and `chmod()` system calls powering Chapter 4!

### 3. The Future: Transitioning to Rust `uutils` Coreutils (Ubuntu 26.04 LTS)
To eliminate memory-safety vulnerabilities common in decades-old C code, the **uutils (Universal Coreutils)** project is rewriting core Unix utilities in **Rust**:

- **Ubuntu 26.04 LTS (Resolute) Default:** The `coreutils` metapackage defaults to **`coreutils-from-uutils`**, while **`coreutils-from-gnu`** remains available alongside it.
- **Transitional Hybrid:** On Ubuntu 26.04, performance- and compatibility-critical commands such as `cp`, `df`, `mv`, `rm`, and `true` still fall back to `gnu-coreutils` during the migration.
- **Switching Engines (Ubuntu 26.04+):**
  ```bash
  # Switch back to GNU C coreutils
  $ sudo apt install coreutils-from-gnu

  # Switch to Rust uutils coreutils
  $ sudo apt install coreutils-from-uutils
  ```
- **Roadmap:** Canonical and upstream maintainers aim for a full Rust transition around **Ubuntu 26.10**.

---

## Column 4: Hacker Humor — Shifting `HAL-8000` to `IBM.9111`

Unix and Emacs culture is full of clever Easter eggs. One classic example links **HAL 9000** from *2001: A Space Odyssey* to **IBM**: shifting `H`, `A`, `L` forward by 1 letter in the alphabet produces `I`, `B`, `M`.

The official *GNU Emacs Lisp Reference Manual* features this famous snippet:

```elisp
(mapconcat (lambda (x) (format "%c" (1+ x)))
           "HAL-8000")
     ⇒ "IBM.9111"
```

### Reproducing It in Bash with `tr`
The classic Unix character-translation filter **`tr`** maps characters one-to-one:

```bash
$ echo "HAL-8000" | tr 'HAL\-80' 'IBM.91'
IBM.9111
```

(`-` is escaped as `\-` because `tr` treats unescaped hyphens as character ranges.)

---

## Closing Thoughts

Across this series, we covered terminal escape shortcuts, choosing between overlapping commands, managing processes, binary/octal permissions, I/O redirection, shell scripts, networking/SSH/ufw, and even reading coreutils source code.

The terminal is not an intimidating black box — it is the fastest, most expressive way to turn your ideas into working automation.

---

## References & Further Reading

1. **Filesystem Hierarchy Standard (FHS 3.0):** [Linux Foundation FHS](https://refspecs.linuxfoundation.org/fhs.shtml)
2. **Ubuntu Manuals:** [Ubuntu Manpage Repository](https://manpages.ubuntu.com/) (`man(1)`, `dash(1)`, `bash(1)`, `chmod(1)`, `ufw(8)`, `systemctl(1)`, `snap(1)`)
3. **GNU Coreutils Manual:** [GNU Coreutils Online Manual](https://www.gnu.org/software/coreutils/manual/)
4. **GNU Emacs Lisp Reference Manual:** [Mapping Functions](https://www.gnu.org/software/emacs/manual/html_node/elisp/Mapping-Functions.html)
5. **One Thing Well:** [mkcd-improved](http://onethingwell.org/post/586977440/mkcd-improved)
6. **aichat CLI:** [sigoden/aichat (GitHub)](https://github.com/sigoden/aichat)
7. **Ubuntu deb822 & Rust Coreutils:**
   - [Ubuntu 24.04 deb822 Repository Format (Zenn, Japanese)](https://zenn.dev/mtkn1/articles/ubuntu-noble-repository-source)
   - [Ubuntu Package: coreutils in 26.04 LTS (Resolute)](https://packages.ubuntu.com/resolute/coreutils)
   - [uutils/coreutils (GitHub)](https://github.com/uutils/coreutils)

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
