[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어** · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**화면 상단에 살면서 AI 코딩 에이전트, Windows, Linux 및 macOS를 감시하는 작은 도우미입니다. 그의 Android 앱은 자신의 네트워크를 통해 휴대폰을 연결합니다.**

누르다 `Ctrl+Alt+N` Tobi는 Claude Code가 무엇을 하고 있는지 보여주기 위해 등장합니다: 생각하기, 읽기, 파일 편집하기, 명령 실행하기. 한 번의 클릭으로 에이전트의 요청을 허용하거나 거부하고, 에이전트에게 파일을 드롭하고, Claude와 채팅하고, 하고 있는 작업을 중단하지 않고 Telegram, Gmail 및 기타 메일을 읽으세요.

**원격 측정도 없고 계정도 없습니다.** 오픈 소스, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="버전">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | 뎁 | rpm">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="별">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : 에이전트의 권한 요청이 있는 화면 상단의 섬">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Windows용 다운로드"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Linux용 다운로드"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="macOS용 다운로드"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="새로운 소식"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="기능: 에이전트, 권한, 터미널 및 VS 코드, GitHub, 채팅, 캐릭터">

<details>
<summary><b>기능에 대해 자세히 알아보기</b></summary>

### 🤖 라이브 에이전트

Claude Code , Codex , 커서, Gemini CLI , 반중력, Copilot CLI , OpenCode, Amp, Claude Desktop 등. 세션의 모든 단계가 창에 표시됩니다. 즉, 에이전트가 읽고 편집하고 실행하는 내용이 표시됩니다. 파일 편집에는 이름이 다음과 같이 표시됩니다. `+N −M`, 클릭하면 전체 차이점이 열립니다. 차이점에서, **암호** 줄 번호, 색상 및 에이전트의 새 줄이 표시된 라이브 창에서 파일을 열고 이를 변경할 수 있는 편집 모드를 사용합니다(Ctrl+S 저장. 에이전트가 파일을 작성한 동안 아무것도 덮어쓰지 않음). 세션 폴더 내의 파일만 열며 다음과 같은 비밀은 열지 않습니다. `.env` 또는 키를 저장하고 이 컴퓨터에만 표시합니다. 작업이 완료되면 Tobi는 기분 좋게 작은 점프를 합니다.

### ✅ 권한 및 질문

Claude Code 권한 요청은 다음과 함께 제공됩니다. **허용 / 거부 / 항상**. `AskUserQuestion` 프롬프트는 한 번에 최대 4개의 질문을 창에 바로 표시합니다. 카드는 귀하가 응답할 때까지 유지됩니다. 접어서 다시 가지고 오세요 `Ctrl+Alt+A`.

### 🧑‍ 💻 터미널 및 VS 코드

`Ctrl+Alt+T` 세션 창을 앞으로 가져옵니다. diff의 버튼 하나를 누르면 VS 코드에서 편집된 파일이 열립니다.

### 🔌 GitHub 및 서비스

GitHub에서 PR 열기, 요청 및 CI 상태 검토, Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify 및 YouTube Music(미니 플레이어: 재생 및 일시 중지, 다음, 이전, 탐색 및 볼륨)는 각각 작은 Tobi가 있는 고유한 색상의 알약으로 표시됩니다. 키는 시스템 키 저장소(Windows Credential Manager, Linux의 비밀 서비스(GNOME Keyring, KWallet) 또는 macOS의 키체인)에 있습니다.

### 💬 채팅 및 파일

자신의 키를 사용하여 Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot 또는 로컬 모델(Ollama, LM Studio)과 채팅하세요. 창에 파일을 놓으십시오. Tobi는 상자로 변하여 이를 삼키고 이에 대한 질문에 답변합니다.

### ✈️ Telegram , 메일 및 WhatsApp (실험적)

섬에서 읽지 않은 채팅: 채팅을 열어서 마지막 메시지를 읽고 답장하세요(Enter를 누르면 전송되고 Shift+Enter를 누르면 새 줄이 시작됩니다). 메시지를 클릭하면 모든 텍스트 선택 가능, 사진( Telegram ) 및 텍스트나 사진 복사 버튼이 포함된 크기 조정이 가능한 창에서 메시지가 열립니다. Telegram는 자신의 API ID(my.telegram.org에서 무료), 전화번호 및 Telegram가 보내는 코드를 통해 자신의 계정으로 로그인합니다. Gmail은 자신의 Google OAuth 클라이언트로 로그인하고(브라우저는 Google 페이지를 엽니다) 읽지 않은 메일을 나열하고 메시지를 일반 텍스트로 열어 회신, 새 메시지 작성, 휴지통에 보관 또는 삭제할 수 있습니다. 다른 모든 메일함(Yandex, Mail.ru, Yahoo, iCloud 또는 자체 서버)은 앱 비밀번호를 사용하여 IMAP에서 작동합니다. WhatsApp는 이 컴퓨터의 게이트웨이를 통과합니다. 모두 기본적으로 꺼져 있으며 메시지를 메모리에만 보관하고 어디에도 쓰지 않습니다.: **설정 → 통합**.

### 🫥 유휴 상태일 때 숨기기

Tobi에는 표시할 내용이 없지만 화면 상단에는 아무 것도 표시되지 않습니다. `Ctrl+Alt+N` 에이전트의 요청으로 그를 불러낼 수 있습니다. 끄다 **설정 → 유휴 상태일 때 숨기기** 포인터가 위쪽 가장자리에 닿으면 밖을 내다보게 하려면

### 🎭 성격

Tobi는 깜박거리고, 커서를 따라가고, 환호하고, 졸고, 찌르면 투덜거리고, 계속하면 어지러워집니다. 그를 데스크탑으로 드래그하거나 옷장을 위해 마우스 오른쪽 버튼을 클릭하십시오. 그는 또한 계절에 맞게 스스로 옷을 입습니다. 29개의 사운드는 모두 코드로 합성됩니다.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="키보드 단축키: Tobi 열기, 채팅, 요청, 터미널, 약, 소리">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Tobi의 상태: 유휴 상태, 생각 중, 작업 중, 당신이 필요함, 완료, 잠 들어 있음">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="숫자로 보기: 9 MB, 원격 측정 없음, 10개 이상의 에이전트, 12개 언어, 29개 사운드">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="로드맵: 최신 릴리스, 다음에 나올 내용 및 알려진 격차">

<details>
<summary><b>설치하다</b></summary>

**Windows 10 또는 11.** 다운로드 [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) 또는 [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). 설치 프로그램이 아직 서명되지 않았으므로 SmartScreen에서 경고합니다.: **추가 정보 → 어쨌든 실행**.

**Linux(x86_64).** 다운로드 [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` 그것을 실행하거나 설치하십시오. `.deb` / `.rpm` 에서 [풀어 주다](https://github.com/sailxx/Tobi/releases/latest). 섬은 KDE , COSMIC 및 wlroots 컴포지터의 레이어-쉘 표면으로 위쪽 가장자리에 위치하며 GNOME의 XWayland 또는 X11를 통해 위치합니다(참조). [플랫폼](#platforms)).

**macOS 11 이상.** 다운로드 [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (애플 실리콘) 또는 [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) Tobi를 응용 프로그램으로 드래그합니다. 앱이 임시 서명되었으며 **공증되지 않음** (유료 Apple 개발자 계정이 필요함) 따라서 macOS는 첫 번째 실행을 거부합니다. 앱을 마우스 오른쪽 버튼으로 클릭하고 **열려 있는**, 또는 실행 `xattr -dr com.apple.quarantine /Applications/Tobi.app` 한 번.

그런 다음 Tobi를 엽니다. (`Ctrl+Alt+N`) → **설정 → 에이전트** 그리고 Claude Code를 연결하세요. Tobi가 백업됩니다. `~/.claude/settings.json` 작성하기 전에 변경 사항을 보여줍니다. 인터페이스는 기본적으로 러시아어로 되어 있습니다. 스위치를 켜다 **설정 → 언어**.

</details>

<a id="platforms"></a>

<details>
<summary><b>플랫폼 및 알려진 제한</b></summary>

CI는 모든 변경 사항에 대해 Windows, Ubuntu 및 macOS에서 Tobi를 빌드하고 테스트하며 릴리스에는 세 가지가 모두 포함됩니다. **Windows는 Tobi가 개발되어 사용되는 플랫폼입니다.** Linux는 사용자가 실제 데스크톱에서 실행했습니다. **macOS 빌드는 작성자가 Mac에서 실행한 적이 없습니다.**: CI 에서 컴파일되고 테스트가 통과되며 더 이상 주장되지 않습니다. 문제가 있는 경우 문제를 열어주세요.

| | Windows | Linux | macOS |
|---|---|---|---|
| 섬, 클릭연결, 눈 | 커서 폴링 | 레이어 쉘( KDE , COSMIC , wlroots), XWayland on GNOME , X11 | 커서 폴(노치 디스플레이에서는 테스트되지 않음) |
| 에이전트 후크 | 명명된 파이프 | 유닉스 소켓 입력 `$XDG_RUNTIME_DIR` | 유닉스 소켓 입력 `~/Library/Application Support/Tobi` |
| 기미 | 자격 증명 관리자 | 비밀 서비스 | 열쇠고리 |
| 쟁반 | 알림 영역 | 트레이 아이콘(AppIndicator) | 메뉴바 |
| 터미널/창 점프 (`Ctrl+Alt+T`) | 예 | KWin , X11 , 키티 | 아니요: VS 코드에서 폴더를 엽니다. |
| 흐름 받아쓰기(키 누르기) | 예 | X11 및 Wayland 포털 | 아니오: 알약의 버튼만 |
| 메모 작성자 | 마이크 및 시스템 사운드 | 마이크 및 시스템 사운드 | 마이크만(시스템 사운드 캡처 없음) |
| Spotify 알약 | 예 | MPRIS | 아니요 |
| YouTube Music 알약 | 예(앱 또는 브라우저 탭) | 아니요 | 아니요 |
| 전화링크, Telegram , 메일, WhatsApp , 채팅 | 예 | 예 | 예(컴파일됨, Mac에서는 실행되지 않음) |
| 인앱 업데이트 | 카드에서 설치 | 릴리스 페이지를 엽니다 | 릴리스 페이지를 엽니다 |
| 서명 | 서명되지 않은 | 없음 | 임시, 공증되지 않음 |

</details>

<details>
<summary><b>개발</b></summary>

Tauri 2: 녹 발생 `src-tauri/`, 타입스크립트 `src/`, 에이전트의 후크 릴레이 `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Node 24와 Rust가 필요합니다. Windows : MSVC 및 C++를 사용한 Visual Studio 빌드 도구입니다. Linux : 다음에 나열된 GTK /WebKit 패키지 `.github/workflows/ci.yml`. macOS : Xcode 명령줄 도구. 에이 `vX.Y.Z` 태그 릴리스; CI는 세 시스템 모두에 설치 프로그램을 빌드합니다.

아이콘은 로고입니다. `assets/logo.png` (자르다 `src-tauri/icons/`). 소리와 README 이미지가 생성됩니다. 직접 편집하지 마세요:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi는 다음 코드를 기반으로 합니다. [Windows용 쿠쿠](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, 보관됨 [NOTICE.md](NOTICE.md)). 캐릭터, 아이콘, 사운드는 자신의 것입니다. README 이미지의 Golos Text 및 JetBrains Mono에는 SIL 오픈 글꼴 라이센스 1.1가 적용됩니다.

</details>
