[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi pro Android

Strana telefonu [Tobi](https://github.com/sailxx/Tobi): vaše kódovací agenty jako Tobi na vašem telefonu. Schválit nebo zamítnout jejich
žádosti o povolení (Povolit potřebuje váš otisk prstu nebo zámek obrazovky), odpovídat na jejich otázky, chatovat prostřednictvím AI vašeho počítače
poskytovatelů a ponechat si deset widgetů na domovské obrazovce. Tmavé ve výchozím nastavení s modrou barvou Tobi; světlo a vlastní barvy telefonu jsou in
Nastavení &gt; Displej. Zdarma: žádné reklamy, žádné fakturace, žádné analýzy, žádný účet.

Na základě [Coucou pro Android](https://github.com/Louis-CFM/coucou/tree/main/android) od Rhytama Biswase ( MIT ), který je součástí
Coucou od Louise Raillého. Postava, jméno, ikona a zvuky Tobi jsou vlastní Tobi; Coucou se zde nepoužívají.

## Instalovat

1. Stáhnout `Tobi-Android-<version>.apk` z [Vydání](https://github.com/sailxx/Tobi/releases) stránka ( Android 11 nebo novější).
2. Na počítači Tobi 0.2.0 nebo novější: Nastavení &gt; Android telefon &gt; zapnout *Telefonní odkaz*, pak *Zobrazit párovací kód*.
3. Naskenujte jej pomocí aplikace (nebo vložte `tobi://pair` odkaz). Telefon a počítač na stejném Wi-Fi; daleko od domova prostřednictvím vlastního relé (volitelné).

## Widgety

Na domovské obrazovce si můžete vybrat z deseti, vše na jedné tmavé kartě se zářící barvou státu: Přehled agentů, Tobi na první pohled,
Všichni vaši agenti, Tobi, velký, Stav na jednom řádku, Čekání na schválení, Plán využití, Dnes hotovo, nálada Tobi a Váš tým. Ukazují
pouze jména agentů a státní slova; žádost se vždy rozhoduje v aplikaci, za otiskem prstu.

## Stavějte a testujte

JDK 17 nebo 21 a Android SDK (platforma 35). Z této složky:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` znamení s `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (a `TOBI_KEY_PASSWORD`);
bez nich je vydání APK nepodepsané. Klíče nikdy nejsou v úložišti. Bez počítače: *Zkuste demo* v aplikaci, popř
`node tools/dev-desktop.mjs --host <LAN IP>` (předstíraný počítač).

Strana pracovní plochy je `src-tauri/src/phone_link`; protokol je [dokumenty/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), volitelné
relé [dokumenty/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Jazyky

Angličtina, francouzština, španělština, brazilská portugalština, zjednodušená čínština, hindština, bengálština, ruština, indonéština a arabština. Angličané
zdroj je `i18n/app-strings.json`; `node scripts/gen-strings.mjs` píše zdroje.
