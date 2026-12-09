# プロジェクト執筆方針 (Project Writing Policy)

本プロジェクトにおける技術記事（Qiita, Zenn, Dev.to）の執筆・管理方針を以下に定義する。

---

## 1. 媒体ごとの配置・言語・役割

本プロジェクトは、1つのGitHubリポジトリで以下の3つの技術情報発信サイトへの投稿を管理する。
GitHub Actionsによる自動デプロイが設定されており、`main` ブランチへ `git push` された時点で自動的に各サイトへ投稿・更新される。したがって、**コマンドラインツールからの直接投稿（publish/push）は行わない。**

| 媒体 | 配置ディレクトリ | 言語 | 主な役割・コンテンツ内容 |
| :--- | :--- | :--- | :--- |
| **Qiita** | `public/` | 日本語 | 個別の技術メモ、エラー解決、小ネタなど（検索流入重視） |
| **Zenn (記事)** | `articles/` | 日本語 | 深い技術解説、特定の技術テーマに関するシリーズ記事 |
| **Zenn (本/Book)** | `books/` | 日本語 | 開発したソフトウェアの紹介、開発ノート・体験談（ストーリー性重視） |
| **Dev.to** | `posts/` | 英語 | 英語でのOSS紹介、Zenn等で反響の大きかった技術記事の要約 |

---

## 2. コマンドラインツールの使用法とプレビュー

執筆作業の際は、インストール済みの各種CLIツールを用いて必ず手元でプレビューを行い、ユーザー（私）に確認させること。

### 使用するコマンド
* **Qiita CLI** (`@qiita/qiita-cli`):
  * 新規記事作成: `npx qiita new [記事のベースネーム]`
  * プレビュー起動: `npx qiita preview`
* **Zenn CLI** (`zenn-cli`):
  * 新規記事作成: `npx zenn new:article`
  * 新規本作成: `npx zenn new:book`
  * プレビュー起動: `npx zenn preview`
* **Dev.to CLI** (`devto-cli`):
  * 新規記事作成: `dev new [ファイル名]`
  * プレビュー（ドライランでの構成確認）: `dev push --dry-run`

### 参照文献
* [自分のエディタで記事投稿ができる、Qiita CLIの使い方](https://qiita.com/Qiita/items/666e190490d0af90a92b)
* [Qiitaの記事をGitHubリポジトリで管理する方法](https://qiita.com/Qiita/items/32c79014509987541130)
* [Zenn CLIの使い方](https://zenn.dev/ai4u_shunsuke/articles/zenn-cli-usage)
* [Zenn CLIで記事・本を管理する方法](https://zenn.dev/zenn/articles/zenn-cli-guide)
* [Zenn HTML変換ツール (GitHub)](https://github.com/zenn-dev/zenn-editor)
* [Qiita CLI (GitHub)](https://github.com/increments/qiita-cli)
* [Dev.to CLI (GitHub)](https://github.com/sinedied/devto-cli)

---

## 3. spec-craft / spec-kit の適用方針（ワークフローの議論結果）

### 適用プロセスについて
AIエージェント（Antigravity/agy）の使用制限を考慮し、以下の方針を採用する。
* **spec-kit コマンドによる厳密なワークフロー（Specify → Plan → Tasks → Implement）は毎回呼び出さない。**
* 代わりに **spec-craft の思想（Obsidianを唯一の情報源＝Single Source of Truthとして扱い、戦略を管理する）のみを適用する。**
* 具体的には、`obsidian/` 内のロードマップやタスク、本方針ドキュメントを読み合わせながら、AIは直接リポジトリ内の原稿ファイルを執筆・編集し、軽量かつ効率的に作業を進める。

### 毎回の執筆プロセス
1. **打ち合わせ（Alignment）**:
   * 執筆前にユーザーと対話し、仕様（spec-kit用に準拠した執筆方針）を定める。
   * AIが記事内容（または章構成）を提案し、ユーザーが承認した後に執筆を開始する。
2. **開発年表の作成**:
   * ソースコードの `git log` や資料（`dev-log/`）からソフトウェア開発の時系列（おおよその日付を含む「開発年表」）を割り出し、記事・本の内容候補とする。
3. **確認とコミットのルール**:
   * コマンドラインツールによるプレビューをユーザーに提示し、校正を得ること。
   * ユーザーの明示的な許可なく `git push` を行わない（`git commit` まではAIの判断で行ってよい）。

---

## 4. 執筆のための参照資料

* **開発ログ (`dev-log/`)**:
  * 過去のAI（ChatGPTやGemini等）とのやり取りが記録されている。
  * `chatgpt-20260621.txt`, `chatgpt-20260623.txt`, `chatgpt-20260629.txt`（特に20260629.txtにはZenn Booksのテンプレートや今後の進め方が記載されているため重要）。
  * **ツールインストール日とログの時系列（事実確認用の仕様）**:
    * `gemini-cli` インストール: **2025年6月29日**
    * `antigravity-cli` インストール: **2026年5月22日**
    * `spec-kit` 導入: **2025年9月7日** (最初の導入対象は `mcts-gen`、最初のログは `spec-kit-20250907.txt`)
  * **ログファイルの分類ルール**:
    * **`gemini-*.txt` (2025-07-01 〜 2025-09-07 直前)**: `spec-kit` 導入以前の `gemini-cli` による作業記録。メッセージの末尾付近に `Agent powering down. Goodbye!` があり、プロンプトが `akihiro@akihiro-Lenovo-ideapad-330-15IKB:~/文書/develop/git/akuroiwa/...$` で終わるものが該当。
    * **`spec-kit-*.txt` (2025-09-07 〜 )**: `spec-kit` 導入以降の `gemini-cli` および `antigravity-cli` (agy) での作業記録。
  * ※ `dev-log/` は `.gitignore` に指定されており、コミット対象外。
* **ソースコード (`dev-source/`)**:
  * 開発してきたソフトウェアのソースコード一式。
  * 各プロジェクトの `docs/` にあるマニュアル、`README.md`、`specs/` 内に保存されている `spec-kit` で定義された仕様方針を参照すること。
  * ※ `dev-source/` は `.gitignore` に指定されており、コミット対象外。

---

## 5. 記事内容の分類とZenn Booksの重点

執筆する記事内容は以下の2種類に大別される。

### ① 個別の技術記事
* Zenn（記事）やQiita、Dev.toに投稿する。技術の深い解説や、エラーの解決、小ネタなどを扱う。

### ② これまで開発してきたソフトウェアの紹介 (Zenn Book)
* **1ソフトウェア＝1冊の本**としてまとめ、**「開発ノート」シリーズ**としてシリーズ化する。内容は徐々に追記していく。
* シリーズとしての統一感を出すため、タイトルの命名規則、表紙の雰囲気、各章の開始フォーマットなどを統一する（例: `開発ノート #1 py-chessboardjs` などのナンバリング）。
* 本の構成にあたっては、完成したコードの解説だけでなく、以下の**「開発のプロセスと物語（思考過程）」**を重視し、失敗談や現段階の課題も含めて正直に記述する。
* 基本的な章構成は [Zenn Book 構成テンプレート](file:///home/akihiro/文書/develop/git/akuroiwa/akihiro-tech-writing/obsidian/zenn-books-template.md) を参考にして執筆する。

> **Bookで重視すべき3つの重点項目:**
> 1. **開発経緯**（なぜ作ったのか、何に苦労したのか）
> 2. **設計判断**（どのように設計したのか、どのような意思決定を行ったか）
> 3. **失敗談**（何を失敗したのか、どのように乗り越えたか、現段階の課題）

---

## 6. Zenn CLI & Markdown の重要留意点 (仕様バグ防止)

これまでのプレビュー実行等で得られた警告・エラーに対する再発防止ルールを以下に定める。

### ① スラッグ (Slug) の命名規則
* **文字数制限**: 本のディレクトリ名（スラッグ名）は **12文字以上、50文字以下** とする。
  * `chess-ant`（9文字）などは短すぎてバリデーションエラーとなるため、`dev-note-chess-ant` のように文字数を満たすよう命名する。
* **使用可能文字**: 半角小文字英数字 (`a-z0-9`)、ハイフン (`-`)、アンダースコア (`_`) のみ。

### ② config.yaml 内の topics
* 記記号やスペースは使用不可（ハイフン `-` も不可）。
* 例: 「C++」は `cpp`、「C#」は `csharp` と記述する。

### ③ 本のカバー画像 (cover)
* 本のカバー画像 (`cover.png` または `cover.jpg`) は、必ず各本のスラッグフォルダの直下（例: `books/dev-note-chess-ant/cover.png`）に配置する。
* 画像ファイルのサイズが小さい（数百KB以下）場合は、Zenn GitHub連携デプロイの仕様上のトラブル（LFSポインタの未解決バグ等）を避けるため、Git LFSを使用せず通常のGit追跡対象として生ファイルをコミットする。

### ④ Zenn Markdown 仕様の最適化
* **リンクと脚注の併記**: 本文の流れを妨げないため、長いURLリンクはアンカーテキストとして貼るか、Zennの脚注記法を利用して文末にまとめる。
  * *脚注記法例*: `本文中に記述する[^1]` と `[^1]: リンク先URLや注記`
* **非公開ログファイルの非掲載**: `dev-log/` などのGit追跡対象外の非公開ディレクトリ内にあるログファイル（例: `spec-kit-*.txt`, `gemini-*.txt` 等）は読者が参照できません。そのため、脚注にはこれらの具体的なファイルパスを記載せず、日付とコミット履歴の確認方法（Gitコマンドなど）のみを記載する方針とします。
* 詳細な記法や仕様については、Zenn公式ガイドを参照する。
  * [ZennのMarkdown記法一覧](https://zenn.dev/zenn/articles/markdown-guide)
  * [Zennのスラッグ(slug)とは](https://zenn.dev/zenn/articles/what-is-slug)
  * [Zenn CLIで記事・本を管理する方法](https://zenn.dev/zenn/articles/zenn-cli-guide)

### ⑤ Node.js バージョン管理と .nvmrc（ERR_REQUIRE_ESM 対策）
* **zenn-cli の Node.js バージョン要件**:
  * `zenn-cli@0.5.15` 以降は Node.js `v22.12.0` 以上を要求する。システムの Node.js が古い場合（例: `v22.11.0`）、`sanitize-html` 等の依存モジュールで `ERR_REQUIRE_ESM` が発生し、プレビューサーバーが起動しない。
* **.nvmrc による LTS 版への自動切り替え**:
  * プロジェクトルートに `.nvmrc`（`lts/*`）が設定されている。
  * プレビューや記事・本の管理作業を行う前に、ターミナルで **`nvm use`**（または `source ~/.nvm/nvm.sh && nvm use`）を実行することで、システム標準に関わらず即座に最新 LTS 版 Node.js に切り替わる。

---

## 7. Dev.to (`@sinedied/devto-cli` / `publish-devto`) の重要留意点

1. **GitHub Actions 自動同期と `published: false` 運用**:
   * `.github/workflows/publish-dev-to.yml` により、`main` へ `git push` されるたびに `posts/**/*.md` が Dev.to へ自動同期される（`DEVTO_TOKEN` 使用）。
   * 連投によるスパム誤判定を防ぐため、まずは全記事を `published: false`（下書き）で同期し、Dev.to 上で表示確認した上で 1 記事ずつ `published: true` に切り替えて公開する。
2. **Mermaid 図表の PNG 画像化（SVG・Git LFS 非推奨）**:
   * Dev.to（Forem）は Markdown 内の ` ```mermaid ` ブロックをネイティブ描画しない。また Mermaid が出力する SVG は `<foreignObject>` を含むため、Dev.to の画像プロキシ（Cloudinary）のサニタイズでテキストが欠落しやすい。
   * そのため、`@mermaid-js/mermaid-cli`（`mmdc`）を使い、ライト／ダーク両モードで視認できる配色と白背景（`-t neutral -b white -s 2`）で **PNG** として出力し、記事と同じフォルダ配下の `images/` に配置して相対パスで参照する。
   * `devto-cli` は相対画像パスを `https://raw.githubusercontent.com/<USER>/<REPO>/main/...` に自動変換し、同期前にオンライン存在チェックを行う。`raw.githubusercontent.com` は Git LFS ポインタ（生テキスト）を返してしまうため、**画像ファイルに Git LFS は絶対に使用せず**、通常の Git 追跡対象としてコミットする。
3. **Frontmatter & 記法ルール**:
   * `tags:` は **最大 4 つまで**（小文字英数字）。
   * YouTube 埋め込みは Liquid タグ `{% youtube VIDEO_ID %}` を使用する。
   * Zenn 独自記法（`:::message` 等）やインライン LaTeX（`$...$`）は標準 Markdown 引用やプレーンテキストへ変換する。
   * ローカルで `dev push --dry-run` 等を実行する際に `.env` を用いる場合は、`.gitignore` に `.env` が含まれていることを必ず確認する（API キー誤コミット防止）。
4. **GitHub Actions の権限（HTTP 403）および Dev.to レート制限（HTTP 429）対策**:
   * `devto-cli` は記事作成/更新後、各 Markdown の Frontmatter に `id:` や `date:` を書き戻して `main` へプッシュするため、ワークフローには必ず **`permissions: contents: write`** を明記する（未指定だと `github-actions[bot]` の push が HTTP 403 で拒否される）。
   * `sinedied/publish-devto@v2`（内部の `devto-cli`）を全ファイル一括で実行すると `concurrency: 5` で同時に複数記事を POST するため、Dev.to のバースト制限（HTTP `429 Too Many Requests`）に抵触しやすい。対策として `.github/workflows/publish-dev-to.yml` では `@sinedied/devto-cli` を **1ファイルずつ `--reconcile` 付きで順次実行し、作成/更新間のウェイト（8秒）と 429 時のリトライ待機（35秒）** を行う構成とする。
   * `--reconcile` により、すでに Dev.to 上に存在する下書きとタイトル一致で自動紐付けされ、重複作成を防げる。
