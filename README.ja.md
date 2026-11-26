[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**画面の上部に常駐し、 AI コーディング エージェント ( Windows 、 Linux 、および macOS ) を監視する小さなヘルパーです。彼の Android アプリは、独自のネットワークを介して携帯電話をリンクします。**

プレス `Ctrl+Alt+N` そして、Tobi が立ち寄って、Claude Code が何をしているかを示します。つまり、思考、読み取り、ファイルの編集、コマンドの実行です。ワンクリックでエージェントのリクエストを許可または拒否し、エージェントにファイルをドロップし、クロードとチャットし、作業を中断することなく Telegram 、Gmail、その他のメールを読みます。

**テレメトリもアカウントもありません。** オープンソース、Apache 2.0 。

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="バージョン">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux | AppImage |デブ |回転数">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="星">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : エージェントの許可リクエストがある画面上部の島">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Windows用ダウンロード"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Linux用ダウンロード"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="macOS用ダウンロード"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="新着情報"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="機能: エージェント、権限、ターミナルと VS コード、GitHub、チャット、キャラクター">

<details>
<summary><b>機能の詳細</b></summary>

### 🤖 ライブエージェント

Claude Code 、 Codex 、 Cursor、Gemini CLI 、Antigravity、Copilot CLI 、OpenCode、Amp、Claude Desktop など。セッションの各ステップがウィンドウに表示され、エージェントが何を読み取り、編集し、実行したかが表示されます。ファイルを編集すると、その名前が次のように表示されます。 `+N −M`, クリックすると差分全体が開きます。差分より, **コード** 独自のウィンドウでファイルを開きます。ライブで、行番号、色、エージェントの改行がマークされ、編集モードで変更できます (Ctrl+S で保存します。その間にエージェントがファイルを書き込んだ場合、何も上書きされません)。セッションのフォルダー内のファイルのみが開かれ、次のようなシークレットは開かれません。 `.env` またはキーを選択し、このコンピュータ上でのみ表示します。タスクが完了すると、Tobi は幸せな小さなジャンプをします。

### ✅ 許可と質問

Claude Code の許可リクエストには次のものが含まれます **許可 / 拒否 / 常に**. `AskUserQuestion` プロンプトでは、一度に最大 4 つの質問がウィンドウに直接表示されます。カードはあなたが答えるまで残ります。折りたたんで戻ってきます `Ctrl+Alt+A`.

### 🧑‍ 💻 ターミナルと VS コード

`Ctrl+Alt+T` セッションのウィンドウを前面に表示します。 diff 内の 1 つのボタンで、VS コードで編集されたファイルが開きます。

### 🔌 GitHubとサービス

Open PRs, review requests and CI status on GitHub , plus Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify and YouTube Music (a mini player: play and pause, next, previous, seek and volume), each in its own colored pill with a little Tobi .キーはシステム キーストアに存在します: Windows Credential Manager、Linux のシークレット サービス (GNOME キーリング、KWallet)、または macOS のキーチェーン。

### 💬 チャットとファイル

Claude、OpenAI、Gemini、DeepSeek、Qwen、Moonshot、または独自のキーを使用してローカル モデル ( Ollama 、 LM Studio) とチャットします。ファイルをウィンドウにドロップします。Tobi が箱に変わり、それを飲み込み、それに関する質問に答えます。

### ✈️ Telegram 、メールおよび WhatsApp (実験的)

アイランド内の未読チャット: チャットを開いて最後のメッセージを読んで返信します (Enter で送信、Shift+Enter で改行)。メッセージをクリックすると、サイズ変更可能なウィンドウでメッセージが開きます。選択可能なテキスト、写真 (Telegram)、およびテキストまたは写真をコピーするためのボタンがすべて表示されます。 Telegram は、自分の API ID (my.telegram.org から無料)、電話番号、および Telegram が送信するコードを使用して、自分のアカウントでサインインします。 Gmail は独自の Google OAuth クライアントでサインインし (ブラウザが Google のページを開きます)、未読メールを一覧表示し、メッセージをプレーン テキストとして開き、返信したり、新しいメッセージを書いたり、ゴミ箱にアーカイブしたり削除したりすることができます。他のメールボックス (Yandex、Mail.ru、Yahoo、iCloud、または独自のサーバー) は、アプリ パスワードを使用して IMAP 上で動作します。 WhatsApp はこのコンピューター上のゲートウェイを通過します。デフォルトではすべてオフになっており、メッセージはメモリ内にのみ保持され、どこにも書き込まれません。: **設定 → 統合**.

### 🫥 アイドル時に非表示にする

Tobiには何も表示されませんが、画面の上部には何も表示されません。 `Ctrl+Alt+N` そしてあなたのエージェントの要求が彼を連れ出します。消す **設定→アイドル時に非表示にする** ポインタが上端に触れたときに顔を覗かせます。

### 🎭 キャラクター

Tobi は点滅し、カーソルを追い、歓声を上げ、居眠りし、突かれると不平を言い、歩き続けるとめまいを感じます。彼をデスクトップにドラッグするか、右クリックしてワードローブを表示します。彼はまた、季節に応じて自分でドレスアップします。 29 サウンドはすべてコードで合成されます。

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="キーボード ショートカット: Tobi を開く、チャット、リクエスト、ターミナル、錠剤、サウンド">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Tobi の状態: アイドル、思考、作業、必要、完了、睡眠">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="数字で見ると: MB 9 台、テレメトリなし、エージェント 10 人以上、12 言語、29 サウンド">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="ロードマップ: 最新リリース、次に来るもの、既知のギャップ">

<details>
<summary><b>インストール</b></summary>

**Windows10か11。** ダウンロード [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) または [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi)。インストーラーはまだ署名されていないため、SmartScreen は警告を出します: **詳細→とにかく走る**.

**Linux (x86_64)。** ダウンロード [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` それを実行するか、 `.deb` / `.rpm` からの [リリース](https://github.com/sailxx/Tobi/releases/latest)。アイランドは、 KDE 、 COSMIC 、および wlroots コンポジタではレイヤー シェル サーフェスとして上端に位置し、 GNOME では XWayland または X11 を介して配置されます (「 [プラットフォーム](#platforms)).

**macOS11以降。** ダウンロード [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Appleシリコン）または [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) を選択し、Tobi をアプリケーションにドラッグします。アプリはアドホック署名されており、 **公証されていない** (有料の Apple Developer アカウントが必要です）ので、macOS は最初の起動を拒否します。アプリを右クリックして、 **開ける**, または走る `xattr -dr com.apple.quarantine /Applications/Tobi.app` 一度。

次に、Tobiを開きます (`Ctrl+Alt+N`) → **設定 → エージェント** Claude Codeを接続します。 Tobiがバックアップします `~/.claude/settings.json` 変更を書き込む前に変更を表示します。インターフェイスはデフォルトではロシア語です。切り替えてください **設定→言語**.

</details>

<a id="platforms"></a>

<details>
<summary><b>プラットフォームと既知の制限</b></summary>

CI は、変更ごとに Windows 、Ubuntu、および macOS 上で Tobi をビルドおよびテストしており、リリースには 3 つすべてが含まれています。 **Windows は、Tobi が開発および使用されているプラ​​ットフォームです。** Linux は、ユーザーによって実際のデスクトップ上で実行されています。 **macOS ビルドは、作成者によって Mac 上で実行されたことがありません**: コンパイルされ、そのテストは CI で合格しますが、それ以上は何も要求されません。何か問題があると思われる場合は、問題を開いてください。

| | Windows | Linux | macOS |
|---|---|---|---|
| 島、クリックスルー、目 | カーソルポーリング | レイヤーシェル ( KDE 、 COSMIC 、 wlroots)、 GNOME 上の XWayland 、 X11 | カーソルポーリング (ノッチディスプレイでは未テスト) |
| エージェントフック | 名前付きパイプ | Unixソケットイン `$XDG_RUNTIME_DIR` | Unixソケットイン `~/Library/Application Support/Tobi` |
| 秘密 | 認証情報マネージャー | シークレットサービス | キーホルダー |
| トレイ | 通知領域 | トレイアイコン (AppIndicator) | メニューバー |
| ターミナル/ウィンドウジャンプ (`Ctrl+Alt+T`) | はい | KWin 、 X11 、 キティ | no: VS コードでフォルダーを開きます |
| フローディクテーション (キーを押したまま) | はい | X11 および Wayland ポータル | いいえ: 錠剤のボタンのみ |
| メモを取る人 | マイクとシステムサウンド | マイクとシステムサウンド | マイクのみ (システムサウンドキャプチャなし) |
| Spotify 錠剤 | はい | MPRIS | いいえ |
| YouTube Music 錠剤 | はい (アプリまたはブラウザーのタブ) | いいえ | いいえ |
| 電話リンク、Telegram、メール、WhatsApp、チャット | はい | はい | はい (コンパイル済み、Mac では実行不可) |
| アプリ内アップデート | カードからインストールする | リリースページを開きます | リリースページを開きます |
| 署名 | 署名されていない | なし | アドホック、公証されていない |

</details>

<details>
<summary><b>発達</b></summary>

Tauri 2: 錆びる `src-tauri/`, TypeScript の入力 `src/`, エージェントのフックリレー `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Node 24 と Rust が必要です。 Windows : MSVC および C++ を使用した Visual Studio ビルド ツール。 Linux : にリストされている GTK /WebKit パッケージ `.github/workflows/ci.yml`。 macOS : Xcode コマンドライン ツール。あ `vX.Y.Z` タグリリース。 CI は、3 つのシステムすべてにインストーラーをビルドします。

アイコンはロゴです `assets/logo.png` (切り込む `src-tauri/icons/`)。サウンドと README の画像が生成されます。手動で編集しないでください:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobiはのコードに基づいています [Coucou for Windows](https://github.com/louis-cfm/coucou) (MIT 、© Louis Raillé、保管 [NOTICE.md](NOTICE.md))。キャラクター、アイコン、サウンドは彼自身のものです。 README 画像の Golos Text および JetBrains Mono は、SIL オープン フォント ライセンス 1.1 の下にあります。

</details>
