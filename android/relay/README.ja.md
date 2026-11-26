[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobiリンクリレー

小型でキーのない Cloudflare Worker により、 *Tobi用 Android用* とデスクトップ Tobi をインターネット経由で同期します。
VPN も共有 Wi-Fi も存在しない、異なるネットワーク。 **ルイスとは別物です `relay/`** (APNsキーを保持しており、
iPhone Live アクティビティのみを実行します)、あなた自身の Cloudflare アカウントにデプロイされます。

ワイヤは次のように指定されます。 `docs/RELAY_LINK.md`; 推論はその中にある `android/RELAY_PLAN.md`; 段階的な展開とモバイルデータ上の電話のテストは次のとおりです。 `docs/RELAY_DEPLOY.md`.

## 何ができるのか、何ができないのか

- パソコンもスマホも開く **アウトバウンド** WebSocket をそれに接続します。各バイナリ フレームを他のピアに転送します。
  部屋はそのまま。内部のすべては 2 つのアプリによってエンドツーエンドで暗号化されます; **リレーはコンテンツキーを決して認識しません**.
- 何も保存せず ( KV 、 R2 、データベースもストレージ呼び出しもなし)、何もログに記録せず (可観測性はオフです)、アカウントはありません。
  フレームをバッファリングしません。存在しないピアのフレームはドロップされます。
- まさに当てはまります **一つの秘密**, アクセス キー。リクエストによってルームの作成またはルームへの参加のみが許可されます。それがないとリレー
  すべてを拒否します (フェールクローズ)。
- オペレーターとCloudflareは、IPアドレス、ペアリングの存在、両側がオンラインの場合、パディングされたフレームサイズとパディングフレームサイズを確認できます。
  タイミング。セッション、コマンド、パス、承認、チャットを読み取ることはできません。

## デプロイ (1 回)

無料のCloudflareアカウントとNode 22以降が必要です。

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

`deploy` のように URL を出力します。 `https://tobi-link.<you>.workers.dev`。チェックしてください: `curl https://tobi-link.<you>.workers.dev/`
答え `Tobi link relay`。を使用します。 `wss://` URL のフォームとコンピューターの設定のアクセス キー (後の段階)。

Wrangler 自体 (このリレーやアプリではなく Cloudflare のツール) は匿名の使用統計を送信する場合があります。それをオフにする
`export WRANGLER_SEND_METRICS=false` もしよろしければ。

何も入っていない `wrangler.toml` は秘密です。追加しないでください `ACCESS_KEY` それに、それに `.dev.vars` git 内、またはコミットした任意のファイルに保存します。

## アクセスキーのローテーション

1. 新しいキーを作成し（上記のコマンド）、実行します `npx wrangler secret put ACCESS_KEY` それと一緒に。
2. 同じ値をコンピュータの設定に貼り付けます。古いキーを使用した新しい接続はすぐに拒否されます。ソケット
   すでに開いているものは次のフレームで閉じられます。次に、コンピュータは、ペアリングされた電話機に新しいキーを送信します。
   暗号化されたチャネルなので、再度スキャンする必要はありません。
3. キーが漏れた場合は回転させます。これは、データ (ペアリング キーによって保護される) ではなく、無料割り当てを保護します。

## 無料利用枠の制限と制限がなくなるとどうなるか

Cloudflare の公開された制限の記憶に基づいて書かれています。ページを確認してください: Workers と Durable Object ではそれぞれ約 100,000
無料プランでは 1 日あたりのリクエスト数、受信 WebSocket メッセージはリクエストの約 1/20 としてカウントされ、アイドル状態のルームにはほぼコストがかかります
冬眠しているので何もありません。 1 台のコンピュータと 1 台の電話のセットアップでは、1 日に数百の「リクエスト」が使用されます。割り当てが
疲れきっていると、Cloudflare は毎日リセットされるまでリクエストを拒否します。アプリは「リレーが利用できません」と表示され、自宅で動作し続けます。
ネットワーク;何も保存されないため、何も失われません。有料の Workers プラン (月額約 5 ドル) では上限がなくなりました。

## セルフホスティング

`tools/dev-relay.ts` プレーンノード内の同じリレーです（共有します） `src/protocol.ts` ワーカーと連携し、同じワーカーによってチェックされます
行動テスト）。それは話します `ws://`, したがって、インターネット上のその前にTLSターミネーターを置きます。

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

それなし `ACCESS_KEY` すべての部屋のリクエストを拒否します。

## 開発とテスト

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` Worker をローカルで実行します。セット `ACCESS_KEY` それのために `.dev.vars` ファイル (git 無視)。
