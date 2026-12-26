---
title: 'Practical Ubuntu Linux CLI & Shell Guide (Ch. 7): Safe Networking, SSH Config, rsync, & ufw'
description: 'Transition from ifconfig/netstat to ip -4 a, ip -br a, and ss -tulpn. Set up Ed25519 SSH keys alongside RSA, simplify logins with ~/.ssh/config, run incremental rsync -avz backups, and manage ports safely with ufw.'
tags: 'ubuntu, linux, bash, cli'
cover_image: ''
canonical_url: null
series: Practical Ubuntu Linux CLI & Shell Guide
published: true
id: 5223514
date: '2026-12-26T10:47:32Z'
---

Modern Linux work inevitably requires networking skills — configuring web servers, calling APIs, or logging in remotely over SSH.

You don't need to memorize complex routing protocols on day one. What truly matters in daily troubleshooting is mastering four core tasks: **checking your IP cleanly, testing connectivity, inspecting listening ports, and locking down your firewall**.

### Chapter 7 Demo Video (~4m / No Audio, EN & JA Subtitles)

{% youtube CeicOApIWbU %}

> **Note:** This video has no audio. Please enable **Subtitles/CC** at the bottom right of the player.

---

## 1. Servers, Clients, IP Addresses, and Ports

Think of IP addresses and ports like a building and apartment numbers:

```text
IP Address   = Street address of the server (e.g., 192.168.1.100)
Port Number  = Apartment / room number (e.g., 22, 80, 443)
```

![How incoming client requests route by port number (22 SSH, 80 Nginx, 3306 blocked)](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch07-ip-and-ports.png)

- **IP Address:** Identifies the host on the network.
- **Port Number (0–65535):** Identifies which service receives the traffic (`22` = SSH, `80` = HTTP, `443` = HTTPS).
- **LISTEN:** When a server daemon is running and waiting for incoming connections on a port.

### IPv4, IPv6, and How Your Router Works

- **IPv4 (32-bit):** Four octets (`0–255`), e.g., `192.168.1.50` (~4.3 billion addresses, long exhausted).
- **IPv6 (128-bit):** Eight 16-bit hex blocks, e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334` (practically limitless).

![WAN Global IP vs LAN Private IPs behind a NAT/DHCP router](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch07-wan-vs-lan.png)

Your ISP assigns **one Global IP** to your router, while the router uses **DHCP** to hand out **Private IPs** (`192.168.1.x`, `10.0.0.x`) inside your LAN and **NAT** to translate traffic to and from the internet.

---

## 2. Checking Network State: Traditional to Modern

### 1. Inspecting IP Addresses: From `ifconfig` to `ip a`
`ifconfig` is deprecated on modern Ubuntu (not even installed by default) and replaced by **`ip`**.

Running bare `ip a` prints MAC addresses (`link/ether`), long IPv6 addresses, and virtual bridges all at once. Use these cleaner options in daily work and screen sharing:

- **IPv4 only (`ip -4 a`):** Hides MAC addresses and IPv6 clutter:
  ```bash
  $ ip -4 a
  1: lo: <LOOPBACK,UP,LOWER_UP> ...
      inet 127.0.0.1/8 scope host lo
  3: wlp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
      inet 192.168.1.3/24 brd 192.168.1.255 scope global dynamic noprefixroute wlp2s0
  ```
- **Compact one-line-per-interface table (`ip -br a`):**
  ```bash
  $ ip -br a
  lo               UNKNOWN        127.0.0.1/8 ::1/128
  wlp2s0           UP             192.168.1.3/24 ...
  lxdbr0           UP             10.60.138.1/24 ...
  ```
  *(Tip: Use `ip -4 -br a` if you also want IPv6 omitted from the brief table.)*
- **Specific interface (`ip a show dev wlp2s0`):** Inspect one device only.

> **Note — Why `wlp2s0` / `enp1s0` Instead of `eth0`?**  
> Modern Ubuntu uses **Predictable Network Interface Names** tied to hardware bus/slot topology (`en` = Ethernet + `p1s0`, `wl` = Wireless + `p2s0`) so interface names never swap randomly across reboots. Running `ip a show dev eth0` on modern hardware returns `Device "eth0" does not exist.`

### 2. Testing Reachability: `ping`

```bash
# Send exactly 3 ICMP echo requests to 8.8.8.8
$ ping -c 3 8.8.8.8
```

> **Warning — Linux `ping` Never Stops on Its Own!**  
> Unlike Windows (which stops after 4 packets), Linux `ping` runs forever until you press `Ctrl + C`. Always pass **`-c <count>`** (e.g., `-c 3`) when you just want a quick check.

### 3. Checking Listening Ports: From `netstat` to `ss`
Replaced legacy `netstat` with fast **`ss` (Socket Statistics)**:

```bash
$ sudo ss -tulpn

Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128      0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=850,fd=3))
tcp    LISTEN  0       511      0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1200,fd=6))
```

- `-t` TCP, `-u` UDP, `-l` LISTEN only, `-p` process name & PID (requires `sudo`), `-n` numeric ports (`80` instead of `http`).

---

## 3. Remote Login & File Transfer: SSH, `scp`, and `rsync`

### 1. Installing OpenSSH Server and Connecting

```bash
$ sudo apt update && sudo apt install -y openssh-server
$ sudo systemctl status ssh

# Connect using username@host
$ ssh akihiro@192.168.1.50
```

### 2. Hardening SSH with Public Key Authentication
Password login on public servers invites constant brute-force attacks. Always use **public-key cryptography**:
- **Public Key:** Like a padlock — placed on the server in `~/.ssh/authorized_keys`.
- **Private Key:** Kept strictly on your client PC (`chmod 600`) and never shared.

![SSH key authentication handshake between client private key and server authorized public key](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch07-ssh-keys.png)

```bash
# 1. Generate a modern Ed25519 key pair on your client PC
$ ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. Copy the public key to the server (sets 700 / 600 permissions automatically)
$ ssh-copy-id -i ~/.ssh/id_ed25519.pub akihiro@192.168.1.50
```

Once key login works, disable password logins in `/etc/ssh/sshd_config` (or `/etc/ssh/sshd_config.d/*.conf`) and run `sudo systemctl restart ssh`:

```text
PasswordAuthentication no
PubkeyAuthentication yes
```

#### Can Old RSA Keys and New Ed25519 Keys Coexist?
**Yes — 100% safely.** Keep `id_rsa` and `id_ed25519` side by side in `~/.ssh/`, append multiple public keys line-by-line in `~/.ssh/authorized_keys`, and add multiple keys in GitHub Settings without breaking anything.

### 3. Local Hostname Mapping with `/etc/hosts`

```bash
$ sudo nano /etc/hosts
# Append:
192.168.1.4   server-node

$ tail -n 1 /etc/hosts
192.168.1.4   server-node
```

### 4. Automate Keys & Hosts with `~/.ssh/config`

Instead of typing `ssh -i ~/.ssh/id_demo akuroiwa@192.168.1.4` every time, create `~/.ssh/config` (with `chmod 600 ~/.ssh/config` — changes apply instantly with no daemon reload):

```text
# Pattern 1: Direct IP address in HostName
Host my-server1
  HostName 192.168.1.4
  User akuroiwa
  IdentityFile ~/.ssh/id_demo

# Pattern 2: Hostname resolved via /etc/hosts
Host my-server2
  HostName server-node
  User akuroiwa
  IdentityFile ~/.ssh/id_demo

# Pattern 3: GitHub with dedicated Ed25519 key
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
```

> **Note — `Host` vs. `HostName`:**  
> - **`Host`**: The short alias you type after `ssh` (e.g., `ssh my-server1`).  
> - **`HostName`**: The actual target IP or DNS/`/etc/hosts` hostname. (If omitted, SSH treats `Host` itself as the destination.)

```bash
$ ssh my-server1
$ ssh my-server2

# Verify which identity key SSH offers (-v verbose debug)
$ ssh -Tv my-server1
```

### 5. `scp`: Encrypted File & Directory Copy

> **Note — Don't Forget the Colon (`:`)!**  
> `scp` and `rsync` require a trailing colon after the host (`my-server1:~/`). Without `:`, you just copy to a local file named `my-server1`!

```bash
# Manual key specification
$ scp -i ~/.ssh/id_demo -r ~/demo_workspace akuroiwa@192.168.1.4:~/

# Simplified with ~/.ssh/config
$ scp -r ~/demo_workspace my-server1:~/
```

### 6. `rsync`: Efficient Incremental Sync & Diff Visibility (`-v`)

```bash
# Initial or incremental sync (-a archive, -v verbose, -z compress)
$ rsync -avz ~/demo_workspace my-server1:~/
```

Append one line locally and re-run `rsync -avz` to see incremental transfer in action:

```bash
$ echo "=== Update: Backup completed successfully ===" >> ~/demo_workspace/report.txt
$ rsync -avz ~/demo_workspace my-server1:~/
sending incremental file list
demo_workspace/report.txt

sent 420 bytes  received 35 bytes  910.00 bytes/sec
```

Only the modified `report.txt` is transferred!
For non-standard SSH ports (e.g., `2222`):

```bash
$ rsync -avz -e 'ssh -p 2222' my_project/ akihiro@myserver:/home/akihiro/my_project/
```

> **Note — Should You Always Use `-z` (Compression)?**  
> `-z` shines over slow WAN/mobile links for text, code, and logs. On fast 1Gbps/10Gbps LANs or already-compressed media (`.zip`, `.png`, `.mp4`), CPU compression overhead can slow transfers down — use **`-av`** instead.

---

## 4. Simple Firewall Management: `ufw`

Ubuntu wraps complex `iptables` / `nftables` rules behind **`ufw` (Uncomplicated Firewall)**.

![ufw firewall filtering incoming traffic: allow 22 and 80, deny everything else](https://raw.githubusercontent.com/akuroiwa/akihiro-tech-writing/main/posts/ubuntu-shell-tutorial/images/ch07-ufw-firewall.png)

> **Warning — Always Allow SSH (Port 22) BEFORE Enabling `ufw`!**  
> `sudo ufw enable` blocks all incoming connections by default. If you enable `ufw` on a remote VPS before allowing port `22/tcp`, **you will immediately lock yourself out of your server!**

```bash
# 1. Check status (often inactive initially)
$ sudo ufw status

# 2. Allow SSH first! (Optionally HTTP/HTTPS too)
$ sudo ufw allow 22/tcp
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp

# 3. Now enable safely
$ sudo ufw enable
```

### Practical `ufw` Workflows: Subnets & Numbered Rules

```bash
# Restrict SSH to your local subnet only
$ sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp

# Temporarily open port 80, inspect rule numbers, and delete by number
$ sudo ufw allow 80/tcp
$ sudo ufw status numbered
[ 1] 22/tcp                     ALLOW IN    192.168.1.0/24
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 80/tcp (v6)                ALLOW IN    Anywhere (v6)

$ sudo ufw delete 2
```

> **Note — Instant Kernel Updates & Default-Deny Policy:**  
> `ufw allow` and `ufw delete` update the kernel's packet filter immediately — no `ufw reload` needed. By default, `ufw` denies all incoming traffic and allows outgoing traffic unless explicitly permitted.

To isolate firewall issues temporarily during debugging: `sudo ufw disable` -> test -> `sudo ufw enable`.

---

## 5. Column: Static IPs & Wi-Fi on Modern Ubuntu

Legacy `/etc/network/interfaces` is gone on modern Ubuntu, replaced by:
- **Ubuntu Server:** **Netplan** (`/etc/netplan/*.yaml`)
- **Ubuntu Desktop:** **NetworkManager** (stored as `.nmconnection` files with `600` permissions in `/etc/NetworkManager/system-connections/`, with Netplan delegating via `renderer: NetworkManager`).

> **Warning — Avoid Hand-Editing NetworkManager Files on Desktop:**  
> Editing `.nmconnection` files manually can conflict with the running NetworkManager daemon. Use the Desktop **Settings** GUI for Wi-Fi/static IPs, or **`nmtui`** (NetworkManager Text User Interface) on headless/SSH setups.

---

## Chapter 7 Quick Reference

| Task | Legacy | Modern (Recommended) | Key Options |
| :--- | :--- | :--- | :--- |
| **Inspect IPs** | `ifconfig` | **`ip -4 a`** / **`ip -br a`** | Clean IPv4 or brief table |
| **Connectivity** | `ping` | **`ping -c 3 <host>`** | Limit count with `-c` |
| **Listening ports** | `netstat` | **`sudo ss -tulpn`** | Show active LISTEN sockets + PIDs |
| **Remote login** | Telnet | **`ssh user@host`** | Ed25519 keys + `~/.ssh/config` |
| **File transfer** | FTP / rcp | **`scp`** / **`rsync`** | `scp -r`, `rsync -avz` (don't forget `:`) |
| **Firewall** | `iptables` | **`sudo ufw`** | `allow 22/tcp`, `status numbered`, `delete` |

In the Appendix, we will explore the deeper side of the Linux console: terminal Emacs (`emacs -nw`), Japanese framebuffer consoles (`jfbterm`/`fbterm`), inspecting GNU/Rust `coreutils` source code (`apt source coreutils`), and the `HAL-8000` -> `IBM.9111` hacker Easter egg.

---

*Original Japanese Zenn Book: [実務で迷わない！Ubuntuシェル＆コマンドライン入門](https://zenn.dev/akuroiwa/books/ubuntu-shell-tutorial)*
