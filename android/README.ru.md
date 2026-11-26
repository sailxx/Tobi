[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · **Русский** · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi для Android

Телефонная сторона [Tobi](https://github.com/sailxx/Tobi): ваши агенты кодирования как Tobi на вашем телефоне. Одобрить или отклонить их
запросы разрешений (разрешить требуется отпечаток пальца или блокировка экрана), отвечать на их вопросы, общаться в чате через AI вашего компьютера
поставщиков и сохраните десять виджетов на главном экране. По умолчанию тёмный с синим цветом Tobi; свет и собственные цвета телефона включены.
Настройки &gt; Дисплей. Бесплатно: без рекламы, без выставления счетов, без аналитики, без учетной записи.

На основе [Куку для Android](https://github.com/Louis-CFM/coucou/tree/main/android) автор Rhytam Biswas (MIT), который является частью
Куку Луи Райле. Символ, имя, значок и звуки Tobi принадлежат Tobi; Куку здесь не используется.

## Установить

1. Скачать `Tobi-Android-<version>.apk` из [Релизы](https://github.com/sailxx/Tobi/releases) странице ( Android 11 или новее).
2. На компьютере Tobi 0.2.0 или новее: Настройки &gt; Телефон Android &gt; включить *Ссылка на телефон*, затем *Показать код сопряжения*.
3. Отсканируйте его с помощью приложения (или вставьте `tobi://pair` связь). Телефон и компьютер на одном и том же Wi-Fi; вдали от дома через собственное реле (опционально).

## Виджеты

Десять вариантов выбора на главном экране, все на одной темной карточке со свечением цвета штата: краткий обзор агентов, Tobi,
Все ваши агенты, Tobi, большой, Однострочный статус, Ожидание одобрения, Использование плана, Завершено сегодня, Настроение Tobi и Ваша команда. Они показывают
только имена агентов и государственные слова; Запрос всегда решается в приложении по отпечатку пальца.

## Сборка и тестирование

JDK 17 или 21 и Android SDK (платформа 35). Из этой папки:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` знаки с `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (и `TOBI_KEY_PASSWORD`);
без них релиз APK неподписан. Ключи никогда не находятся в репозитории. Без компьютера: *Попробуйте демо* в приложении или
`node tools/dev-desktop.mjs --host <LAN IP>` (псевдокомпьютер).

Сторона рабочего стола `src-tauri/src/phone_link`; протокол [документы/ANDROID_LINK.md](../docs/ANDROID_LINK.md), необязательный
реле [документы/RELAY_LINK.md](../docs/RELAY_LINK.md).

## Языки

Английский, французский, испанский, бразильский португальский, упрощенный китайский, хинди, бенгальский, русский, индонезийский и арабский. английский
источник `i18n/app-strings.json`; `node scripts/gen-strings.mjs` пишет ресурсы.
