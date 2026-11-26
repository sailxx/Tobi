[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**一個小助手，位於您的螢幕頂部，並關注您的 AI 編碼代理（Windows 、 Linux 和 macOS ）。他的 Android 應用程式透過您自己的網路連接您的手機。**

按 `Ctrl+Alt+N` Tobi 介入展示 Claude Code 正在做什麼：思考、閱讀、編輯檔案、執行指令。一鍵允許或拒絕特工的請求，向他投放文件，與 Claude 聊天，閱讀您的 Telegram、Gmail 和其他郵件，而無需離開您正在做的事情。

**沒有遙測，沒有帳號。** 開源，Apache 2.0。

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="版本">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage |德布 |轉速">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="星星">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi ：螢幕頂部的島嶼，帶有特務的權限請求">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="下載Windows"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="下載Linux"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="下載macOS"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="什麼是新的"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="功能：代理、權限、終端機和VS代碼、GitHub、聊天、字符">

<details>
<summary><b>有關功能的更多信息</b></summary>

### 🤖 現場代理

Claude Code、Codex、遊標、Gemini CLI、Antigravity、Copilot CLI、OpenCode、Amp、Claude Desktop 等。會話的每個步驟都顯示在視窗中：代理程式讀取、編輯和運行的內容。文件編輯顯示其名稱 `+N −M`, 單擊即可打開整個差異。從差異, **程式碼** 在自己的視窗中開啟檔案：即時，帶有行號、顏色和代理程式的新行標記，以及用於更改它的編輯模式（Ctrl+S 儲存；如果代理同時寫入文件，則不會覆蓋任何內容）。它只打開會話資料夾內的文件，從不開啟諸如 `.env` 或鍵，並且僅在這台計算機上顯示它們。任務完成後，Tobi 高興地小跳一跳。

### ✅ 權限和問題

Claude Code 權限請求附帶 **允許/拒絕/始終**. `AskUserQuestion` 提示會在視窗中顯示他們的選擇，一次最多 4 個問題。這張卡將保留到您接聽為止；折疊它並回來 `Ctrl+Alt+A`.

### 🧑‍ 💻 終端機和 VS 代碼

`Ctrl+Alt+T` 將會話的視窗置於前面。差異中的一鍵開啟 VS 程式碼中編輯的檔案。

### 🔌 GitHub及服務

開放 PR、審核請求和 CI 狀態開啟 GitHub, 加上 Vercel、Stripe、n8n、Notion、Resend、Cal.com, Spotify 和 YouTube Music (迷你播放器：播放和暫停、下一個、上一個、搜尋和音量），每個播放器都有自己的彩色藥丸，其中有一點 Tobi。密鑰存在於系統密鑰庫中: Windows 特勤局憑證管理器 Linux (GNOME 鑰匙圈、KWallet）或鑰匙串 macOS.

### 💬 聊天和文件

使用您自己的金鑰與 Claude、OpenAI、Gemini、DeepSeek、Qwen、Moonshot 或本機機型（Ollama、LM Studio）聊天。將文件扔到窗口上：Tobi 變成一個盒子，吞下它並回答有關它的問題。

### ✈️ Telegram 、郵件和 WhatsApp （實驗）

您在島上未讀的聊天記錄：打開一個以閱讀其最後一條訊息並回复（Enter 發送，Shift+Enter 開始新行）；單擊訊息可在可調整大小的視窗中將其打開，其中所有文字均可選擇、照片 ( Telegram ) 以及用於複製文字或照片的按鈕。 Telegram 透過您自己的 API id（免費，來自 my.telegram.org）、電話號碼和 Telegram 發送的代碼使用您自己的帳戶登入； Gmail 使用您自己的 Google OAuth 用戶端登入（瀏覽器開啟 Google的頁面），列出您的未讀郵件，以純文字形式開啟郵件，並允許您回覆、編寫新郵件、存檔或刪除到垃圾箱；任何其他郵箱（Yandex、Mail.ru、Yahoo、iCloud 或您自己的伺服器）都可以透過 IMAP 使用應用程式密碼進行操作；WhatsApp 透過該電腦上的網關。預設全部關閉，僅將訊息保留在記憶體中，切勿將其寫入任何地方: **設定 → 集成**.

### 🫥 空閒時隱藏

雖然 Tobi 沒有任何內容可顯示，但螢幕頂部也沒有任何內容。 `Ctrl+Alt+N` 你的代理人的要求把他帶了出來。關 **設定→空閒時隱藏** 當指針觸及頂部邊緣時讓他向外看。

### 🎭 特點

Tobi 會眨眼，跟隨你的遊標，歡呼，打瞌睡，被戳時抱怨，如果你繼續前進，它會頭暈。將他拖到桌面上，或右鍵他進入衣櫃；他還自己依照季節打扮。所有 29 種聲音均以代碼合成。

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="鍵盤快速鍵：開啟 Tobi 、聊天、請求、終端機、藥丸、聲音">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Tobi 的狀態：空閒、思考、工作、需要你、完成、睡覺">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="按數字：9 MB，無遙測，10 多個代理，12 種語言，29 種聲音">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="路線圖：最新版本、下一步內容和已知差距">

<details>
<summary><b>安裝</b></summary>

**Windows 10 或 11。** 下載 [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) 或者 [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi)。安裝程式尚未簽名，因此 SmartScreen 會警告您: **更多資訊 → 無論如何都要運行**.

**Linux (x86_64)。** 下載 [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` 並運行它，或安裝 `.deb` / `.rpm` 從 [發布](https://github.com/sailxx/Tobi/releases/latest)。該島位於 KDE 、 COSMIC 和 wlroots 合成器上的層殼表面，並透過 GNOME 上的 XWayland 或 X11 位於頂部邊緣（請參閱 [平台](#platforms)).

**macOS 11 或更高版本。** 下載 [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (蘋果矽）或 [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel）並將 Tobi 拖曳至應用程式。該應用程式是臨時簽署的並且 **未公證** (需要付費的Apple開發者帳戶），因此macOS拒絕首次啟動：右鍵單擊該應用程式並選擇 **打開**, 或運行 `xattr -dr com.apple.quarantine /Applications/Tobi.app` 一次。

然後開啟Tobi (`Ctrl+Alt+N`) → **設定 → 代理** 並連接Claude Code。 Tobi 備份 `~/.claude/settings.json` 並在寫入之前顯示變更。介面預設為俄語；將其切換到 **設定 → 語言**.

</details>

<a id="platforms"></a>

<details>
<summary><b>平台和已知限制</b></summary>

CI 在 Windows 、Ubuntu 和 macOS 上建置並測試 Tobi 的每項更改，並且該版本包含所有三個。 **Windows是Tobi開發使用的平台。** Linux 已由使用者在真實桌面上運行。 **macOS 版本的作者從未在 Mac 上運行過**: 它編譯並在 CI 中通過測試，沒有任何聲明。請針對任何看起來錯誤的問題提出問題。

| | Windows | Linux | macOS |
|---|---|---|---|
| 島嶼、點擊、眼睛 | 遊標輪詢 | 層殼（ KDE 、 COSMIC 、 wlroots）、XWayland 上的 GNOME 、 X11 | 遊標輪詢（未在缺口顯示器上測試） |
| 代理掛鉤 | 命名管道 | Unix 套接字中 `$XDG_RUNTIME_DIR` | Unix 套接字中 `~/Library/Application Support/Tobi` |
| 秘密 | 憑證管理器 | 特務 | 鑰匙鏈 |
| 托盤 | 通知區 | 托盤圖示（AppIndicator） | 選單列 |
| 終端機/視窗跳轉 (`Ctrl+Alt+T`) | 是的 | KWin、X11、小貓 | no：開啟VS程式碼中的資料夾 |
| 流聽寫（按住某個鍵） | 是的 | X11 和 Wayland 門戶 | 否：僅藥丸按鈕 |
| 記事員 | 麥克風和系統聲音 | 麥克風和系統聲音 | 僅麥克風（無系統聲音捕獲） |
| Spotify丸 | 是的 | MPRIS | 不 |
| YouTube Music丸 | 是（應用程式或瀏覽器標籤） | 不 | 不 |
| 電話連結、Telegram、郵件、WhatsApp、聊天 | 是的 | 是的 | 是（已編譯；不在 Mac 上執行） |
| 應用程式內更新 | 從卡片安裝 | 開啟發布頁面 | 開啟發布頁面 |
| 簽約 | 未簽名 | 沒有任何 | 暫時的，未經公證的 |

</details>

<details>
<summary><b>發展</b></summary>

Tauri 2：生鏽 `src-tauri/`, 打字稿在 `src/`, 代理的掛接中繼 `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

需要 Node 24 和 Rust。 Windows：MSVC 和 Visual Studio 使用 C++ 建置工具。 Linux ：GTK /WebKit 軟體包中列出 `.github/workflows/ci.yml`。 macOS ：Xcode 命令列工具。一個 `vX.Y.Z` 標籤發布； CI 在所有三個系統上建置安裝程式。

該圖標是徽標 `assets/logo.png` (切入 `src-tauri/icons/`)。產生聲音和README影像；不要手動編輯它們:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi 是基於程式碼 [湊通Windows](https://github.com/louis-cfm/coucou) (MIT，©Louis Raillé，保存在 [NOTICE.md](NOTICE.md))。角色、圖標和聲音都是他自己的。 README 影像中的 Golos Text 和 JetBrains Mono 屬於 SIL 開放字體授權 1.1 。

</details>
