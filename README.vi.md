[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Một người trợ giúp nhỏ sống ở đầu màn hình của bạn và theo dõi các tác nhân mã hóa AI của bạn, trên Windows , Linux và macOS . Ứng dụng Android của anh ấy liên kết điện thoại của bạn qua mạng riêng của bạn.**

Nhấn `Ctrl+Alt+N` và Tobi xuất hiện để hiển thị những gì Claude Code đang làm: suy nghĩ, đọc, chỉnh sửa tệp, chạy lệnh. Cho phép hoặc từ chối yêu cầu của đại lý chỉ bằng một cú nhấp chuột, gửi tệp cho anh ta, trò chuyện với Claude, đọc Telegram, Gmail và thư khác mà không cần rời khỏi công việc bạn đang làm.

**Không có đo từ xa, không có tài khoản.** Mã nguồn mở, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="phiên bản">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | tranh luận | vòng/phút">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Ngôi sao">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : hòn đảo phía trên màn hình với yêu cầu cấp phép của đại lý">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Tải xuống cho Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Tải xuống cho Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Tải xuống cho macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Có gì mới"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Các tính năng: tác nhân, quyền, thiết bị đầu cuối và Mã VS, GitHub, trò chuyện, ký tự">

<details>
<summary><b>Tìm hiểu thêm về các tính năng</b></summary>

### 🤖 Đại lý trực tiếp

Claude Code, Codex, Con trỏ, Gemini CLI, AntiGravity, Copilot CLI, OpenCode, Amp, Claude Desktop và hơn thế nữa. Mỗi bước của phiên đều hiển thị trong cửa sổ: những gì tác nhân đọc, chỉnh sửa và chạy. Một chỉnh sửa tập tin hiển thị tên của nó với `+N −M`, và một cú nhấp chuột sẽ mở ra toàn bộ sự khác biệt. Từ sự khác biệt, **Mã số** mở tệp trong một cửa sổ riêng: trực tiếp, với số dòng, màu sắc và các dòng mới của tác nhân được đánh dấu và chế độ Chỉnh sửa để thay đổi nó (Ctrl+S lưu; nếu tác nhân đã viết tệp trong khi đó thì không có gì bị ghi đè). Nó chỉ mở các tập tin bên trong thư mục của phiên, không bao giờ mở các tệp bí mật như `.env` hoặc các phím và chỉ hiển thị chúng trên máy tính này. Khi nhiệm vụ hoàn thành, Tobi thực hiện một cú nhảy nhỏ vui vẻ.

### ✅ Quyền và câu hỏi

Yêu cầu cấp phép Claude Code đi kèm với **Cho phép/Từ chối/Luôn luôn**. `AskUserQuestion` lời nhắc hiển thị lựa chọn của họ ngay trong cửa sổ, tối đa 4 câu hỏi cùng một lúc. Thẻ vẫn ở đó cho đến khi bạn trả lời; gấp nó lại và quay lại với `Ctrl+Alt+A`.

### 🧑‍ 💻 Terminal và Mã VS

`Ctrl+Alt+T` đưa cửa sổ của phiên lên phía trước. Một nút trong phần khác biệt sẽ mở tệp đã chỉnh sửa trong Mã VS.

### 🔌 GitHub và các dịch vụ

Mở PR, xem xét các yêu cầu và trạng thái CI trên GitHub, cùng với Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify và YouTube Music (một trình phát mini: phát và tạm dừng, tiếp theo, trước đó, tìm kiếm và âm lượng), mỗi trình phát có một viên thuốc màu riêng với một ít Tobi. Các khóa tồn tại trong kho khóa hệ thống: Trình quản lý thông tin xác thực Windows, Dịch vụ bí mật trên Linux ( Móc khóa GNOME, KWallet) hoặc Chuỗi khóa trên macOS .

### 💬 Trò chuyện và tập tin

Trò chuyện với Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot hoặc một người mẫu địa phương (Ollama , LM Studio) bằng khóa riêng của bạn. Thả một tập tin lên cửa sổ: Tobi biến thành một chiếc hộp, nuốt nó và trả lời các câu hỏi về nó.

### ✈️ Telegram, thư và WhatsApp (thử nghiệm)

Các cuộc trò chuyện chưa đọc của bạn trên đảo: mở một cuộc trò chuyện để đọc tin nhắn cuối cùng và trả lời (Enter gửi, Shift+Enter bắt đầu một dòng mới); nhấp vào một tin nhắn để mở nó trong một cửa sổ mà bạn có thể thay đổi kích thước, với tất cả văn bản có thể chọn, ảnh của nó ( Telegram ) và các nút để sao chép văn bản hoặc ảnh. Telegram đăng nhập bằng tài khoản của chính bạn thông qua id API của riêng bạn (miễn phí, từ my.telegram.org), số điện thoại và mã Telegram gửi; Gmail đăng nhập bằng ứng dụng khách Google OAuth của riêng bạn (trình duyệt mở trang Google), liệt kê thư chưa đọc của bạn, mở thư dưới dạng văn bản thuần túy và cho phép bạn trả lời, viết thư mới, lưu trữ hoặc xóa vào thùng rác; Bất kỳ hộp thư nào khác (Yandex, Mail.ru, Yahoo, iCloud hoặc máy chủ của riêng bạn) đều hoạt động trên IMAP bằng mật khẩu ứng dụng; WhatsApp đi qua một cổng trên máy tính này. Tất cả đều bị tắt theo mặc định, chỉ giữ tin nhắn trong bộ nhớ và không bao giờ viết chúng ở bất cứ đâu: **Cài đặt → Tích hợp**.

### 🫥 Ẩn khi không hoạt động

Mặc dù Tobi không có gì để hiển thị nhưng cũng không có gì ở phía trên màn hình. `Ctrl+Alt+N` và yêu cầu của đại lý của bạn sẽ đưa anh ta ra ngoài. Tắt **Cài đặt → Ẩn khi không hoạt động** để anh ta nhìn ra ngoài khi con trỏ chạm vào cạnh trên.

### 🎭 Tính cách

Tobi nhấp nháy, đi theo con trỏ của bạn, reo hò, ngủ gật, càu nhàu khi bị chọc và chóng mặt nếu bạn tiếp tục. Kéo anh ta lên màn hình nền hoặc nhấp chuột phải vào anh ta để tìm tủ quần áo; anh ấy cũng tự mình mặc quần áo cho các mùa. Tất cả 29 âm thanh được tổng hợp bằng mã.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Phím tắt: mở Tobi, trò chuyện, yêu cầu, thiết bị đầu cuối, thuốc, âm thanh">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Các trạng thái của Tobi: nhàn rỗi, suy nghĩ, làm việc, cần bạn, xong việc, đang ngủ">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Theo con số: 9 MB, không đo từ xa, hơn 10 tác nhân, 12 ngôn ngữ, 29 âm thanh">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Lộ trình: bản phát hành mới nhất, nội dung tiếp theo và những khoảng trống đã biết">

<details>
<summary><b>Cài đặt</b></summary>

**Windows 10 hoặc 11.** Tải xuống [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) hoặc [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Trình cài đặt chưa được ký nên SmartScreen sẽ cảnh báo bạn: **Thông tin thêm → Vẫn chạy**.

**Linux (x86_64).** Tải xuống [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` và chạy nó hoặc cài đặt `.deb` / `.rpm` từ [giải phóng](https://github.com/sailxx/Tobi/releases/latest). Đảo nằm ở cạnh trên dưới dạng bề mặt lớp vỏ trên các bộ tổng hợp KDE, COSMIC và wlroots, và thông qua XWayland hoặc X11 trên GNOME (xem [Nền tảng](#platforms)).

**macOS 11 trở lên.** Tải xuống [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Apple silicon) hoặc [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) và kéo Tobi vào Ứng dụng. Ứng dụng này được ký đặc biệt và **không được công chứng** (cần có tài khoản Nhà phát triển Apple trả phí), vì vậy macOS từ chối lần khởi chạy đầu tiên: nhấp chuột phải vào ứng dụng và chọn **Mở**, hoặc chạy `xattr -dr com.apple.quarantine /Applications/Tobi.app` một lần.

Sau đó mở Tobi (`Ctrl+Alt+N`) → **Cài đặt → Đại lý** và kết nối Claude Code. Sao lưu Tobi `~/.claude/settings.json` và hiển thị những thay đổi trước khi viết chúng. Giao diện mặc định bằng tiếng Nga; chuyển nó vào **Cài đặt → Ngôn ngữ**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Nền tảng và giới hạn đã biết</b></summary>

CI xây dựng và thử nghiệm Tobi trên Windows, Ubuntu và macOS cho mọi thay đổi và bản phát hành chứa cả ba. **Windows là nền tảng Tobi được phát triển và sử dụng.** Linux đã được người dùng chạy trên máy tính để bàn thực sự. **Bản dựng macOS chưa bao giờ được tác giả của nó chạy trên máy Mac**: nó biên dịch và các bài kiểm tra của nó vượt qua trong CI, không có gì được yêu cầu thêm. Hãy mở một vấn đề cho bất cứ điều gì có vẻ sai.

| | Windows | Linux | macOS |
|---|---|---|---|
| Đảo, nhấp qua, mắt | thăm dò con trỏ | lớp vỏ ( KDE , COSMIC , wlroots), XWayland trên GNOME , X11 | thăm dò con trỏ (chưa được kiểm tra trên màn hình notch) |
| Móc đại lý | ống có tên | Ổ cắm Unix trong `$XDG_RUNTIME_DIR` | Ổ cắm Unix trong `~/Library/Application Support/Tobi` |
| Bí mật | Trình quản lý thông tin xác thực | Dịch vụ bí mật | Móc khóa |
| Khay | khu vực thông báo | biểu tượng khay (AppIndicator) | thanh thực đơn |
| Nhảy thiết bị đầu cuối/cửa sổ (`Ctrl+Alt+T`) | Đúng | KWin, X11, mèo con | không: mở thư mục trong Mã VS |
| Đọc chính tả (giữ một phím) | Đúng | Cổng thông tin X11 và Wayland | không: chỉ có nút của viên thuốc |
| Người ghi chép | âm thanh hệ thống và mic | âm thanh hệ thống và mic | chỉ mic (không thu âm thanh hệ thống) |
| viên thuốc Spotify | Đúng | MPRIS | KHÔNG |
| viên thuốc YouTube Music | có (ứng dụng hoặc tab trình duyệt) | KHÔNG | KHÔNG |
| Link điện thoại, Telegram , mail, WhatsApp , chat | Đúng | Đúng | có (được biên dịch; không chạy trên máy Mac) |
| Cập nhật trong ứng dụng | cài đặt từ thẻ | mở trang phát hành | mở trang phát hành |
| Ký tên | không dấu | không có | đặc biệt, không được công chứng |

</details>

<details>
<summary><b>Phát triển</b></summary>

Tauri 2: Rỉ sét `src-tauri/`, TypeScript trong `src/`, tiếp sức hook của các đại lý trong `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Cần Node 24 và Rust. Windows : MSVC và Công cụ xây dựng Visual Studio với C++. Linux : các gói GTK /WebKit được liệt kê trong `.github/workflows/ci.yml`. macOS : Công cụ dòng lệnh Xcode. MỘT `vX.Y.Z` phát hành thẻ; CI xây dựng trình cài đặt trên cả ba hệ thống.

Biểu tượng là logo trong `assets/logo.png` (cắt thành `src-tauri/icons/`). Âm thanh và hình ảnh README được tạo ra; đừng chỉnh sửa chúng bằng tay:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi dựa trên mã của [Coucou cho Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, được lưu giữ [NOTICE.md](NOTICE.md)). Nhân vật, biểu tượng và âm thanh là của riêng anh ấy. Golos Text và JetBrains Mono trong hình ảnh README có Giấy phép Phông chữ Mở SIL 1.1 .

</details>
