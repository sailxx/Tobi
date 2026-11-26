[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**一个小助手，位于您的屏幕顶部，并关注您的 AI 编码代理（Windows 、 Linux 和 macOS ）。他的 Android 应用程序通过您自己的网络连接您的手机。**

按 `Ctrl+Alt+N` Tobi 介入展示 Claude Code 正在做什么：思考、阅读、编辑文件、运行命令。一键允许或拒绝特工的请求，向他投放文件，与 Claude 聊天，阅读您的 Telegram、Gmail 和其他邮件，而无需离开您正在做的事情。

**没有遥测，没有帐户。** 开源，Apache 2.0。

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="版本">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage |德布 |转速">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="星星">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi ：屏幕顶部的岛屿，带有特工的权限请求">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="下载Windows"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="下载Linux"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="下载macOS"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="什么是新的"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="功能：代理、权限、终端和VS代码、GitHub、聊天、字符">

<details>
<summary><b>有关功能的更多信息</b></summary>

### 🤖 现场代理

Claude Code、Codex、光标、Gemini CLI、Antigravity、Copilot CLI、OpenCode、Amp、Claude Desktop 等。会话的每个步骤都显示在窗口中：代理读取、编辑和运行的内容。文件编辑显示其名称 `+N −M`, 单击即可打开整个差异。从差异, **代码** 在自己的窗口中打开文件：实时，带有行号、颜色和代理的新行标记，以及用于更改它的编辑模式（Ctrl+S 保存；如果代理同时写入文件，则不会覆盖任何内容）。它只打开会话文件夹内的文件，从不打开诸如 `.env` 或键，并且仅在这台计算机上显示它们。任务完成后，Tobi 高兴地小跳一跳。

### ✅ 权限和问题

Claude Code 权限请求附带 **允许/拒绝/始终**. `AskUserQuestion` 提示会在窗口中显示他们的选择，一次最多 4 个问题。该卡将一直保留到您接听为止；折叠它并回来 `Ctrl+Alt+A`.

### 🧑‍ 💻 终端和 VS 代码

`Ctrl+Alt+T` 将会话的窗口置于前面。差异中的一键打开 VS 代码中编辑的文件。

### 🔌 GitHub及服务

在 GitHub 上打开 PR、审核请求和 CI 状态，以及 Vercel、Stripe、n8n、Notion、Resend、Cal.com、Spotify 和 YouTube Music（迷你播放器：播放和暂停、下一个、上一个、搜索和音量），每个播放器都有自己的彩色药丸，带有一点 Tobi 。密钥位于系统密钥库中：Windows 凭证管理器、Linux 上的特勤局（GNOME 密钥环、KWallet）或 macOS 上的钥匙串。

### 💬 聊天和文件

使用您自己的密钥与 Claude、OpenAI、Gemini、DeepSeek、Qwen、Moonshot 或本地模型（Ollama、LM Studio）聊天。将文件扔到窗口上：Tobi 变成一个盒子，吞下它并回答有关它的问题。

### ✈️ Telegram 、邮件和 WhatsApp （实验）

您在岛上未读的聊天记录：打开一个以阅读其最后一条消息并回复（Enter 发送，Shift+Enter 开始新行）；单击消息可在可调整大小的窗口中将其打开，其中所有文本均可选择、照片 ( Telegram ) 以及用于复制文本或照片的按钮。 Telegram 通过您自己的 API id（免费，来自 my.telegram.org）、电话号码和 Telegram 发送的代码使用您自己的帐户登录； Gmail 使用您自己的 Google OAuth 客户端登录（浏览器打开 Google 的页面），列出您的未读邮件，以纯文本形式打开邮件，并允许您回复、编写新邮件、存档或删除到垃圾箱；任何其他邮箱（Ya​​ndex、Mail.ru、Yahoo、iCloud 或您自己的服务器）都可以通过 IMAP 使用应用程序密码进行操作； WhatsApp 通过该计算机上的网关。默认情况下全部关闭，仅将消息保留在内存中，切勿将其写入任何地方: **设置 → 集成**.

### 🫥 空闲时隐藏

虽然 Tobi 没有任何内容可显示，但屏幕顶部也没有任何内容。 `Ctrl+Alt+N` 你的代理人的要求把他带了出来。关 **设置→空闲时隐藏** 当指针触及顶部边缘时让他向外看。

### 🎭 特点

Tobi 会眨眼，跟随你的光标，欢呼，打瞌睡，被戳时抱怨，如果你继续前进，它会头晕。将他拖到桌面上，或者右键他进入衣柜；他还自己根据季节打扮。所有 29 种声音均以代码合成。

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="键盘快捷键：打开 Tobi 、聊天、请求、终端、药丸、声音">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Tobi 的状态：空闲、思考、工作、需要你、完成、睡觉">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="按数字：9 MB，无遥测，10 多个代理，12 种语言，29 种声音">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="路线图：最新版本、下一步内容和已知差距">

<details>
<summary><b>安装</b></summary>

**Windows 10 或 11。** 下载 [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) 或者 [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi)。安装程序尚未签名，因此 SmartScreen 会警告您: **更多信息 → 无论如何都要运行**.

**Linux (x86_64)。** 下载 [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` 并运行它，或者安装 `.deb` / `.rpm` 从 [发布](https://github.com/sailxx/Tobi/releases/latest)。该岛位于 KDE 、 COSMIC 和 wlroots 合成器上的层壳表面，并通过 GNOME 上的 XWayland 或 X11 位于顶部边缘（请参阅 [平台](#platforms)).

**macOS 11 或更高版本。** 下载 [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (苹果硅）或 [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel）并将 Tobi 拖至应用程序。该应用程序是临时签名的并且 **未公证** (需要付费的Apple开发者帐户），因此macOS拒绝首次启动：右键单击该应用程序并选择 **打开**, 或运行 `xattr -dr com.apple.quarantine /Applications/Tobi.app` 一次。

然后打开Tobi (`Ctrl+Alt+N`) → **设置 → 代理** 并连接Claude Code。 Tobi 备份 `~/.claude/settings.json` 并在写入之前显示更改。界面默认为俄语；将其切换到 **设置 → 语言**.

</details>

<a id="platforms"></a>

<details>
<summary><b>平台和已知限制</b></summary>

CI 在 Windows 、Ubuntu 和 macOS 上构建并测试 Tobi 的每项更改，并且该版本包含所有三个。 **Windows是Tobi开发和使用的平台。** Linux 已由用户在真实桌面上运行。 **macOS 版本的作者从未在 Mac 上运行过**: 它编译并在 CI 中通过测试，没有任何声明。请针对任何看起来错误的问题提出问题。

| | Windows | Linux | macOS |
|---|---|---|---|
| 岛屿、点击、眼睛 | 光标轮询 | 层壳（ KDE 、 COSMIC 、 wlroots）、XWayland 上的 GNOME 、 X11 | 光标轮询（未在缺口显示屏上测试） |
| 代理挂钩 | 命名管道 | Unix 套接字中 `$XDG_RUNTIME_DIR` | Unix 套接字中 `~/Library/Application Support/Tobi` |
| 秘密 | 凭证管理器 | 特工 | 钥匙链 |
| 托盘 | 通知区 | 托盘图标（AppIndicator） | 菜单栏 |
| 终端/窗口跳转 (`Ctrl+Alt+T`) | 是的 | KWin、X11、小猫 | no：打开VS代码中的文件夹 |
| 流听写（按住某个键） | 是的 | X11 和 Wayland 门户 | 否：仅药丸按钮 |
| 记事员 | 麦克风和系统声音 | 麦克风和系统声音 | 仅麦克风（无系统声音捕获） |
| Spotify丸 | 是的 | MPRIS | 不 |
| YouTube Music丸 | 是（应用程序或浏览器选项卡） | 不 | 不 |
| 电话链接、Telegram、邮件、WhatsApp、聊天 | 是的 | 是的 | 是（已编译；不在 Mac 上运行） |
| 应用内更新 | 从卡安装 | 打开发布页面 | 打开发布页面 |
| 签约 | 未签名 | 没有任何 | 临时的，未经公证的 |

</details>

<details>
<summary><b>发展</b></summary>

Tauri 2：生锈 `src-tauri/`, 打字稿在 `src/`, 代理的挂接中继 `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

需要 Node 24 和 Rust。 Windows：MSVC 和 Visual Studio 使用 C++ 构建工具。 Linux ：GTK /WebKit 软件包中列出 `.github/workflows/ci.yml`。 macOS ：Xcode 命令行工具。一个 `vX.Y.Z` 标签发布； CI 在所有三个系统上构建安装程序。

该图标是徽标 `assets/logo.png` (切入 `src-tauri/icons/`)。生成声音和README图像；不要手动编辑它们:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi 是基于代码 [凑凑Windows](https://github.com/louis-cfm/coucou) (MIT，©Louis Raillé，保存在 [NOTICE.md](NOTICE.md))。角色、图标和声音都是他自己的。 README 图像中的 Golos Text 和 JetBrains Mono 属于 SIL 开放字体许可证 1.1 。

</details>
