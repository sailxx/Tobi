[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi用 Android用

電話側 [Tobi](https://github.com/sailxx/Tobi): コーディング エージェントは携帯電話上で Tobi として認識されます。彼らの意見を承認または拒否する
許可リクエスト (許可には指紋または画面ロックが必要です)、質問に答え、コンピューターの AI を通じてチャットします。
プロバイダーを管理し、10 個のホーム画面ウィジェットを保持します。デフォルトでは暗い色で、Tobi は青です。ライトと携帯電話独自の色
設定 &gt; ディスプレイ。無料: 広告なし、課金なし、分析なし、アカウントなし。

に基づく [Coucou for Android](https://github.com/Louis-CFM/coucou/tree/main/android) Rhytam Biswas ( MIT ) 作。
ルイ・ライエ作「ククー」。 Tobi のキャラクター、名前、アイコン、サウンドは Tobi 独自のものです。ここではCoucouは使用されません。

## インストール

1. ダウンロード `Tobi-Android-<version>.apk` からの [リリース](https://github.com/sailxx/Tobi/releases) ページ（Android11以降）。
2. コンピューター、Tobi 0.2.0 以降: [設定] &gt; [Android 電話] &gt; [オン] *電話リンク*, それから *ペアリングコードを表示*.
3. アプリでスキャン（または貼り付け） `tobi://pair` リンク）。同じ Wi-Fi 上の携帯電話とコンピュータ。独自のリレー (オプション) を介して自宅から離れた場所からでも。

## ウィジェット

ホーム画面から選択できる 10 個が、状態の色で光る 1 枚の暗いカードにすべて表示されます: エージェントの概要、Tobi の概要,
すべてのエージェント、Tobi 、大きい、一行ステータス、承認待ち、プランの使用状況、今日終了、Tobi の気分、およびチーム。彼らは示します
エージェント名と状態語のみ。リクエストは常にアプリ内で指紋に基づいて決定されます。

## ビルドとテスト

JDK 17 または 21 および Android SDK (プラットフォーム 35)。このフォルダーから:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` と署名する `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (そして `TOBI_KEY_PASSWORD`);
これらがなければ、リリース APK は署名されていません。キーがリポジトリに存在することはありません。コンピューターなしで: *デモを試してみる* アプリ内、または
`node tools/dev-desktop.mjs --host <LAN IP>` (偽のコンピュータ）。

デスクトップ側は、 `src-tauri/src/phone_link`; プロトコルは [ドキュメント/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), オプションの
リレー [ドキュメント/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## 言語

英語、フランス語、スペイン語、ポルトガル語（ブラジル）、中国語（簡体字）、ヒンディー語、ベンガル語、ロシア語、インドネシア語、アラビア語。イギリス人
ソースは `i18n/app-strings.json`; `node scripts/gen-strings.mjs` リソースを書き込みます。
