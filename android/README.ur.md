[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · **اردو** · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi برائے Android

فون کی طرف [Tobi](https://github.com/sailxx/Tobi): آپ کے کوڈنگ ایجنٹ آپ کے فون پر Tobi کے بطور۔ ان کی منظوری یا تردید
اجازت کی درخواستیں (اجازت دیں آپ کے فنگر پرنٹ یا اسکرین لاک کی ضرورت ہے)، ان کے سوالات کا جواب دیں، اپنے کمپیوٹر کے AI کے ذریعے چیٹ کریں
فراہم کنندگان، اور دس ہوم اسکرین ویجٹ رکھیں۔ Tobi کے نیلے رنگ کے ساتھ بطور ڈیفالٹ گہرا؛ روشنی اور فون کے اپنے رنگ ہیں۔
ترتیبات &gt; ڈسپلے۔ مفت: کوئی اشتہار نہیں، کوئی بلنگ نہیں، کوئی تجزیات نہیں، کوئی اکاؤنٹ نہیں۔

کی بنیاد پر [Android کے لیے کوکو](https://github.com/Louis-CFM/coucou/tree/main/android) Rhytam Biswas ( MIT ) کی طرف سے، جس کا حصہ ہے۔
کوکو بذریعہ لوئس ریلے۔ Tobi کردار، نام، آئیکن اور آوازیں Tobi کی اپنی ہیں۔ کوکو یہاں استعمال نہیں کیا جاتا ہے۔

## انسٹال کریں۔

1. ڈاؤن لوڈ کریں۔ `Tobi-Android-<version>.apk` سے [جاری کرتا ہے۔](https://github.com/sailxx/Tobi/releases) صفحہ (Android 11 یا بعد میں)۔
2. کمپیوٹر پر، Tobi 0.2.0 یا بعد میں: سیٹنگز &gt; Android فون &gt; آن کریں *فون لنک*, پھر *جوڑا بنانے کا کوڈ دکھائیں۔*.
3. اسے ایپ سے اسکین کریں (یا پیسٹ کریں۔ `tobi://pair` لنک)۔ فون اور کمپیوٹر ایک ہی Wi-Fi پر؛ آپ کے اپنے ریلے کے ذریعے گھر سے دور (اختیاری)۔

## وجیٹس

ہوم اسکرین پر سے منتخب کرنے کے لیے دس، ریاست کے رنگ میں چمک کے ساتھ ایک ہی سیاہ کارڈ پر: ایجنٹوں کا خلاصہ، Tobi ایک نظر میں,
آپ کے تمام ایجنٹ، Tobi، بڑی، ایک لائن کی حیثیت، منظوریوں کا انتظار، منصوبہ بندی کے استعمال، آج ختم، Tobi کا موڈ اور آپ کی ٹیم۔ وہ دکھاتے ہیں۔
ایجنٹ کے نام اور صرف ریاستی الفاظ؛ درخواست کا فیصلہ ہمیشہ آپ کے فنگر پرنٹ کے پیچھے ایپ میں کیا جاتا ہے۔

## بنائیں اور ٹیسٹ کریں۔

JDK 17 یا 21 اور Android SDK (پلیٹ فارم 35)۔ اس فولڈر سے:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` کے ساتھ نشانیاں `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (اور `TOBI_KEY_PASSWORD`);
ان کے بغیر رہائی APK غیر دستخط شدہ ہے۔ چابیاں کبھی بھی ذخیرہ میں نہیں ہوتیں۔ کمپیوٹر کے بغیر: *ڈیمو آزمائیں۔* ایپ میں، یا
`node tools/dev-desktop.mjs --host <LAN IP>` (ایک دکھاوا کمپیوٹر)۔

ڈیسک ٹاپ سائیڈ ہے۔ `src-tauri/src/phone_link`; پروٹوکول ہے [docs/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), اختیاری
ریلے [docs/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## زبانیں

انگریزی، فرانسیسی، ہسپانوی، برازیلی پرتگالی، آسان چینی، ہندی، بنگالی، روسی، انڈونیشیائی اور عربی۔ انگریز
ذریعہ ہے `i18n/app-strings.json`; `node scripts/gen-strings.mjs` وسائل لکھتے ہیں۔
