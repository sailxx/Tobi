[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi 为 Android

手机端的 [Tobi](https://github.com/sailxx/Tobi): 您手机上的编码代理为 Tobi。批准或拒绝他们的
权限请求（允许需要您的指纹或屏幕锁定），回答他们的问题，通过计算机的 AI 聊天
提供商，并保留十个主屏幕小部件。默认为深色，Tobi 为蓝色；光线和手机本身的颜色
设置 &gt; 显示。免费：无广告、无计费、无分析、无帐户。

基于 [凑凑Android](https://github.com/Louis-CFM/coucou/tree/main/android) 作者：Rhytam Biswas ( MIT )，它是
路易斯·拉里 (Louis Raillé) 的《Coucou》。 Tobi的角色、名称、图标和声音均为Tobi自己的；这里不使用Coucou。

## 安装

1. 下载 `Tobi-Android-<version>.apk` 从 [发布](https://github.com/sailxx/Tobi/releases) 页（Android 11 或更高版本）。
2. 在计算机上、Tobi、0.2.0 或更高版本：设置 &gt; Android 手机 &gt; 开机 *电话链接*, 然后 *显示配对码*.
3. 使用应用程序扫描（或粘贴 `tobi://pair` 关联）。手机和电脑在同一个Wi-Fi上；通过您自己的中继（可选）离开家。

## 小部件

主屏幕上有十种可供选择，全部都在一张带有状态颜色发光的暗卡上：特工摘要，Tobi 一目了然,
您所有的代理商，Tobi，大，一线状态，审批等待，计划使用，今天完成，Tobi 的心情和您的团队。他们展示
仅代理人姓名和陈述词；请求始终由应用程序在您的指纹后面决定。

## 构建和测试

JDK 17 或 21 和 Android SDK（平台 35）。从这个文件夹:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` 标志与 `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (和 `TOBI_KEY_PASSWORD`);
没有它们，APK 版本是未签名的。密钥永远不会在存储库中。没有电脑: *尝试演示* 在应用程序中，或
`node tools/dev-desktop.mjs --host <LAN IP>` (一台假装的计算机）。

桌面端是 `src-tauri/src/phone_link`; 协议是 [文档/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), 可选的
中继 [文档/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## 语言

英语、法语、西班牙语、巴西葡萄牙语、简体中文、印地语、孟加拉语、俄语、印度尼西亚语和阿拉伯语。英国人
来源是 `i18n/app-strings.json`; `node scripts/gen-strings.mjs` 写资源。
