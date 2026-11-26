[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi 為 Android

手機端的 [Tobi](https://github.com/sailxx/Tobi): 您手機上的編碼代理為 Tobi。批准或拒絕他們的
權限請求（允許需要您的指紋或螢幕鎖定），回答他們的問題，透過電腦的 AI 聊天
提供者，並保留十個主螢幕小工具。預設為深色，Tobi 為藍色；光線和手機本身的顏色
設定 &gt; 顯示。免費：無廣告、無計費、無分析、無帳戶。

基於 [湊通Android](https://github.com/Louis-CFM/coucou/tree/main/android) 作者：Rhytam Biswas ( MIT )，它是
路易斯·拉里 (Louis Raillé) 的《Coucou》。 Tobi的角色、名字、圖標和聲音都是Tobi自己的；這裡不使用Coucou。

## 安裝

1. 下載 `Tobi-Android-<version>.apk` 從 [發布](https://github.com/sailxx/Tobi/releases) 頁（Android 11 或更高版本）。
2. 在電腦上、Tobi、0.2.0 或更高版本：設定 &gt; Android 手機 &gt; 開機 *電話連結*, 然後 *顯示配對碼*.
3. 使用應用程式掃描（或貼上 `tobi://pair` 關聯）。手機和電腦在同一個Wi-Fi上；透過您自己的中繼（可選）離開家。

## 小部件

主畫面上有十種可供選擇，全部都在一張帶有狀態顏色發光的暗卡上：特工摘要，Tobi 一目了然,
您所有的代理商，Tobi，大，一線狀態，審批等待，計劃使用，今天完成，Tobi 的心情和您的團隊。他們展示
僅代理人姓名和陳述詞；請求始終由應用程式在您的指紋後面決定。

## 建置和測試

JDK 17 或 21 和 Android SDK（平台 35）。從這個資料夾:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` 標誌與 `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (和 `TOBI_KEY_PASSWORD`);
沒有它們，APK 版本是未簽署的。密鑰永遠不會在儲存庫中。沒有電腦: *嘗試演示* 在應用程式中，或
`node tools/dev-desktop.mjs --host <LAN IP>` (一台假裝的計算機）。

桌面端是 `src-tauri/src/phone_link`; 協議是 [文檔/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), 可選的
中繼 [文檔/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## 語言

英語、法語、西班牙語、巴西葡萄牙語、簡體中文、印地語、孟加拉語、俄語、印尼語和阿拉伯語。英國人
來源是 `i18n/app-strings.json`; `node scripts/gen-strings.mjs` 寫資源。
