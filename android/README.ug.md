[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · **ئۇيغۇرچە** · [Tiếng Việt](README.vi.md)

# Android ئۈچۈن Tobi

يان تېلېفون [Tobi](https://github.com/sailxx/Tobi): كودلاش ۋاكالەتچىلىرىڭىز تېلېفونىڭىزدا Tobi. ئۇلارنى تەستىقلاڭ ياكى رەت قىلىڭ
ئىجازەت تەلەپلىرى (بارماق ئىزى ياكى ئېكران قۇلۇپىغا ئېھتىياجلىق) ، ئۇلارنىڭ سوئاللىرىغا جاۋاب بېرىڭ ، كومپيۇتېرىڭىزنىڭ AI ئارقىلىق پاراڭلىشىڭ
تەمىنلىگۈچىلەر ۋە ئون ئائىلە ئېكرانى كىچىك قوراللىرىنى ساقلاڭ. سۈكۈتتىكى ھالەتتە Tobi نىڭ كۆك. يېنىك ۋە تېلېفوننىڭ ئۆزىنىڭ رەڭلىرى بار
تەڭشەك&gt; كۆرسىتىش. ھەقسىز: ئېلان يوق ، ھېسابات يوق ، ئانالىز يوق ، ھېسابات يوق.

ئاساسىدا [Coucou for Android](https://github.com/Louis-CFM/coucou/tree/main/android) Rhytam Biswas (MIT) نىڭ بىر قىسمى
Louis Raillé تەرىپىدىن يېزىلغان. Tobi ھەرپ ، ئىسىم ، سىنبەلگە ۋە ئاۋاز Tobi نىڭ ئۆزىگە تەۋە. Coucou's بۇ يەردە ئىشلىتىلمەيدۇ.

## قاچىلاش

1. چۈشۈرۈش `Tobi-Android-<version>.apk` from [تارقىتىلدى](https://github.com/sailxx/Tobi/releases) بەت (Android 11 ياكى ئۇنىڭدىن يۇقىرى).
2. كومپيۇتېردا Tobi 0.2.0 ياكى ئۇنىڭدىن كېيىنكى نەشرى: تەڭشەكلەر&gt; Android تېلېفون&gt; قوزغىتىڭ. *تېلېفون ئۇلىنىشى*, ئاندىن *جۈپلىشىش كودىنى كۆرسەت*.
3. ئۇنى ئەپ بىلەن سايىلەڭ (ياكى چاپلاڭ) `tobi://pair` ئۇلىنىش). ئوخشاش Wi-Fi دىكى تېلېفون ۋە كومپيۇتېر ئۆيىڭىزدىن يىراقلاشتۇرۇڭ.

## كىچىك قوراللار

ئائىلە ئېكرانىدىن تاللاشقا بولىدىغان ئون ، ھەممىسىنىڭ رەڭگى پارقىراپ تۇرىدىغان بىر قاراڭغۇ كارتا: ۋاكالەتچىلەر خۇلاسىسى ، بىر قاراپلا Tobi,
بارلىق ۋاكالەتچىلىرىڭىز ، Tobi ، چوڭ ، بىر قۇر ھالىتى ، تەستىقلاش كۈتۈش ، پىلان ئىشلىتىش ، بۈگۈن تاماملاندى ، Tobi نىڭ كەيپىياتى ۋە گۇرۇپپىڭىز. ئۇلار كۆرسىتىدۇ
ۋاكالەتچى ئىسمى ۋە دۆلەت سۆزى بىر ئەپ ھەمىشە بارماق ئىزىڭىزنىڭ ئارقىسىدا قارار قىلىنىدۇ.

## قۇرۇش ۋە سىناق قىلىش

JDK 17 ياكى 21 ۋە Android SDK (سۇپا 35). بۇ ھۆججەت قىسقۇچتىن:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` with signs `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (ۋە `TOBI_KEY_PASSWORD`);
ئۇلار بولمىسا APK ئېلان قىلىنمىغان. ئاچقۇچلار ئامباردا ئەمەس. كومپيۇتېر بولمىسا: *كۆرسەتمە سىناپ بېقىڭ* ئەپتە ياكى
`node tools/dev-desktop.mjs --host <LAN IP>` (ياسىنىۋالغان كومپيۇتېر).

ئۈستەل يۈزى `src-tauri/src/phone_link`; بۇ كېلىشىم [docs / ANDROID_LINK.md](../docs/ANDROID_LINK.md), ئىختىيارىي
relay [docs / RELAY_LINK.md](../docs/RELAY_LINK.md).

## تىللار

ئىنگلىزچە ، فىرانسۇزچە ، ئىسپانچە ، بىرازىلىيەلىك پورتۇگالچە ، ئاددىيلاشتۇرۇلغان خەنزۇچە ، ھىندىچە ، بېنگالچە ، رۇسچە ، ھىندونېزىيەچە ۋە ئەرەبچە. The English
مەنبە `i18n/app-strings.json`; `node scripts/gen-strings.mjs` بايلىقلارنى يازىدۇ.
