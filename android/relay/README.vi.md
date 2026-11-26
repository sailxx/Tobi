[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

# Rơle liên kết Tobi

Cloudflare Worker nhỏ gọn, không cần chìa khóa cho phép *Tobi cho Android* và máy tính để bàn Tobi đồng bộ hóa qua internet, từ
các mạng khác nhau, không có VPN và không có Wi-Fi dùng chung. **Nó tách biệt với Louis `relay/`** (chứa khóa APN và
chỉ thực hiện các Hoạt động trực tiếp trên iPhone) và được bạn triển khai trên tài khoản Cloudflare của riêng bạn.

Dây được chỉ định trong `docs/RELAY_LINK.md`; lý do là ở `android/RELAY_PLAN.md`; quá trình triển khai từng bước và thử nghiệm dữ liệu điện thoại trên thiết bị di động đang được tiến hành `docs/RELAY_DEPLOY.md`.

## Nó làm gì và không thể làm gì

- Cả máy tính và điện thoại đều mở **đi ra ngoài** WebSockets cho nó. Nó chuyển tiếp từng khung nhị phân tới thiết bị ngang hàng khác của
  căn phòng, như nó vốn có. Mọi thứ bên trong đều được mã hóa nối đầu bởi hai ứng dụng; **rơle không bao giờ nhìn thấy khóa nội dung**.
- Nó không lưu trữ gì (không KV , không R2 , không cơ sở dữ liệu, không lệnh gọi lưu trữ), không ghi nhật ký gì (khả năng quan sát bị tắt), không có tài khoản và
  không bao giờ đệm một khung: một khung cho một thiết bị ngang hàng vắng mặt sẽ bị loại bỏ.
- Nó giữ chính xác **một bí mật**, khóa truy cập, chỉ cho phép yêu cầu tạo hoặc tham gia phòng. Không có nó thì rơle
  từ chối mọi thứ (không đóng được).
- Nhà điều hành và Cloudflare có thể thấy các địa chỉ IP, tồn tại một cặp khi mỗi bên trực tuyến, cũng như kích thước khung và kích thước được đệm
  thời gian. Họ không thể đọc phiên, lệnh, đường dẫn, phê duyệt hoặc trò chuyện.

## Triển khai (một lần)

Bạn cần có tài khoản Cloudflare miễn phí và Node 22 trở lên.

```
cd android/relay
npm install
npx wrangler login
# 1. Make a random access key (43 characters) and keep it for the next step and for the computer's setting:
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='
# 2. Store it as a secret (it prompts for the value; it is never written to a file or to git):
npx wrangler secret put ACCESS_KEY
# 3. Deploy:
npx wrangler deploy
```

`deploy` in URL , như `https://tobi-link.<you>.workers.dev`. Kiểm tra nó: `curl https://tobi-link.<you>.workers.dev/`
câu trả lời `Tobi link relay`. Sử dụng `wss://` dạng URL đó và khóa truy cập trong cài đặt của máy tính (giai đoạn sau).

Bản thân Wrangler (công cụ của Cloudflare, không phải công cụ chuyển tiếp này hoặc ứng dụng) có thể gửi số liệu thống kê sử dụng ẩn danh; tắt nó đi với
`export WRANGLER_SEND_METRICS=false` nếu bạn thích.

Không có gì trong `wrangler.toml` là bí mật. Không thêm `ACCESS_KEY` với nó, với `.dev.vars` trong git hoặc bất kỳ tệp nào bạn cam kết.

## Xoay phím truy cập

1. Tạo một khóa mới (lệnh trên) và chạy `npx wrangler secret put ACCESS_KEY` với nó.
2. Dán giá trị tương tự vào cài đặt của máy tính. Các kết nối mới với khóa cũ bị từ chối ngay lập tức; ổ cắm được
   đã mở sẽ được đóng ở khung tiếp theo của chúng. Sau đó, máy tính sẽ gửi khóa mới đến điện thoại đã ghép nối của bạn bên trong
   kênh được mã hóa để họ không phải quét lại.
3. Nếu một phím bị rò rỉ, hãy xoay. Nó bảo vệ hạn ngạch miễn phí của bạn chứ không phải dữ liệu của bạn (được bảo vệ bằng khóa ghép nối).

## Giới hạn cấp độ miễn phí và điều gì sẽ xảy ra khi hết

Được viết từ trí nhớ về các giới hạn đã công bố của Cloudflare; kiểm tra trang của họ: Công nhân và Đồ vật bền bỉ, mỗi trang cho phép khoảng 100.000
yêu cầu một ngày trong gói miễn phí, tin nhắn WebSocket đến chiếm khoảng 1/20 yêu cầu và chi phí phòng trống gần như
không có gì vì nó ngủ đông. Một thiết lập của một máy tính và một điện thoại sẽ sử dụng vài trăm "yêu cầu" mỗi ngày. Nếu hạn ngạch là
kiệt sức, Cloudflare từ chối các yêu cầu cho đến khi thiết lập lại hàng ngày: ứng dụng thông báo "Không có chuyển tiếp" và tiếp tục làm việc tại nhà
mạng; không có gì bị mất vì không có gì được lưu trữ. Gói Công nhân được trả phí (khoảng $5 một tháng) sẽ loại bỏ giới hạn.

## Tự lưu trữ

`tools/dev-relay.ts` là cùng một chuyển tiếp trong Node đơn giản (nó chia sẻ `src/protocol.ts` với Người lao động và được kiểm tra bởi người đó
kiểm tra hành vi). Nó nói `ws://`, vì vậy hãy đặt thiết bị đầu cuối TLS ở phía trước nó trên internet.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Không có `ACCESS_KEY` nó từ chối mọi yêu cầu về phòng.

## Phát triển và thử nghiệm

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` điều hành Công nhân tại địa phương; bộ `ACCESS_KEY` cho nó với một `.dev.vars` tập tin (bị bỏ qua git).
