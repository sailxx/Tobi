[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi für Android

Die Telefonseite von [Tobi](https://github.com/sailxx/Tobi): Ihre Codierungsagenten als Tobi auf Ihrem Telefon. Genehmigen oder leugnen Sie sie
Berechtigungsanfragen (Zulassen benötigt Ihren Fingerabdruck oder Ihre Bildschirmsperre), beantworten ihre Fragen und chatten über den AI Ihres Computers
Anbieter und behalten Sie zehn Startbildschirm-Widgets bei. Standardmäßig dunkel mit dem Blau von Tobi; Licht und die Farben des Telefons sind vorhanden
Einstellungen &gt; Anzeige. Kostenlos: keine Werbung, keine Abrechnung, keine Analysen, kein Konto.

Bezogen auf [Coucou für Android](https://github.com/Louis-CFM/coucou/tree/main/android) von Rhytam Biswas (MIT), das Teil von ist
Coucou von Louis Raillé. Der Tobi-Charakter, der Name, das Symbol und die Sounds sind Tobi-eigene; Coucous werden hier nicht verwendet.

## Installieren

1. Herunterladen `Tobi-Android-<version>.apk` aus dem [Veröffentlichungen](https://github.com/sailxx/Tobi/releases) Seite (Android 11 oder höher).
2. Auf dem Computer Tobi 0.2.0 oder höher: Einstellungen &gt; Android-Telefon &gt; einschalten *Telefonverbindung*, Dann *Kopplungscode anzeigen*.
3. Scannen Sie es mit der App (oder fügen Sie es ein `tobi://pair` Link). Telefon und Computer auf demselben Wi-Fi; auswärts über Ihre eigene Staffel (optional).

## Widgets

Zehn zur Auswahl auf dem Startbildschirm, alle auf einer dunklen Karte mit einem Schimmer in der Farbe des Staates: Zusammenfassung der Agenten, Tobi auf einen Blick,
Alle Ihre Agenten, Tobi, groß, One-Line-Status, Genehmigungen warten, Nutzung planen, Heute abgeschlossen, Stimmung von Tobi und Ihr Team. Sie zeigen
nur Agentennamen und Staatswörter; Über eine Anfrage wird immer in der App hinter Ihrem Fingerabdruck entschieden.

## Bauen und testen

JDK 17 oder 21 und der Android SDK (Plattform 35). Aus diesem Ordner:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` Schilder mit `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (Und `TOBI_KEY_PASSWORD`);
Ohne sie ist die Version APK nicht signiert. Schlüssel befinden sich niemals im Repository. Ohne Computer: *Probieren Sie die Demo aus* in der App, bzw
`node tools/dev-desktop.mjs --host <LAN IP>` (ein vorgetäuschter Computer).

Die Desktop-Seite ist `src-tauri/src/phone_link`; Das Protokoll ist [Dokumente/ANDROID_LINK.md](../docs/ANDROID_LINK.md), die Wahl
Relais [Dokumente/RELAY_LINK.md](../docs/RELAY_LINK.md).

## Sprachen

Englisch, Französisch, Spanisch, brasilianisches Portugiesisch, vereinfachtes Chinesisch, Hindi, Bengali, Russisch, Indonesisch und Arabisch. Die Engländer
Quelle ist `i18n/app-strings.json`; `node scripts/gen-strings.mjs` schreibt die Ressourcen.
