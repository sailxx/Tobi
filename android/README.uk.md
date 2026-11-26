[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Українська** · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi для Android

Телефонна сторона [Tobi](https://github.com/sailxx/Tobi): ваші агенти кодування як Tobi на вашому телефоні. Схвалити або відхилити їх
запити дозволів (Дозволити потрібен ваш відбиток пальця або блокування екрана), відповідати на їхні запитання, спілкуватися через AI вашого комп’ютера
постачальників і збережіть десять віджетів головного екрана. Темний за замовчуванням із синім Tobi; світло та власні кольори телефону
Налаштування &gt; Дисплей. Безкоштовно: без реклами, без виставлення рахунків, без аналітики, без облікового запису.

На основі [Coucou для Android](https://github.com/Louis-CFM/coucou/tree/main/android) від Rhytam Biswas (MIT), який є частиною
Coucou Луї Рейє. Символ, назва, значок і звуки Tobi належать Tobi; Coucou тут не використовується.

## встановити

1. Завантажити `Tobi-Android-<version>.apk` від [Релізи](https://github.com/sailxx/Tobi/releases) сторінки (Android 11 або новішої версії).
2. На комп’ютері Tobi 0.2.0 або пізнішої версії: Налаштування &gt; Телефон Android &gt; увімкнути *Посилання на телефон*, потім *Показати код сполучення*.
3. Відскануйте його за допомогою програми (або вставте `tobi://pair` посилання). Телефон і комп'ютер на одному Wi-Fi ; далеко від дому через власне реле (необов’язково).

## Віджети

Десять для вибору на головному екрані, усі на одній темній картці зі сяйвом кольору стану: Короткий огляд агентів, Tobi,
Усі ваші агенти, Tobi, великий, однорядковий статус, очікування схвалення, використання плану, завершено сьогодні, настрій Tobi і ваша команда. Вони показують
лише імена агентів і державні слова; запит завжди приймається в додатку за вашим відбитком пальця.

## Створення та тестування

JDK 17 або 21 і Android SDK (платформа 35). З цієї папки:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` знаки с `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (і `TOBI_KEY_PASSWORD`);
без них випуск APK непідписаний. Ключі ніколи не знаходяться в сховищі. Без комп'ютера: *Спробуйте демо* у програмі або
`node tools/dev-desktop.mjs --host <LAN IP>` (удаваний комп’ютер).

Сторона робочого столу є `src-tauri/src/phone_link`; протокол є [документи/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), необов'язковий
реле [документи/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Мови

Англійська, французька, іспанська, бразильська португальська, спрощена китайська, гінді, бенгальська, російська, індонезійська та арабська. Англійці
джерело є `i18n/app-strings.json`; `node scripts/gen-strings.mjs` пише ресурси.
