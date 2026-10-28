# YouTube動画制作シナリオ＆多言語メタデータ集
## 『実務で迷わない！Ubuntuシェル＆コマンドライン入門』

本書の各章に対応した、**1〜2分程度のショートデモ動画（無音・多言語字幕対応）** を制作するための実務用シナリオ集です。

---

## 1. 動画制作の全体設計・ワークフロー

### ① 撮影・編集の基本ルール
* **音声**：**原則無音（BGMなし、または静かな環境音のみ）**
  * 視聴者がオフィスや外出先でも見やすく、言語の壁をなくすため。
* **画面サイズ**：**1920 × 1080 (16:9, Full HD)**
  * ターミナルのフォントサイズは大きめ（20〜24pt推奨）に設定し、スマートフォン視聴でもコマンドが明瞭に読めるようにする。
* **カラーテーマ**：Ubuntu標準（紫・黒背景）または Dark テーマ（背景 `#1E1E2E`、文字白・緑・オレンジ）。
* **制作の流れ**：
  1. ターミナル録画ツール（OBS Studio や SimpleScreenRecorder 等）で、各シーンのコマンド操作を撮影する。
  2. 動画編集ソフト（Kdenlive, Shotcut, DaVinci Resolve 等）で各シーンを繋ぎ合わせ、不要な待機時間をカットする。
  3. YouTube Studio に動画をアップロードし、後述の日英タイトル・概要欄・字幕（CC）を設定する。

---

## 2. 各章ごとの撮影シナリオ＆字幕（テロップ）台本

---

### 【動画 0】はじめに：Tab補完とマニュアル検索
* **テーマ**：入力の手間を9割省くTab補完と、コマンド仕様の調べ方

#### 撮影シーンとコマンド
1. **シーン1：Tabキーによる自動補完**
   * 入力：`cd /va` → `[Tab]` を押す → `/var/` に自動補完される。
   * 入力：`systemctl res` → `[Tab]` を2回連打 → `restart` などの候補一覧が表示される。
2. **シーン2：man コマンドとセクション番号**
   * 入力：`man 1 crontab`（コマンドのマニュアルを確認）→ `q` で終了。
   * 入力：`man 5 crontab`（設定ファイルの書式を確認）→ `q` で終了。

#### YouTube メタデータ（日本語 / 英語）
* **タイトル（日）**：【Ubuntu Linux】Tabキー補完と man コマンドの基本（第0章）
* **タイトル（英）**：Ubuntu Linux CLI: Tab Completion & Man Page Sections (Ch.0)
* **概要欄（日）**：
  Ubuntuシェル入門の導入編。入力の手間を省くTab自動補完と、manコマンドのセクション番号の使い分けを1分で実演します。
  テキスト教材（Zenn Book）：https://zenn.dev/...
* **概要欄（英）**：
  Quick demonstration of Tab completion and man command sections in Ubuntu Linux.
* **字幕（CC）テキスト**：
  * [0:00] 入力の手間を減らすTab補完 (Save typing with Tab completion)
  * [0:15] Tabキーを1回押すと自動補完 (Press Tab once to autocomplete)
  * [0:30] Tabキーを2回押すと候補一覧 (Press Tab twice to list candidates)
  * [0:45] man 1 (コマンド) と man 5 (設定ファイル) (man 1 for commands, man 5 for configs)

---

### 【動画 1】第1章：パニック脱出とディレクトリ移動・履歴
* **テーマ**：フリーズからの脱出、`cd -`、神ワザ `sudo !!`

#### 撮影シーンとコマンド
1. **シーン1：緊急脱出と一時退避**
   * 入力：`ping 8.8.8.8` → `Ctrl + C` で強制停止。
   * 入力：`nano test.txt` → `Ctrl + Z` で一時停止 → `fg` で復帰 → 保存せず終了。
2. **シーン2：cd 移動と相対パス**
   * 入力：`cd /var/log` → `cd /home` → `cd -`（一瞬で `/var/log` に戻る）。
   * 入力：`mkdir -p testdir && cd !$`（直前の引数で移動）。
3. **シーン3：履歴と sudo !!**
   * 入力：`systemctl restart nginx`（Permission denied で失敗）。
   * 入力：`sudo !!`（打ち直さずに管理者権限で再実行成功）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】フリーズ脱出・cd移動・神技 sudo !!（第1章）
* **タイトル（英）**：Linux Terminal Basics: Ctrl+C, cd -, and sudo !! (Ch.1)
* **字幕（CC）テキスト**：
  * [0:00] 暴走処理は Ctrl+C で強制中断 (Interrupt running processes with Ctrl+C)
  * [0:20] Ctrl+Z で一時停止、fg で復帰 (Suspend with Ctrl+Z, resume with fg)
  * [0:40] cd - で直前のディレクトリに戻る (Use 'cd -' to return to previous directory)
  * [1:00] 権限エラーは sudo !! でやり直す (Fix permission denied with 'sudo !!')

---

### 【動画 2】第2章：容量確認（df/du）とファイル閲覧（less）
* **テーマ**：`df` と `du` の使い分け、Vimキーで操作する `less`

#### 撮影シーンとコマンド
1. **シーン1：ディスク容量の調査**
   * 入力：`df -h /`（ディスク全体の使用率を確認）。
   * 入力：`cd /var && sudo du -sh * | sort -h`（どのディレクトリが大きいか特定）。
2. **シーン2：ファイルの閲覧とログ監視**
   * 入力：`less /var/log/dpkg.log`（`j`/`k` で上下スクロール、`/install` で検索、`q` で終了）。
   * 入力：`sudo tail -f /var/log/syslog`（リアルタイム追跡）→ `Ctrl + C` で終了。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】容量確認（df / du）と less ページャ操作（第2章）
* **タイトル（英）**：Ubuntu Storage & File Viewing: df, du, and less (Ch.2)
* **字幕（CC）テキスト**：
  * [0:00] df -h でディスク全体の空きを確認 (Check overall disk space with df -h)
  * [0:25] du -sh * でフォルダごとの容量を特定 (Find large folders with du -sh *)
  * [0:50] less は Vim と同じ j/k でスクロール (Scroll in less using Vim keys: j/k)
  * [1:15] tail -f でログをリアルタイム監視 (Monitor logs in real-time with tail -f)

---

### 【動画 3】第3章：プロセス管理（pgrep/pkill）と systemctl
* **テーマ**：モダンなプロセス制御とサーバー起動・停止

#### 撮影シーンとコマンド
1. **シーン1：プロセスのバックグラウンド実行とモダン検索**
   * 入力：`sleep 100 &`（バックグラウンドで開始）。
   * 入力：`pgrep -a sleep`（PIDと名前を一発抽出）。
   * 入力：`pkill -f sleep`（名前でスマートに終了）。
2. **シーン2：Nginx サービスの管理**
   * 入力：`sudo systemctl status nginx`（状態確認）。
   * 入力：`sudo systemctl restart nginx`（再起動）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】プロセス管理（pgrep/pkill）と systemctl（第3章）
* **タイトル（英）**：Linux Process & Service Management: pgrep, pkill, systemctl (Ch.3)
* **字幕（CC）テキスト**：
  * [0:00] コマンド末尾の & でバックグラウンド実行 (Run in background with &)
  * [0:20] pgrep で目的のプロセスを一発検索 (Find processes cleanly with pgrep)
  * [0:40] pkill で名前を指定して安全に終了 (Terminate by name using pkill)
  * [1:00] サービスは systemctl で管理する (Manage system services with systemctl)

---

### 【動画 4】第4章：権限・chmod 755 と /tmp の秘密
* **テーマ**：パーミッションの2進数スイッチと特殊権限（Sticky Bit）

#### 撮影シーンとコマンド
1. **シーン1：パーミッションの確認と変更**
   * 入力：`touch script.sh && ls -l script.sh`（`-rw-rw-r--` を確認）。
   * 入力：`chmod 755 script.sh && ls -l script.sh`（`-rwxr-xr-x` に変化！）。
2. **シーン2：sudo -i による安全な root 昇格**
   * 入力：`sudo -i`（rootシェル起動）→ `pwd`（`/root` を確認）→ `Ctrl + D` で即戻る。
3. **シーン3：/tmp の Sticky Bit（1777）**
   * 入力：`ls -ld /tmp`（末尾が `t` になっていることを確認）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】chmod 755の仕組みと /tmp の特殊権限（第4章）
* **タイトル（英）**：Linux Permissions: chmod 755 & Sticky Bit in /tmp (Ch.4)
* **字幕（CC）テキスト**：
  * [0:00] r(4) + w(2) + x(1) の足し算スイッチ (Permissions are binary switches: 4, 2, 1)
  * [0:25] chmod 755 で実行権限を付与 (Grant execute permission with chmod 755)
  * [0:50] sudo -i で安全に root シェルへ入る (Enter root shell safely with sudo -i)
  * [1:15] /tmp の末尾 't' は他人に消されない保護 (Sticky Bit 't' prevents accidental deletion)

---

### 【動画 5】第5章：I/Oリダイレクト・パイプライン・cron
* **テーマ**：データの配管（リダイレクトとパイプ）、自動実行 cron

#### 撮影シーンとコマンド
1. **シーン1：リダイレクトとエラー破棄**
   * 入力：`echo "Hello Linux" > greeting.txt`（上書き）。
   * 入力：`echo "Second line" >> greeting.txt`（追記）。
   * 入力：`find /root -name "*.conf" 2> /dev/null`（エラーを捨てて結果だけ表示）。
2. **シーン2：パイプライン連携**
   * 入力：`cat /etc/passwd | cut -d: -f1 | sort | head -n 5`
3. **シーン3：crontab の確認**
   * 入力：`crontab -l`（登録されている定期実行ジョブを表示）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】リダイレクト・パイプライン・cron入門（第5章）
* **タイトル（英）**：Linux Data Streams: Redirection, Piping, and cron (Ch.5)
* **字幕（CC）テキスト**：
  * [0:00] > で上書き保存、>> で末尾に追記 (Save with >, append with >>)
  * [0:25] 2> /dev/null で不要なエラーを捨てる (Discard errors with 2> /dev/null)
  * [0:50] パイプ | でコマンド同士を繋ぐ (Chain commands together using pipes |)
  * [1:15] cron は必ず絶対パスで記述する (Always use absolute paths in cron jobs)

---

### 【動画 6】第6章：自作スクリプト・アニメーション・Ubuntu PATH
* **テーマ**：自作スクリプト、スピナーアニメ、自作関数 `mkcd`

#### 撮影シーンとコマンド
1. **シーン1：自作スクリプトと実行権限**
   * 入力：`cat << 'EOF' > spinner.sh ...`（スピナーアニメスクリプトを作成）。
   * 入力：`chmod +x spinner.sh && ./spinner.sh`（棒がぐるぐる回る！）。
2. **シーン2：自作関数 mkcd**
   * 入力：`mkcd demo_folder`（フォルダ作成と同時に一発移動）。
3. **シーン3：~/.local/bin で ./ を不要にする**
   * 入力：`mv spinner.sh ~/.local/bin/spin`
   * 入力：`cd /tmp && spin`（どこからでも自作コマンドとして実行可能！）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】自作シェルスクリプト＆アニメーション作成（第6章）
* **タイトル（英）**：Writing Shell Scripts: Animations, Custom Functions & PATH (Ch.6)
* **字幕（CC）テキスト**：
  * [0:00] chmod +x でスクリプトを実行可能にする (Make scripts executable with chmod +x)
  * [0:25] \r を使うとターミナルでアニメーションが動く (Create terminal animations using \r)
  * [0:50] mkcd で作成と移動を同時に行う (Create & enter directories instantly with mkcd)
  * [1:15] ~/.local/bin に置けばどこからでも起動できる (Put scripts in ~/.local/bin for global access)

---

### 【動画 7】第7章：通信確認（ip/ping/ss）と ufw ファイアウォール
* **テーマ**：ネットワーク状態の確認と安全なポート管理

#### 撮影シーンとコマンド
1. **シーン1：モダンな状態確認コマンド**
   * 入力：`ip a`（IPアドレス確認）。
   * 入力：`ping -c 3 8.8.8.8`（3回だけ送信して疎通確認）。
   * 入力：`sudo ss -tulpn`（LISTEN状態のポートとプロセス一覧）。
2. **シーン2：ufw ファイアウォールの安全設定**
   * 入力：`sudo ufw status`
   * 入力：`sudo ufw allow 22/tcp`（必ずSSHを開ける！）。
   * 入力：`sudo ufw allow 80/tcp`
   * 入力：`sudo ufw status numbered`

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】ネットワーク確認（ip/ss）と ufw ファイアウォール（第7章）
* **タイトル（英）**：Ubuntu Network Essentials: ip, ping, ss, and ufw (Ch.7)
* **字幕（CC）テキスト**：
  * [0:00] ip a で自分のIPアドレスを確認 (Check your IP address with 'ip a')
  * [0:25] ping -c 3 で安全に疎通テスト (Test connectivity with 'ping -c 3')
  * [0:50] sudo ss -tulpn で待受ポートを一覧表示 (Inspect listening ports with 'ss -tulpn')
  * [1:15] ufw を有効にする前に必ず22番ポートを許可 (Always allow port 22 before enabling ufw)

---

### 【動画 8】第8章：端末Emacsとオープンソースの深淵
* **テーマ**：`emacs -nw`、`eshell`、`apt source` で本物のCコードを見る

#### 撮影シーンとコマンド
1. **シーン1：ターミナル内で動かす Emacs**
   * 入力：`emacs -nw memo.txt`（端末内でEmacs起動）。
   * 入力：`Ctrl + x` 続けて `Ctrl + c`（安全に脱出）。
2. **シーン2：オープンソースの深淵**
   * 入力：`apt source coreutils`（ソースコードをダウンロード）。
   * 入力：`ls coreutils-*/src/`（`ls.c` や `chmod.c` が並んでいる画面を見せる）。
   * 入力：`head -n 30 coreutils-*/src/chmod.c`（本物のC言語ロジックをチラ見せ！）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】端末EmacsとコマンドのC言語ソースコード探訪（第8章）
* **タイトル（英）**：Terminal Emacs & Inspecting GNU Coreutils C Source Code (Ch.8)
* **字幕（CC）テキスト**：
  * [0:00] emacs -nw で端末内で直接エディタを起動 (Run Emacs inside the terminal with -nw)
  * [0:25] 脱出キーは Ctrl+x に続けて Ctrl+c (Exit Emacs with Ctrl+x Ctrl+c)
  * [0:50] apt source coreutils でソースコードを入手 (Download real C source code with apt source)
  * [1:15] ls や chmod も誰かが書いた普通のC言語プログラム (Commands like ls and chmod are open source C code)

---

## 3. 動画制作・アップロード時のTips

1. **再生リスト（Playlist）の作成**：
   * 再生リスト名（日）：『実務で迷わない！Ubuntuシェル＆コマンドライン入門』
   * 再生リスト名（英）：『Practical Ubuntu Linux CLI & Shell Guide』
   * 動画0から動画8までを順番に並べ、連続再生できるようにします。
2. **YouTube の多言語機能の活用**：
   * YouTube Studio の「字幕」タブから、動画ファイル自体は1本のまま、上記の日英字幕（SRT形式または手動入力）を登録します。
   * 「詳細」タブの「言語」設定で、日本語と英語のタイトル・説明文をそれぞれ設定します。
3. **Zenn Book への埋め込み**：
   * YouTube に動画をアップロード後、各章の Markdown 内に以下の埋め込みコードを追加します：
     ```markdown
     https://www.youtube.com/watch?v=VIDEO_ID
     ```
   * Zenn は YouTube の URL をそのまま1行書くだけで、自動的にレスポンシブな動画プレーヤーとして埋め込まれます。
