[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi pentru Android

Partea de telefon a [Tobi](https://github.com/sailxx/Tobi): agenții dvs. de codificare ca Tobi pe telefon. Aprobați sau respingeți-le
solicitări de permisiune (Permiteți necesită amprenta dvs. sau blocarea ecranului), răspundeți la întrebările lor, discutați prin intermediul dispozitivului AI al computerului dvs.
furnizori și păstrați zece widget-uri de pe ecranul de pornire. Întunecat în mod implicit cu albastrul lui Tobi; lumina și culorile proprii ale telefonului sunt în
Setări &gt; Afișare. Gratuit: fără reclame, fără facturare, fără analize, fără cont.

Bazat pe [Coucou pentru Android](https://github.com/Louis-CFM/coucou/tree/main/android) de Rhytam Biswas ( MIT ), care face parte din
Coucou de Louis Raillé. Caracterul, numele, pictograma și sunetele Tobi sunt proprii lui Tobi; Coucou-urile nu sunt folosite aici.

## Instala

1. Descărcați `Tobi-Android-<version>.apk` din [Lansări](https://github.com/sailxx/Tobi/releases) pagina ( Android 11 sau mai recent).
2. Pe computer, Tobi 0.2.0 sau mai târziu: Setări &gt; telefon Android &gt; porniți *Link la telefon*, apoi *Afișați codul de asociere*.
3. Scanați-l cu aplicația (sau lipiți `tobi://pair` legătură). Telefon și computer pe același Wi-Fi ; departe de casă prin propriul releu (opțional).

## Widgeturi

Zece dintre care să alegi de pe ecranul de pornire, toate pe un singur card întunecat cu o strălucire în culoarea statului: rezumatul agenților, Tobi dintr-o privire,
Toți agenții dvs., Tobi , mare, Stare pe o singură linie, Aprobari în așteptare, Utilizare plan, Terminat astăzi, starea lui Tobi și echipa dvs. Ei arată
numai numele agenților și cuvintele de stat; o solicitare este întotdeauna decisă în aplicație, în spatele amprentei tale.

## Construiți și testați

JDK 17 sau 21 și Android SDK (platforma 35). Din acest folder:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` semne cu `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (şi `TOBI_KEY_PASSWORD`);
fără ele, versiunea APK este nesemnată. Cheile nu sunt niciodată în depozit. Fără computer: *Încercați demo-ul* în aplicație sau
`node tools/dev-desktop.mjs --host <LAN IP>` (un computer simulat).

Partea desktop este `src-tauri/src/phone_link`; protocolul este [documente/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), opționalul
releu [documente/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Limbi

Engleză, franceză, spaniolă, portugheză braziliană, chineză simplificată, hindi, bengaleză, rusă, indoneziană și arabă. Englezii
sursa este `i18n/app-strings.json`; `node scripts/gen-strings.mjs` scrie resursele.
