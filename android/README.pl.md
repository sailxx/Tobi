[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi dla Android

Strona telefonu [Tobi](https://github.com/sailxx/Tobi): swoich agentów kodujących jako Tobi na swoim telefonie. Zatwierdź lub odrzuć ich
prośby o pozwolenie (Zezwalaj na odcisk palca lub blokadę ekranu), odpowiadaj na pytania, rozmawiaj przez AI komputera
dostawców i zachowaj dziesięć widżetów na ekranie głównym. Domyślnie ciemny z niebieskim Tobi; światło i kolory telefonu są widoczne
Ustawienia &gt; Wyświetlacz. Bezpłatnie: bez reklam, bez rozliczeń, bez analiz, bez konta.

Na podstawie [Coucou dla Android](https://github.com/Louis-CFM/coucou/tree/main/android) autorstwa Rhytama Biswasa (MIT), który jest częścią
Coucou autorstwa Louisa Raille. Znak, nazwa, ikona i dźwięki Tobi są własnością Tobi; Coucou nie są tutaj używane.

## Zainstalować

1. Pobierać `Tobi-Android-<version>.apk` z [Wydania](https://github.com/sailxx/Tobi/releases) strona (Android 11 lub nowsza wersja).
2. Na komputerze Tobi 0.2.0 lub nowszy: Ustawienia &gt; Telefon Android &gt; włącz *Połączenie telefoniczne*, Następnie *Pokaż kod parowania*.
3. Zeskanuj go za pomocą aplikacji (lub wklej plik `tobi://pair` połączyć). Telefon i komputer na tym samym Wi-Fi; poza domem za pośrednictwem własnego przekaźnika (opcjonalnie).

## Widżety

Dziesięć do wyboru na ekranie głównym, wszystko na jednej ciemnej karcie z poświatą w kolorze stanu: Podsumowanie agentów, Tobi w skrócie,
Wszyscy twoi agenci, Tobi, duży, Stan w jednej linii, Oczekujące zatwierdzenia, Wykorzystanie planu, Zakończono dzisiaj, Nastrój Tobi i Twój zespół. Pokazują
tylko nazwy agentów i słowa państwowe; decyzja o prośbie jest zawsze podejmowana w aplikacji, za odciskiem palca.

## Buduj i testuj

JDK 17 lub 21 i Android SDK (platforma 35). Z tego folderu:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` znaki z `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (I `TOBI_KEY_PASSWORD`);
bez nich wydanie APK jest niepodpisane. Klucze nigdy nie znajdują się w repozytorium. Bez komputera: *Wypróbuj wersję demonstracyjną* w aplikacji lub
`node tools/dev-desktop.mjs --host <LAN IP>` (udawany komputer).

Strona pulpitu jest `src-tauri/src/phone_link`; protokół jest [dokumentacja/ANDROID_LINK.md](../docs/ANDROID_LINK.md), opcjonalne
przekaźnik [dokumentacja/RELAY_LINK.md](../docs/RELAY_LINK.md).

## Języki

Angielski, francuski, hiszpański, portugalski brazylijski, chiński uproszczony, hindi, bengalski, rosyjski, indonezyjski i arabski. Anglicy
źródło jest `i18n/app-strings.json`; `node scripts/gen-strings.mjs` pisze zasoby.
