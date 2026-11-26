[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi链接继电器

一个小型、无密钥的 Cloudflare Worker，可以让 *Tobi 为 Android* 以及通过互联网同步的桌面 Tobi，来自
不同的网络，没有 VPN 和共享的 Wi-Fi 。 **它与路易斯的分开 `relay/`** (其中包含 APNs 密钥并且
仅进行 iPhone Live 活动）并由您在您自己的 Cloudflare 帐户上部署。

电线指定为 `docs/RELAY_LINK.md`; 推理是在 `android/RELAY_PLAN.md`; 分步部署和手机数据测试正在进行中 `docs/RELAY_DEPLOY.md`.

## 它能做什么，不能做什么

- 电脑和手机都打开 **出境** WebSockets 到它。它将每个二进制帧转发到另一个对等点
  房间，就这样。里面的所有内容都由两个应用程序端到端加密; **中继永远不会看到内容密钥**.
- 它不存储任何内容（没有 KV 、没有 R2 、没有数据库、没有存储调用）、不记录任何内容（可观察性关闭）、没有帐户，并且
  从不缓冲帧：不存在的对等方的帧将被丢弃。
- 它恰好满足 **一个秘密**, 访问密钥，仅允许请求创建或加入房间。没有它的继电器
  拒绝一切（失败关闭）。
- 当每一方都在线时，操作员和 Cloudflare 可以看到 IP 地址、存在配对以及填充的帧大小和
  定时。他们无法读取会话、命令、路径、批准或聊天。

## 部署（一次）

您需要一个免费的 Cloudflare 帐户和 Node 22 或更高版本。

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

`deploy` 打印 URL ，例如 `https://tobi-link.<you>.workers.dev`。检查一下: `curl https://tobi-link.<you>.workers.dev/`
答案 `Tobi link relay`。使用 `wss://` URL 的形式和计算机设置中的访问密钥（稍后阶段）。

Wrangler 本身（Cloudflare 的工具，而不是此中继或应用程序）可能会发送匿名使用统计数据；将其关闭
`export WRANGLER_SEND_METRICS=false` 如果你愿意的话。

里面什么都没有 `wrangler.toml` 是秘密。请勿添加 `ACCESS_KEY` 到它，到 `.dev.vars` 在 git 中，或您提交的任何文件中。

## 轮换访问密钥

1. 创建一个新密钥（上面的命令）并运行 `npx wrangler secret put ACCESS_KEY` 与它。
2. 将相同的值粘贴到计算机的设置中。使用旧密钥的新连接立即被拒绝；插座是
   已经打开的在下一帧处关闭。然后，计算机将新密钥发送到您在
   加密通道，因此他们不必再次扫描。
3. 如果钥匙泄漏，请旋转。它保护您的免费配额，而不是您的数据（受配对密钥保护）。

## 免费套餐限制以及用完后会发生什么

根据对 Cloudflare 已发布限制的记忆编写；检查他们的页面：Workers 和 Durable Objects 各自允许大约 100,000
免费计划中每天的请求数，传入的 WebSocket 消息大约占请求的 1/20，闲置房间的成本几乎是
没有什么，因为它冬眠了。一台计算机和一部电话的设置每天会使用数百个“请求”。如果配额是
筋疲力尽，Cloudflare 拒绝请求，直到每日重置：应用程序显示“中继不可用”并继续在家里工作
网络;没有任何东西丢失，因为没有任何东西被存储。带薪工人计划（每月约 5 美元）取消了上限。

## 自托管

`tools/dev-relay.ts` 是普通节点中的相同中继（它共享 `src/protocol.ts` 与工人一起检查并由同一工人检查
行为测试）。它会说话 `ws://`, 所以在网上在它前面放一个TLS终结符。

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

没有 `ACCESS_KEY` 它拒绝每一个房间的要求。

## 开发和测试

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` 在本地运行 Worker；放 `ACCESS_KEY` 对于它与 `.dev.vars` 文件（git 忽略）。
