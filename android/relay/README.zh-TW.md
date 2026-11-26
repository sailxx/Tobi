[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi連結繼電器

一個小型、無金鑰的 Cloudflare Worker，可以讓 *Tobi 為 Android* 以及透過網路同步的桌面 Tobi，來自
不同的網絡，沒有 VPN 和共享的 Wi-Fi 。 **它與路易斯的分開 `relay/`** (其中包含 APNs 密鑰並且
僅進行 iPhone Live 活動）並由您在您自己的 Cloudflare 帳戶上部署。

電線指定為 `docs/RELAY_LINK.md`; 推理是在 `android/RELAY_PLAN.md`; 逐步部署和手機數據測試正在進行中 `docs/RELAY_DEPLOY.md`.

## 它能做什麼，不能做什麼

- 電腦和手機都打開 **出境** WebSockets 到它。它將每個二進位幀轉發到另一個對等點
  房間，就這樣。裡面的所有內容都由兩個應用程式端對端加密; **中繼永遠不會看到內容金鑰**.
- 它不儲存任何內容（沒有 KV 、沒有 R2 、沒有資料庫、沒有儲存呼叫）、不記錄任何內容（可觀察性關閉）、沒有帳戶，並且
  從不緩衝幀：不存在的對等方的幀將被丟棄。
- 它恰好滿足 **一個秘密**, 存取密鑰，僅允許請求建立或加入房間。沒有它的繼電器
  拒絕一切（失敗關閉）。
- 當每一方都在線上時，操作員和 Cloudflare 可以看到 IP 位址、存在配對以及填充的幀大小和
  定時。他們無法讀取會話、命令、路徑、批准或聊天。

## 部署（一次）

您需要一個免費的 Cloudflare 帳戶和 Node 22 或更高版本。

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

`deploy` 列印 URL ，例如 `https://tobi-link.<you>.workers.dev`。檢查一下: `curl https://tobi-link.<you>.workers.dev/`
答案 `Tobi link relay`。使用 `wss://` URL 的形式和電腦設定中的存取金鑰（稍後階段）。

Wrangler 本身（Cloudflare 的工具，而不是此中繼或應用程式）可能會發送匿名使用統計資料；將其關閉
`export WRANGLER_SEND_METRICS=false` 如果你願意的話。

裡面什麼都沒有 `wrangler.toml` 是秘密。請勿添加 `ACCESS_KEY` 到它，到 `.dev.vars` 在 git 中，或您提交的任何文件中。

## 輪換訪問密鑰

1. 建立一個新密鑰（上面的命令）並運行 `npx wrangler secret put ACCESS_KEY` 與它。
2. 將相同的值貼到計算機的設定中。使用舊密鑰的新連接立即被拒絕；插座是
   已經打開的在下一幀處關閉。然後，計算機將新密鑰發送到您在
   加密通道，因此他們不必再次掃描。
3. 如果鑰匙洩漏，請旋轉。它保護您的免費配額，而不是您的資料（受配對金鑰保護）。

## 免費套餐限制以及用完後會發生什麼

根據對 Cloudflare 已發布限制的記憶編寫；檢查他們的頁面：Workers 和 Durable Objects 各自允許大約 100,000
免費方案中每天的請求數，傳入的 WebSocket 訊息大約佔請求的 1/20，閒置房間的成本幾乎是
沒有什麼，因為它冬眠了。一台電腦和一部電話的設定每天會使用數百個「請求」。如果配額是
筋疲力盡，Cloudflare 拒絕請求，直到每日重置：應用程式顯示「中繼不可用」並繼續在家工作
網路;沒有任何東西遺失，因為沒有任何東西被儲存。受薪工人計劃（每月約 5 美元）取消了上限。

## 自託管

`tools/dev-relay.ts` 是普通節點中的相同中繼（它共享 `src/protocol.ts` 與工人一起檢查並由同一工人檢查
行為測試）。它會說話 `ws://`, 所以在網路上在它前面放一個TLS終結符。

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

沒有 `ACCESS_KEY` 它拒絕每一個房間的要求。

## 開發和測試

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` 在本地運行 Worker；放 `ACCESS_KEY` 對於它與 `.dev.vars` 文件（git 忽略）。
