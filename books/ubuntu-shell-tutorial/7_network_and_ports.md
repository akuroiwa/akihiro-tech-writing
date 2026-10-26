---
title: "第7章：安全な通信確認とポート管理：伝統からモダンへ"
---

Webサーバーの構築やAPIの連携、SSHによるリモート接続など、現代の Linux 操作においてネットワーク知識は避けて通れません。

しかし、複雑なルーティングプロトコルや難解なネットワーク設定（Netplanやiptablesなど）を最初から詰め込む必要はありません。
日常の実務やトラブルシューティングで本当に必要なのは、**「自分のIPアドレスを調べる」「相手と通信が繋がっているか確認する」「どのポートでサービスが待ち受けているか確かめる」「不要なポートをファイアウォールで閉じる」** という4つの基本アクションです。

本章では、伝統的コマンドからモダンコマンドへの進化を押さえつつ、実務必須のネットワーク点検とファイアウォール（`ufw`）の安全な運用法を学びます。

---

## 1. サーバーとクライアントの基本構造：IPアドレスとポート番号

ネットワークの世界を理解する最も簡単な例えが「マンションの住所」です。

```text
IPアドレス    = マンションの住所 (例: 192.168.1.100)
ポート番号   = マンションの「部屋番号」 (例: 22号室, 80号室, 443号室)
```

```mermaid
graph LR
    Client["クライアント (ブラウザ / PC)"] -->|"HTTPリクエスト (80番へ)"| Port80["80番ポート: Nginx (Webサーバー)"]
    Client -->|"SSH接続 (22番へ)"| Port22["22番ポート: sshd (リモートログイン)"]
    Client -.->|"ブロック！"| PortUnused["3306番ポート: MySQL (外部公開禁止)"]
```

- **IPアドレス**：ネットワーク上でそのサーバーの場所を特定する番号。
- **ポート番号（0〜65535）**：そのサーバーの中で、**「どのプログラム（プロセス）が通信を担当しているか」** を振り分ける部屋番号。
  - **`22`**：SSH（安全なリモートターミナル接続）
  - **`80`**：HTTP（暗号化なしのWeb通信）
  - **`443`**：HTTPS（SSL/TLSで暗号化された安全なWeb通信）
- **待ち受け（LISTEN）**：
  - サーバープログラムが起動し、「そのポート番号宛てに誰かからデータが届くのを耳を澄まして待っている状態」を **LISTEN** と呼びます。

---

## 2. ネットワーク状態の確認：伝統コマンドからモダンコマンドへ

ネットワークの確認コマンドも、近年の Linux で大きくモダン化が進みました。

### ① 自分のIPアドレスを確認する：`ifconfig` から `ip a` へ
昔の教科書には必ず `ifconfig` が載っていましたが、現在の Ubuntu では非推奨（デフォルト未インストール）となり、**`ip`** コマンドに置き換わっています。

```bash
# 自分のネットワークインターフェースとIPアドレスを一覧表示する
$ ip a
# （または ip addr と打っても同じ）

1: lo: <LOOPBACK,UP,LOWER_UP> ...
    inet 127.0.0.1/8 scope host lo    # ローカルループバック
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 192.168.1.50/24 brd ...      # これがサーバーのIPアドレス！
```

### ② 相手サーバーと通信が繋がっているか確認する：`ping`
ネットワークトラブルが起きたとき、最初に打つのが **`ping`** です。相手のサーバーに向けてエコーパケットを送信し、返事が返ってくるか（疎通と遅延時間）を測定します。

```bash
# Google のパブリックDNS (8.8.8.8) に 3回だけ ping を送る
$ ping -c 3 8.8.8.8

64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=115 time=11.8 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=115 time=12.1 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

> [!WARNING] Linux の `ping` は止まらない！
> Windows の `ping` は放っておいても4回で止まりますが、**Linux の `ping` は `Ctrl + C` を押すまで無限に送信し続けます**。回数を指定したいときは必ず **`-c <回数>`** オプションを付けましょう。

### ③ 待ち受けポート（LISTEN）を調べる：`netstat` から `ss` へ
「Webサーバー（Nginx等）を起動したはずなのに繋がらない！ 本当に80番ポートで待ち受けているか？」を確かめるコマンドです。昔の `netstat` に代わり、現在は高速で高機能な **`ss`（Socket Statistics）** を使います。

```bash
# LISTENしているTCP/UDPポートをプロセス名付きで確認する実務の鉄板コマンド
$ sudo ss -tulpn

Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128      0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=850,fd=3))
tcp    LISTEN  0       511      0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1200,fd=6))
```

- `-t`：TCPソケットを表示
- `-u`：UDPソケットを表示
- `-l`：**LISTEN（待ち受け中）** のソケットのみに絞り込む
- `-p`：実行しているプロセス名とPIDを表示（要 `sudo`）
- `-n`：ポート番号を名前（http等）に変換せず、生の数値（80等）で表示

---

## 3. 初心者でも迷わないファイアウォール管理：`ufw`

Linux のカーネルには強力なパケットフィルタリング機能（`iptables` / `nftables`）が備わっていますが、ルール設定の文法が極めて難解で、初心者が手動で設定するのは非常にハードルが高いです。

そこで Ubuntu に標準搭載されているのが、直感的で分かりやすい **`ufw`（Uncomplicated Firewall / シンプルなファイアウォール）** です。

```mermaid
graph TD
    Incoming["外部インターネットからの通信"] --> UFW{"ufw ファイアウォール"}
    UFW -->|許可 (Allow 22/tcp)| SSH["22番ポート (SSH) OK"]
    UFW -->|許可 (Allow 80/tcp)| Web["80番ポート (Web) OK"]
    UFW -->|拒否 (デフォルト破棄)| Others["その他の未許可ポートは遮断！"]
```

### ① 状態の確認
```bash
$ sudo ufw status
Status: inactive    # 初期状態では無効（全通し）になっていることが多い
```

### ② 【超重要】有効化する前に必ず「SSHポート」を許可する！
リモートの VPS やクラウドサーバーで作業している場合、最大の注意点があります。

> [!CAUTION] リモートから締め出される悲劇の回避法
> `ufw` を有効化（enable）すると、デフォルトですべての外部からの接続がブロックされます。
> **もし 22番（SSH）ポートを開けないまま `sudo ufw enable` を実行すると、現在の SSH 接続が即座に切断され、二度と外部からログインできなくなります！**
> ファイアウォールを有効化する前に、**必ず最初に SSH ポートを許可** してください。

```bash
# 1. まず SSH（22番ポート）の通信を許可する
$ sudo ufw allow 22/tcp
Rule added

# 2. Webサーバー用のポート（80, 443）も必要に応じて許可する
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp

# 3. 準備が整ってからファイアウォールを有効化する
$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```

### ③ 設定状況を番号付きで確認する
```bash
$ sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
```

### ④ 不要になったルールを削除する
開発テスト用のポート（例: 8080）を閉じたくなった場合は、ルール番号を指定して削除します。
```bash
$ sudo ufw delete 2    # 2番のルールを削除
```

---

## 本章のまとめ（ネットワークコマンド対比表）

| 操作目的 | 伝統的コマンド（旧） | モダンコマンド（新・推奨） | 主な実務オプション |
| :--- | :--- | :--- | :--- |
| **IPアドレス確認** | `ifconfig` | **`ip a`** | 現在のIPアドレスを一発表示 |
| **疎通・遅延確認** | `ping` | **`ping -c 3 <ホスト>`** | 送信回数を `-c` で制限して安全に疎通確認 |
| **待受ポート調査** | `netstat` | **`sudo ss -tulpn`** | LISTEN状態のポートとプロセス名を一覧表示 |
| **ファイアウォール** | `iptables` | **`sudo ufw`** | `ufw allow 22/tcp` で許可し、`ufw status` で確認 |

次章（付録・コラム）では、さらに一歩踏み込んだ「端末内で動かす Emacs の世界」「コンソールでの日本語表示環境」、そしてオープンソースの深淵である「コマンドのソースコードの覗き方」をご紹介します。
