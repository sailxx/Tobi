[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

# Tobi cho Android

Phía điện thoại của [Tobi](https://github.com/sailxx/Tobi): tác nhân mã hóa của bạn dưới dạng Tobi trên điện thoại của bạn. Phê duyệt hoặc từ chối
yêu cầu quyền (Cho phép cần vân tay hoặc khóa màn hình), trả lời câu hỏi của họ, trò chuyện qua AI trên máy tính của bạn
nhà cung cấp và giữ mười tiện ích trên Màn hình chính. Màu tối theo mặc định với màu xanh của Tobi; ánh sáng và màu sắc riêng của điện thoại
Cài đặt &gt; Hiển thị. Miễn phí: không quảng cáo, không thanh toán, không phân tích, không tài khoản.

Dựa trên [Coucou cho Android](https://github.com/Louis-CFM/coucou/tree/main/android) của Rhytam Biswas ( MIT ), là một phần của
Coucou của Louis Raillé. Ký tự, tên, biểu tượng và âm thanh của Tobi là của riêng Tobi; Coucou không được sử dụng ở đây.

## Cài đặt

1. Tải xuống `Tobi-Android-<version>.apk` từ [phát hành](https://github.com/sailxx/Tobi/releases) trang ( Android 11 trở lên).
2. Trên máy tính, Tobi 0.2.0 trở lên: Cài đặt &gt; Điện thoại Android &gt; bật *Liên kết điện thoại*, sau đó *Hiển thị mã ghép nối*.
3. Quét nó bằng ứng dụng (hoặc dán `tobi://pair` liên kết). Điện thoại và máy tính trên cùng một Wi-Fi; xa nhà thông qua rơle của riêng bạn (tùy chọn).

## Widget

Mười để chọn trên màn hình chính, tất cả trên một thẻ tối với ánh sáng màu của trạng thái: Tóm tắt về đại lý, tổng quan về Tobi,
Tất cả các đại lý của bạn, Tobi, lớn, Trạng thái một dòng, Đang chờ phê duyệt, Sử dụng kế hoạch, Đã hoàn thành hôm nay, tâm trạng của Tobi và Nhóm của bạn. Họ cho thấy
chỉ tên tác nhân và từ ngữ trạng thái; yêu cầu luôn được quyết định trong ứng dụng, đằng sau dấu vân tay của bạn.

## Xây dựng và thử nghiệm

JDK 17 hoặc 21 và Android SDK (nền tảng 35). Từ thư mục này:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` dấu hiệu với `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (Và `TOBI_KEY_PASSWORD`);
không có chúng thì bản phát hành APK sẽ không được ký. Chìa khóa không bao giờ có trong kho lưu trữ. Không có máy tính: *Hãy thử bản demo* trong ứng dụng, hoặc
`node tools/dev-desktop.mjs --host <LAN IP>` (một máy tính giả vờ).

Phía máy tính để bàn là `src-tauri/src/phone_link`; giao thức là [tài liệu/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), tùy chọn
tiếp sức [tài liệu/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Ngôn ngữ

Tiếng Anh, tiếng Pháp, tiếng Tây Ban Nha, tiếng Bồ Đào Nha Brazil, tiếng Trung giản thể, tiếng Hindi, tiếng Bengali, tiếng Nga, tiếng Indonesia và tiếng Ả Rập. Tiếng Anh
nguồn là `i18n/app-strings.json`; `node scripts/gen-strings.mjs` ghi các tài nguyên.
