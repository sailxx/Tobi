[English](README.md) · **العربية** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi لـ Android

جانب الهاتف [Tobi](https://github.com/sailxx/Tobi): وكلاء الترميز الخاص بك مثل Tobi على هاتفك. الموافقة عليها أو رفضها
طلبات الأذونات (السماح يحتاج إلى بصمة إصبعك أو قفل الشاشة)، والإجابة على أسئلتهم، والدردشة من خلال AI بجهاز الكمبيوتر الخاص بك
مقدمي الخدمة، واحتفظ بعشرة أدوات على الشاشة الرئيسية. داكن بشكل افتراضي مع اللون الأزرق لـ Tobi؛ الضوء والألوان الخاصة بالهاتف موجودة
الإعدادات &gt; العرض. مجانًا: لا إعلانات، ولا فواتير، ولا تحليلات، ولا حساب.

مرتكز على [كوكو لـ Android](https://github.com/Louis-CFM/coucou/tree/main/android) بقلم ريتام بيسواس (MIT) وهو جزء من
كوكو بواسطة لويس رايلي. شخصية Tobi واسمها وأيقونتها وأصواتها مملوكة لـ Tobi؛ لا يتم استخدام Coucou هنا.

## ثَبَّتَ

1. تحميل `Tobi-Android-<version>.apk` من [الإصدارات](https://github.com/sailxx/Tobi/releases) الصفحة (Android 11 أو الأحدث).
2. على الكمبيوتر Tobi 0.2.0 أو الأحدث: الإعدادات &gt; الهاتف Android &gt; تشغيل *رابط الهاتف*, ثم *إظهار رمز الاقتران*.
3. قم بمسحه ضوئيًا باستخدام التطبيق (أو الصق ملف `tobi://pair` وصلة). الهاتف والكمبيوتر على نفس Wi-Fi؛ بعيدًا عن المنزل من خلال التتابع الخاص بك (اختياري).

## الحاجيات

عشرة للاختيار من بينها على الشاشة الرئيسية، كل ذلك في بطاقة داكنة واحدة مع توهج في لون الحالة: ملخص العملاء، Tobi في لمحة,
جميع وكلائك، Tobi، كبير، حالة الخط الواحد، الموافقات في انتظار، استخدام الخطة، انتهت اليوم، مزاج Tobi وفريقك. يظهرون
أسماء الوكلاء وكلمات الحالة فقط؛ يتم تحديد الطلب دائمًا في التطبيق، خلف بصمة إصبعك.

## بناء واختبار

JDK 17 أو 21 وAndroid SDK (المنصة 35). من هذا المجلد:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` علامات مع `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (و `TOBI_KEY_PASSWORD`);
بدونهم يكون الإصدار APK غير موقع. المفاتيح ليست في المستودع أبدًا. بدون جهاز كمبيوتر: *جرب العرض التوضيحي* في التطبيق، أو
`node tools/dev-desktop.mjs --host <LAN IP>` (كمبيوتر وهمي).

الجانب المكتبي هو `src-tauri/src/phone_link`; البروتوكول هو [المستندات/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), الاختياري
تتابع [المستندات/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## اللغات

الإنجليزية والفرنسية والإسبانية والبرتغالية البرازيلية والصينية المبسطة والهندية والبنغالية والروسية والإندونيسية والعربية. الانجليزية
المصدر هو `i18n/app-strings.json`; `node scripts/gen-strings.mjs` يكتب الموارد.
