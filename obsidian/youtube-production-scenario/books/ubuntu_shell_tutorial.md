# YouTube動画制作シナリオ＆多言語メタデータ集
## 『実務で迷わない！Ubuntuシェル＆コマンドライン入門』

本書の各章に対応した、**1〜2分程度のショートデモ動画（無音・多言語字幕対応）** を制作・公開するための実務用シナリオおよび運用ドキュメント集です。

---

## 1. 公開動画＆再生リスト URL 一覧

### ① YouTube 再生リスト
* **日本語版プレイリスト**：
  [『実務で迷わない！Ubuntuシェル＆コマンドライン入門』(YouTube)](https://www.youtube.com/playlist?list=PLfdnI9Z7yNCg)
  - 説明文：
    > 『実務で迷わない！Ubuntuシェル＆コマンドライン入門』の解説・実演動画シリーズです。
    > ※音声はありません。画面右下の字幕（CC）を有効にしてご覧ください。
* **英語版プレイリスト (English)**：
  [Practical Ubuntu Linux CLI & Shell Guide (YouTube)](https://www.youtube.com/playlist?list=PLb-nH-iXrp7A)
  - 説明文：
    > Video demonstrations for "Practical Ubuntu Linux CLI & Shell Guide".
    > *No audio. Please turn on subtitles (CC) at the bottom right of the player.*
  - ※YouTubeの仕様上、再生リストの言語設定を行おうとするとポッドキャスト連絡先設定が要求される不具合・制限を回避するため、日本語用と英語用で別々の再生リストを作成・運用しています。

### ② 各章の個別動画リンク一覧

| 章 | タイトル（日） | YouTube URL |
| :---: | :--- | :--- |
| **動画 0** | 【Ubuntu Linux】Tabキー補完と man コマンドの基本（第0章） | https://youtu.be/ot5FYxgKHS4 |
| **動画 1** | 【Ubuntu Linux】フリーズ脱出・mkdir -p・神技 sudo !!（第1章） | https://youtu.be/eZd3-S_IY3Q |
| **動画 2** | 【Ubuntu Linux】容量確認（df / du）と less ページャ操作（第2章） | https://youtu.be/MLufR5VClr0 |
| **動画 3** | 【Ubuntu Linux】プロセス管理（pgrep/kill/pkill）と systemctl（第3章） | https://youtu.be/PJIDzTeL9V8 |
| **動画 4** | 【Ubuntu Linux】chmod 755の仕組みと /tmp の特殊権限（第4章） | https://youtu.be/j5vGmr0J9vc |
| **動画 5** | 【Ubuntu Linux】cat連結・エラー破棄・パイプ・cron（第5章） | https://youtu.be/stPTas_EGOI |
| **動画 6** | 【Ubuntu Linux】自作スクリプト・罫線＆点字スピナー・mkcd・snap（第6章） | https://youtu.be/m-ttzFiYYpY |
| **動画 7** | 【Ubuntu Linux】通信確認（ip/ss）・SSH config・rsync差分・ufw（第7章） | https://youtu.be/CeicOApIWbU |
| **動画 8** | 【Ubuntu Linux】端末Emacs・tr文字置換・C言語ソース探訪（第8章） | https://youtu.be/kkGOWiXyUVk |

---

## 2. 動画制作の全体設計・撮影編集Tips

### ① 撮影・編集の基本ルール
* **音声**：**原則無音（BGMなし、または静かな環境音のみ）**
  * 視聴者がオフィスや外出先でも見やすく、言語の壁をなくすため。
* **画面サイズ**：**1920 × 1080 (16:9, Full HD)**
  * ターミナルのフォントサイズは大きめ（20〜24pt推奨）に設定し、スマートフォン視聴でもコマンドが明瞭に読めるようにする。
* **コンテナ＆ビデオコーデック**：**MKV（Matroska） ＋ H.264**（SimpleScreenRecorder 推奨設定）
  * **MKVのクラッシュ耐性**：MP4は録画終了時に末尾のインデックス（moov atom）を書き込むため、録画途中でアプリがフリーズしたり容量不足で落ちた場合にファイル全体が破損します。MKVはフレーム単位で逐次書き込まれるため、万一のクラッシュ時でも強制終了の直前まで確実に映像が残ります。
  * **H.264の互換性と画質**：YouTubeや各動画編集ソフト（Kdenlive, Shotcut等）で完全対応しており、文字主体のターミナル画面が滲まずシャープに記録されます。
* **カラーテーマ**：Ubuntu標準（紫・黒背景）または Dark テーマ（背景 `#1E1E2E`、文字白・緑・オレンジ）。
* **制作の流れ**：
  1. ターミナル録画ツール（OBS Studio や SimpleScreenRecorder 等）で、各シーンのコマンド操作を撮影する。
  2. 動画編集ソフト（Kdenlive, Shotcut, DaVinci Resolve 等）で各シーンを繋ぎ合わせ、不要な待機時間をカットする。
  3. YouTube Studio に動画をアップロードし、後述の日英タイトル・概要欄・字幕（CC）を設定する。

### ② 撮影前の作業環境・ディレクトリ・ファイル構成案（クリーンなサンドボックス作成）

実機の `$HOME` 画面をそのまま撮影すると、個人名や不要なファイル、プライベートな履歴が映り込んでしまう恐れがあります。
撮影時は、専用のクリーンな作業用ディレクトリ `~/demo_workspace` を作成し、そこで各章のデモを行うことを推奨します。

#### 推奨サンドボックス構成
```text
~/demo_workspace/
├── header.txt         # 第5章: cat 連結デモ用 (タイトル行)
├── body.txt           # 第5章: cat 連結デモ用 (本文)
├── test.txt           # 第1章・第8章: nano/Emacs 編集デモ用
├── fruits.txt         # 第5章: パイプ・ソートデモ用 (単語リスト)
├── backup/            # 第1章: cp -rf コピー先ディレクトリ
└── project/           # 移動・相対パス操作用ディレクトリ
~/.local/bin/          # 第6章: PATH追加・自作コマンド配置用ディレクトリ
```

#### サンドボックス一括セットアップ用ワンライナー
撮影開始前に、以下のコマンド群を端末に貼り付けて実行するだけで、全章のデモに必要なダミー環境が一瞬で整います。
（※長いプロンプトによる画面圧迫やユーザー名の映り込みを防ぐため、プロンプト短縮 `export PS1` も自動適用されます）

```bash
# 1. プロンプト短縮（画面をスッキリさせ、入力行の視認性を確保）
export PS1='alice@wonderland:\w\$ '

# 2. 撮影用作業ディレクトリの作成と移動
mkdir -p ~/demo_workspace/{backup,project}
cd ~/demo_workspace

# 3. 第5章の cat 連結・パイプ用サンプルの作成
echo -e "=== Linux Daily Report ===\nDate: 2026-11-02" > header.txt
echo -e "Status: All services operational.\nCPU Load: Normal" > body.txt
echo -e "banana\napple\norange\napple\ngrape" > fruits.txt

# 4. 第1章・第8章のエディタ・操作用サンプルの作成
echo -e "Welcome to Ubuntu Terminal!\nPress Ctrl+C to abort." > test.txt

# 5. 第6章の自作コマンド用ディレクトリの確認作成
mkdir -p ~/.local/bin

echo "撮影用デモ環境の準備が完了しました: $(pwd)"
```

#### 撮影終了後のクリーンアップ用コマンド
すべての撮影や取り直しが完了したら、以下を実行して作業ディレクトリと作成した自作コマンドを綺麗に消去できます。

```bash
rm -rf ~/demo_workspace
rm -f ~/.local/bin/spin
```

### ③ 撮影時のセキュリティ＆録画Tips（sudo パスワード漏洩防止とテンポアップ）

動画内で `sudo !!` や `sudo ss -tulpn` などの管理者コマンドを実演する際、**「パスワードの漏洩」を防ぎ、かつ動画をテンポよく撮影するための実践的なテクニック**です。

#### 1. ターミナルの基本仕様と漏洩リスク
- **基本仕様**：Ubuntu のデフォルト設定では、`sudo` のパスワード入力時は画面に文字もアスタリスク（`*`）も一切表示されません。そのため、画面にパスワード文字列そのものが映り込む心配は基本的にありません。
- **潜むリスク**：
  - プロンプトが表示される前やコマンド終了後に、焦って通常のシェルプロンプト（`user@host:~$ `）にパスワードを生の平文で打ち込んでしまい、画面に録画されてしまう事故。
  - タイピング時の打鍵時間やマイクのキーストローク音から、パスワードの桁数を推測されるリスク。

#### 2. 最善の解決策：録画開始前の `sudo -v`（事前キャッシュ）
録画ボタン（SimpleScreenRecorder の開始）を押す直前に、ターミナルで以下のコマンドを実行しておきます。

```bash
$ sudo -v
[sudo] password for akihiro: (ここでパスワードを入力)
```

- **効果**：
  - `sudo -v`（validate）は、資格情報のタイムスタンプを更新するコマンドです。
  - 一度認証を通しておくと、Ubuntu のデフォルト設定により **15分間** はパスワード入力が免除（キャッシュ）されます。
  - **メリット**：録画中に実行する `sudo !!` や `sudo ufw status` が**パスワード入力を一切求められずに即座に実行**されます。パスワード漏洩リスクが完全にゼロになり、動画のテンポも極めてスムーズになります。

### ④ キー入力の可視化：オンスクリーンキーボード（GJK OSK）のセットアップ手順

ショートカットキー（`Ctrl + C`、`Ctrl + Z`、`Tab`、`Alt + .` など）は、打鍵している手元が画面に映らないため、視聴者に伝わりにくいという課題があります。
画面上に押下したキーをリアルタイム表示するため、GNOME Shell 機能拡張の「GJK OSK」を導入します。

#### インストールと有効化手順
Ubuntu デスクトップの標準状態に不要な影響を与えないよう、機能拡張マネージャ経由で導入します。

1. **機能拡張マネージャのインストール**：
   ```bash
   sudo apt update && sudo apt install -y gnome-shell-extension-manager
   ```
2. **Extension Manager（機能拡張マネージャ）の起動**：
   アプリケーション一覧から「機能拡張マネージャ（Extension Manager）」を起動します。
3. **GJK OSK のインストールと有効化**：
   - 「探す（Browse）」タブを開き、検索バーに `GJK OSK` と入力します。
   - 検索結果の「GJK OSK」の「インストール」ボタンをクリックします。
   - 「インストール済み（Installed）」タブで、GJK OSK がオン（有効）になっていることを確認します。
4. **撮影時の効果**：
   - ターミナル操作中に押下した `Ctrl`、`Alt`、`Tab` などの修飾キーやキー入力が画面上にオンスクリーン表示され、初心者視聴者にとっても「今何のキーを押したのか」が一目で理解できるようになります。

### ⑤ 編集・出力時の解像度・アスペクト比と縞模様（モアレ）の知見

OpenShot Video Editor や各種動画編集ソフトでターミナル動画をレンダリングする際、以下の実践的な知見が得られました。

1. **解像度の非整数倍スケーリングによる縞模様（モアレ）の発生**:
   - ノートPC等の標準画面（1366 × 768）で撮影した動画を、編集ソフトで HD 720p（1280 × 720）に出力すると、横幅の縮小率（1366 / 1280 ≈ 1.067倍）が非整数倍になります。
   - このリサンプリング（補間処理）によって、ターミナルの1ピクセル単位の細いフォントや罫線素子に干渉縞（モアレ / 縞模様）やかすかな滲みが発生します。
2. **独自プロファイル（1360 × 768）による改善**:
   - 1366 × 768 そのままだと、動画コーデック（H.264）のブロック分割単位（8または16の倍数：1366は16で割り切れない）の都合により、右端の映像が乱れる現象が発生します。
   - 16の倍数である **1360 × 768** の独自プロファイルに調整することで、右端の乱れを解消し、より安定した出力を得ることができます。
3. **動画作り直しの要否に関する判断基準**:
   - 多少の縞模様が存在していても、文字やコマンドが読めないレベルでなければ、**動画を作り直す必要はありません**。
   - YouTube 側の再エンコード処理や、スマートフォン等の小型ディスプレイでの縮小表示によって、視覚的には十分にクリアで読みやすい状態が保たれるため、現行の 720p / MP4 出力のままで実用上全く問題ありません。

### ⑥ SRT 字幕ファイルの仕様とミリ秒ルール

本シリーズの字幕ファイルは、すべて標準的な SubRip（`.srt`）形式で作成・ダウンロード済みです。

1. **ミリ秒表記（`,000`）の必須ルール**:
   - SRT 規格では、タイムコードの書式が `hh:mm:ss,ms` と定められており、**ミリ秒がゼロの場合でも `,000` を必ず明記** する必要があります（例: `00:00:10,000 --> 00:00:14,000`）。
   - カンマやミリ秒を省略した形式（`00:00:10` 等）では、YouTube Studio で取り込みエラーになるか時刻が正しく解釈されません。
2. **表示時間の設計**:
   - 原則として **1字幕あたり 4.0秒** の表示時間を確保しています。
   - 次の字幕との間隔が短い箇所（4.3秒未満）は、字幕同士が重なってチラつかないよう、**「次の字幕開始時刻の 0.3秒前」** で自動的に切り替える安全設計にしています。
3. **作成済み字幕ファイル（全18ファイル）**:
   - `ch00_tab-completion-and-man-pages.{ja,en}.srt`
   - `ch01_ctrl-c-mkdir-and-sudo-bang-bang.{ja,en}.srt`
   - `ch02_df-du-and-less-pager.{ja,en}.srt`
   - `ch03_pgrep-pkill-kill-and-systemctl.{ja,en}.srt`
   - `ch04_chmod-755-and-sticky-bit.{ja,en}.srt`
   - `ch05_cat-redirect-pipe-and-cron.{ja,en}.srt`
   - `ch06_shell-scripts-spinners-mkcd-and-snap.{ja,en}.srt`
   - `ch07_ip-ssh-config-rsync-and-ufw.{ja,en}.srt`
   - `ch08_terminal-emacs-tr-and-coreutils-source.{ja,en}.srt`

### ⑦ 個人情報保護と YouTube Studio 設定の注意点

1. **動画内の個人情報漏洩チェックリスト**:
   - **プロンプト**: 冒頭の `export PS1='alice@wonderland:\w\$ '` で実機のユーザー名・ホスト名・パスを隠蔽。
   - **ネットワーク**: `ip -4 a` や `ip -br a` を使用し、物理MACアドレスや長大なIPv6（GUA）の映り込みを回避。実機での実行結果表示において機密・個人情報に該当する箇所は、動画編集（OpenShot等）でマスキング処理（ぼかしや覆い）を実施。
   - **SSH/サーバー情報**: `ssh -Tv` などの詳細デバッグ出力は、内部の鍵パスやユーザー名、フィンガープリントが大量に出力されるため動画内での表示は避ける。
   - **サーバー側認証ファイル**: `~/.ssh/authorized_keys` の中身（公開鍵ハッシュ）も画面に映さずカット。
2. **YouTube Studio の言語・字幕設定トラブル回避**:
   - **動画の元言語設定**: 「動画の言語」が未設定だと英語字幕の追加ができないトラブルが発生するため、必ず「動画の言語：日本語」を明示設定する。
   - **FCC規制申告**: 「このコンテンツはアメリカのテレビで放送されたことがありません」を選択しても字幕追加機能には影響しない。
   - **概要欄・タイトルの多言語対応**: 日本語版と英語版を併記せず、YouTube Studio の多言語機能を利用してそれぞれの言語設定画面に入力する。
   - **動画タイトルの禁止文字（山カッコ `<` `>`）**: YouTube のタイトル欄では、HTMLタグと誤認されるのを防ぐセキュリティ仕様のため、不等号・山カッコ（`<` や `>`）を使用できない（保存時に弾かれる）。そのため、リダイレクト記号を含む【動画 5】の英語タイトルでは `2> /dev/null` をそのまま使わず、`2>` を削除して `/dev/null` とした（例: `Linux Data Streams: File Concatenation, /dev/null, Piping, cron (Ch.5)`）。

---

## 3. 各章ごとの撮影シナリオ＆字幕（テロップ）台本

---

### 【動画 0】はじめに：Tab補完とマニュアル検索
* **テーマ**：入力の手間を9割省くTab補完と、コマンド仕様の調べ方
* **YouTube URL**：https://youtu.be/ot5FYxgKHS4
* **SRTファイル**：`ch00_tab-completion-and-man-pages.{ja,en}.srt`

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
  Ubuntuシェル入門の導入編。入力の手間を省くTab自動補完と、manコマンドのセクション番号の使い分けを実演します。
  ※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
  テキスト教材（Zenn Book）：https://zenn.dev/...
* **概要欄（英）**：
  Quick demonstration of Tab completion and man command sections in Ubuntu Linux.
  *This video has no audio. Please enable subtitles (CC) to follow along.*
  Companion Guide (Zenn Book): https://zenn.dev/...
* **字幕（CC）テキスト**：
  * [00:00:09,000] 入力の手間を減らすTab補完 (Save typing with Tab completion)
  * [00:00:17,000] Tabキーを1回押すと自動補完 (Press Tab once to autocomplete)
  * [00:00:33,000] Tabキーを2回押すと候補一覧 (Press Tab twice to list candidates)
  * [00:01:30,000] man 1 (コマンド) と man 5 (設定ファイル) (man 1 for commands, man 5 for configs)

---

### 【動画 1】第1章：パニック脱出とディレクトリ移動・履歴
* **テーマ**：フリーズからの脱出、`cd -`、神ワザ `sudo !!`
* **YouTube URL**：https://youtu.be/eZd3-S_IY3Q
* **SRTファイル**：`ch01_ctrl-c-mkdir-and-sudo-bang-bang.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：緊急脱出と一時退避**
   * 入力：`ping 8.8.8.8` → `Ctrl + C` で強制停止。
   * 入力：`nano test.txt` → `Ctrl + Z` で一時停止 → `fg` で復帰 → 保存せず終了。
2. **シーン2：深い階層作成（mkdir -p）、特殊変数 $_、丸ごとコピー（cp -rf）**
   * 入力：`cd /var/log` → `cd /home` → `cd -`（一瞬で `/var/log` に戻る）。
   * 入力：`mkdir -p foo/bar/baz && cd "$_"`（深い親階層ごと一撃作成し、直前コマンドの最後の引数 `$_` で一発移動！）。
   * 入力：`cd ~/demo_workspace && cp -rf foo backup/`（ディレクトリを再帰的かつ確認なしで一括コピー）。
3. **シーン3：履歴と sudo !!**
   * 入力：`systemctl restart nginx`（Permission denied で失敗）。
   * 入力：`sudo !!`（打ち直さずに管理者権限で再実行成功）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】フリーズ脱出・mkdir -p・神技 sudo !!（第1章）
* **タイトル（英）**：Linux Terminal Basics: Ctrl+C, mkdir -p, and sudo !! (Ch.1)
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:10,000] 暴走処理は Ctrl+C で強制中断 (Interrupt running processes with Ctrl+C)
  * [00:00:39,000] Ctrl+Z で一時停止、fg で復帰 (Suspend with Ctrl+Z, resume with fg)
  * [00:02:40,000] cd - で直前のディレクトリに戻る (Use 'cd -' to return to previous directory)
  * [00:02:49,000] mkdir -p foo/bar/baz && cd "$_" で深い階層も一括作成＆即移動 (mkdir -p and cd "$_" for deep directories)
  * [00:03:02,000] cp -rf でフォルダを一括強制コピー (Copy directories recursively and without prompt with cp -rf)
  * [00:03:47,000] 権限エラーは sudo !! でやり直す (Fix permission denied with 'sudo !!')

---

### 【動画 2】第2章：容量確認（df/du）とファイル閲覧（less）
* **テーマ**：`df` と `du` の使い分け、Vimキーで操作する `less`
* **YouTube URL**：https://youtu.be/MLufR5VClr0
* **SRTファイル**：`ch02_df-du-and-less-pager.{ja,en}.srt`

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
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:00,000] df -h でディスク全体の空きを確認 (Check overall disk space with df -h)
  * [00:00:12,000] du -sh * でフォルダごとの容量を特定 (Find large folders with du -sh *)
  * [00:00:37,000] less は Vim と同じ j/k でスクロール (Scroll in less using Vim keys: j/k)
  * [00:01:32,000] tail -f でログをリアルタイム監視 (Monitor logs in real-time with tail -f)

---

### 【動画 3】第3章：プロセス管理（pgrep/pkill/kill）と systemctl
* **テーマ**：バックグラウンド実行、誤爆を防ぐプロセス制御（pkill -f / kill）、PIDによる再起動確認
* **YouTube URL**：https://youtu.be/PJIDzTeL9V8
* **SRTファイル**：`ch03_pgrep-pkill-kill-and-systemctl.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：プロセスのバックグラウンド実行・複数プロセスの検索・安全な終了**
   * 事前状態（または入力）：`sleep 3600 &`（既存の別プロセスが動いている状況を作る）。
   * 入力：`sleep 100 &`（今回のデモ用プロセスをバックグラウンド実行）。
   * 入力：`pgrep -a sleep`（`sleep 3600` と `sleep 100` の両方が引数付きで表示される）。
   * 入力：`pkill -f 'sleep 100'`（`sleep 3600` を誤爆させずに引数指定で終了させるモダンな方法を実演）。
   * （再度 `sleep 100 &` を起動した上で）
   * 入力：`kill [sleep 100のPID]`（PIDを指定してピンポイントに安全終了させる古典的・確実な方法を実演）。
   * 入力：`pgrep -a sleep`（`sleep 3600` だけが残り、`sleep 100` だけが確実に消えたことを確認）。
   * （後片付けとして `pkill -f 'sleep 3600'` で全消去）。
2. **シーン2：Nginx サービスの管理と PID による再起動確認**
   * 入力：`sudo systemctl status nginx`（状態確認）。
   * 入力：`systemctl show --property=MainPID --value nginx`（再起動前のメイン PID を確認）。
   * 入力：`sudo systemctl restart nginx`（沈黙の再起動）。
   * 入力：`systemctl show --property=MainPID --value nginx`（PID の変化で確実に再起動されたことを確認！）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】プロセス管理（pgrep/kill/pkill）と systemctl（第3章）
* **タイトル（英）**：Linux Process & Service Management: pgrep, kill, pkill, systemctl (Ch.3)
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:00,000] コマンド末尾の & でバックグラウンド実行 (Run in background with &)
  * [00:00:06,000] pgrep -a で引数まで含めて複数プロセスを確認 (Inspect processes and arguments with pgrep -a)
  * [00:00:20,000] pkill -f 'sleep 100' で他の sleep を誤爆させずに終了 (Avoid collateral kill with pkill -f)
  * [00:00:55,000] kill PID で特定のプロセスを安全に終了 (Terminate safely by PID using kill)
  * [00:02:20,000] systemctl restart は沈黙するため PID で再起動を確認する (Verify silent restarts via MainPID)

---

### 【動画 4】第4章：権限・chmod 755 と /tmp の秘密
* **テーマ**：パーミッションの2進数スイッチと特殊権限（Sticky Bit）
* **YouTube URL**：https://youtu.be/j5vGmr0J9vc
* **SRTファイル**：`ch04_chmod-755-and-sticky-bit.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：パーミッションの確認と変更**
   * 入力：`touch script.sh && ls -l script.sh`（`-rw-rw-r--` を確認）。
   * 入力：`chmod u+x script.sh && ls -l script.sh`（自分だけに実行権限を付与：`-rwxrw-r--` に変化！）。
2. **シーン2：sudo -i による安全な root 昇格**
   * 入力：`sudo -i`（rootシェル起動）→ `pwd`（`/root` を確認）→ `Ctrl + D` で即戻る。
3. **シーン3：/tmp の Sticky Bit（1777）**
   * 入力：`ls -ld /tmp`（末尾が `t` になっていることを確認）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】chmod 755の仕組みと /tmp の特殊権限（第4章）
* **タイトル（英）**：Linux Permissions: chmod 755 & Sticky Bit in /tmp (Ch.4)
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:00,000] r(4) + w(2) + x(1) の足し算スイッチ (Permissions are binary switches: 4, 2, 1)
  * [00:00:11,000] chmod u+x で自分だけに安全に実行権限を付与 (Grant execute permission to owner with chmod u+x)
  * [00:00:30,000] sudo -i で安全に root シェルへ入る (Enter root shell safely with sudo -i)
  * [00:01:12,000] /tmp の末尾 't' は他人に消されない保護 (Sticky Bit 't' prevents accidental deletion)

---

### 【動画 5】第5章：I/Oリダイレクト・パイプライン・cron
* **テーマ**：データの配管（cat連結・2> /dev/null・パイプ）、自動実行 cron
* **YouTube URL**：https://youtu.be/stPTas_EGOI
* **SRTファイル**：`ch05_cat-redirect-pipe-and-cron.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：ファイル連結と 2> /dev/null の3段階実験**
   * 入力：`cat header.txt body.txt > report.txt`（2つのファイルを連結して新規作成）。
   * 入力：`echo "=== End of Report ===" >> report.txt`（末尾に追記）。
   * 入力：`find /root -name ".bash*"`（一般ユーザーで実行：エラー発生を確認）。
   * 入力：`find /root -name ".bash*" 2> /dev/null`（エラーを捨てて画面をクリーンにする）。
   * 入力：`sudo find /root -name ".bash*"`（sudoで本物のファイル `/root/.bashrc` を表示）。
2. **シーン2：パイプライン連携**
   * 入力：`cat /etc/passwd | cut -d: -f1 | sort | head -n 5`
3. **シーン3：crontab の確認と階層**
   * 入力：`crontab -l`（ユーザー個別設定の確認）。
   * 入力：`ls -l /etc/cron.daily/`（システム管理用日次 cron スクリプト一覧）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】cat連結・エラー破棄・パイプ・cron（第5章）
* **タイトル（英）**：Linux Data Streams: File Concatenation, /dev/null, Piping, cron (Ch.5)（※山カッコ禁止のため 2> を省略）
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:25,000] cat f1 f2 > f3 で複数ファイルを1つに連結 (Concatenate files using cat f1 f2 > f3)
  * [00:00:55,000] 2> /dev/null で権限エラーを完全に消去 (Discard permission errors with 2> /dev/null)
  * [00:01:00,000] sudo find で本物のファイルを表示 (View real files using sudo find)
  * [00:01:11,000] パイプ | でコマンド同士を繋ぐ (Chain commands together using pipes |)
  * [00:01:20,000] crontab -l で登録済みジョブを確認 (Inspect scheduled jobs with crontab -l)

---

### 【動画 6】第6章：自作スクリプト・アニメーション・Ubuntu PATH・パッケージ管理
* **テーマ**：自作スクリプト、罫線素子＆ブレイルスピナー、自作関数 `mkcd`、snap/apt 管理
* **YouTube URL**：https://youtu.be/m-ttzFiYYpY
* **SRTファイル**：`ch06_shell-scripts-spinners-mkcd-and-snap.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：自作スクリプトとオプション切り替え式スピナー**
   * 入力：`cat << 'EOF' > spinner.sh ...`（罫線素子 `SPIN=('│' '╱' '╌' '╲')` と `--braille` オプション対応スクリプトを作成）。
   * 入力：`chmod u+x spinner.sh`
   * 入力：`./spinner.sh`（デフォルト：幾何学的にブレない罫線素子回転！）。
   * 入力：`./spinner.sh --braille`（オプション：滑らかな点字ブレイル回転！）。
2. **シーン2：自作関数 mkcd（スペース安全設計）**
   * 入力：`mkcd "My Project Folder"`（ダブルクォート囲みでもスペース入りでも `dir="$*"` で安全に作成＆移動）。
3. **シーン3：~/.local/bin で ./ を不要にする**
   * 入力：`mv spinner.sh ~/.local/bin/spin`
   * 入力：`cd /tmp && spin`（どこからでも自作コマンドとして実行可能！）。
4. **シーン4：パッケージ管理（snap と apt clean）**
   * 入力：`snap list`（Snap アプリ一覧の確認）。
   * 入力：`sudo apt clean`（OSアップグレード前に不要な deb キャッシュを消去）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】自作スクリプト・罫線＆点字スピナー・mkcd・snap（第6章）
* **タイトル（英）**：Writing Shell Scripts: Advanced Spinners, Robust mkcd, and Snap (Ch.6)
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:17,000] chmod u+x で自分だけに安全に実行権限を付与 (Grant execute permission to owner with chmod u+x)
  * [00:00:35,000] 罫線素子 ─ │ やブレイル点字でブレないスピナー (Stable spinners using box-drawing & Braille)
  * [00:00:48,000] dir="$*" を使った mkcd でスペース入りフォルダも一括作成＆移動 (mkcd handles spaces safely with dir="$*")
  * [00:01:13,000] ~/.local/bin に置けばどこからでも起動できる (Put scripts in ~/.local/bin for global access)
  * [00:01:40,000] snap list や apt clean でパッケージをスマートに管理 (Manage packages cleanly with snap and apt clean)

---

### 【動画 7】第7章：通信確認（ip/ss）・SSH config・rsync差分・ufw
* **テーマ**：個人情報保護のネットワーク確認、SSH鍵共存と config 自動化（my-server1 / my-server2）、rsync差分転送、ufw ポート追加＆安全削除
* **YouTube URL**：https://youtu.be/CeicOApIWbU
* **SRTファイル**：`ch07_ip-ssh-config-rsync-and-ufw.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：個人情報を保護しつつネットワーク状態を確認する**
   * 入力：`ip -4 a`（MACアドレスや長大なIPv6を隠し、ローカルIPv4だけをスッキリ表示）。
   * 入力：`ip -br a`（Brief表形式で各インターフェースの状態とIPを1行ずつ確認）。
   * 入力：`tail -n 1 /etc/hosts`（名前解決 `192.168.1.4  server-node` を確認）。
   * 入力：`ping -c 3 8.8.8.8`（3回だけ送信して疎通確認）。
   * 入力：`sudo ss -tulpn`（LISTEN状態のポートとプロセス一覧）。
2. **シーン2：鍵の共存と、手動 `-i` 指定による接続・転送の手間**
   * 入力：`ls -l ~/.ssh/`（既存の `id_rsa` がある状態を確認）。
   * 入力：`ssh-keygen -t ed25519 -f ~/.ssh/id_demo`（デモ用 Ed25519 鍵ペアを生成）。
   * 入力：`ssh -i ~/.ssh/id_demo akuroiwa@192.168.1.4`（手動 `-i` で接続確認 → `exit`）。
   * 入力：`scp -i ~/.ssh/id_demo -r ~/demo_workspace akuroiwa@192.168.1.4:~/`（手動 `-i` でディレクトリ丸ごと転送）。
3. **シーン3：`~/.ssh/config` による自動化（my-server1 と my-server2）**
   * 入力：`cat ~/.ssh/config`（IP直接指定の `my-server1` と、/etc/hosts指定の `my-server2` を表示）。
   * 入力：`ssh my-server1`（IP直接指定版へ一発ログイン → `exit`）。
   * 入力：`ssh my-server2`（/etc/hosts経由版へ一発ログイン → `exit`）。
   * 入力：`ssh -Tv my-server1`（`-v` で指定した鍵 `id_demo` が自動提示される様子を確認）。
4. **シーン4：`rsync` による差分転送（`-v` の視覚効果）**
   * 入力：`echo "=== Update: Backup completed ===" >> ~/demo_workspace/report.txt`（ローカルで差分を発生）。
   * 入力：`rsync -avz ~/demo_workspace my-server1:~/`（更新された `report.txt` だけが画面上に転送表示される様子を可視化！）。
5. **シーン5：ufw ファイアウォールの安全なポート追加と番号指定削除**
   * 入力：`sudo ufw status numbered`（既存のルール番号を確認）。
   * 入力：`sudo ufw allow 80/tcp`（Web用の 80番ポートを追加）。
   * 入力：`sudo ufw status numbered`（80番が追加されたことを確認）。
   * 入力：`sudo ufw delete [80番の番号]`（追加したルールを番号指定でサクッと削除）。
   * 入力：`sudo ufw status numbered`（元通りになったことを確認）。
   * （※セキュリティ保護のため、サーバー側の `authorized_keys` 編集シーンは画面に映さずカット）

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】通信確認（ip/ss）・SSH config・rsync差分・ufw（第7章）
* **タイトル（英）**：Ubuntu Network Essentials: ip, SSH config, rsync, and ufw (Ch.7)
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:00,000] ip -4 a や ip -br a で余計な情報を隠して確認 (Inspect IPs cleanly with 'ip -4 a' & 'ip -br a')
  * [00:01:13,000] ssh -i で鍵を手動指定して接続・転送 (Connect and transfer with manual 'ssh -i')
  * [00:02:00,000] ~/.ssh/config で my-server1 / my-server2 へ一発接続 (Auto-connect via config: IP & host aliases)
  * [00:03:27,000] rsync -avz で変更ファイルだけを差分転送 (Sync only modified files efficiently with rsync)
  * [00:03:43,000] ufw allow 80/tcp で追加し番号指定で安全削除 (Add port 80 in ufw and delete safely by number)

---

### 【動画 8】第8章：端末Emacs・ハッカーの文字置換・オープンソースの深淵
* **テーマ**：`emacs -nw`、`tr` 文字シフト（HAL→IBM）、`apt source` で本物のCコードを見る
* **YouTube URL**：https://youtu.be/kkGOWiXyUVk
* **SRTファイル**：`ch08_terminal-emacs-tr-and-coreutils-source.{ja,en}.srt`

#### 撮影シーンとコマンド
1. **シーン1：ターミナル内で動かす Emacs**
   * 入力：`emacs -nw test.el`（端末内でEmacs起動）。
   * 入力：HAL-8000のLispコードをコピー＆ペーストし、直後のカーソルで`M-x eval-last-sexp`。
   * 入力：`Ctrl + x` 続けて `Ctrl + c`（安全に脱出）。
2. **シーン2：ハッカーのユーモア（HAL-8000 から IBM.9111 へ）**
   * 入力：`echo "HAL-8000" | tr 'HAL\-80' 'IBM.91'`（1文字ずつシフトして有名トリビアを再現）。
3. **シーン3：オープンソースの深淵（C言語版 GNU coreutils の探訪）**
   * （※事前準備：事前に「ソフトウェアとアップデート」GUI等で「ソースコード」にチェックを入れ、`deb-src` を有効化しておく。動画は現行の Ubuntu 24.04 LTS 環境での C言語オリジナル版で撮影）
   * 入力：`apt source coreutils`（ソースコードをダウンロード）。
   * 入力：`ls coreutils-*/src/`（`ls.c` や `chmod.c` が並んでいる画面を見せる）。
   * 入力：`head -n 30 coreutils-*/src/chmod.c`（本物のC言語ロジックをチラ見せ！）。

#### YouTube メタデータ
* **タイトル（日）**：【Ubuntu Linux】端末Emacs・tr文字置換・C言語ソース探訪（第8章）
* **タイトル（英）**：Terminal Emacs, tr Character Shift, & Inspecting Coreutils C Source (Ch.8)
* **概要欄（日追記）**：※本動画は音声がありません。字幕（CC）を有効にしてご覧ください。
* **概要欄（英追記）**：*This video has no audio. Please enable subtitles (CC) to follow along.*
* **字幕（CC）テキスト**：
  * [00:00:00,000] emacs -nw で端末内で直接エディタを起動 (Run Emacs inside the terminal with -nw)
  * [00:00:55,000] 脱出キーは Ctrl+x に続けて Ctrl+c (Exit Emacs with Ctrl+x Ctrl+c)
  * [00:01:04,000] tr 'HAL-80' 'IBM.91' で1文字ずらすハッカー文化 (tr character shift: HAL-8000 to IBM.9111)
  * [00:01:26,000] apt source coreutils で本物のC言語ソースを入手 (Download real C source code with apt source)
  * [00:01:46,000] 身近なコマンドもすべてオープンソースのプログラム (Every command is an open source C program)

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
