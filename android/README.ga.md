[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · **Gaeilge** · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi le haghaidh Android

Taobh an fón [Tobi](https://github.com/sailxx/Tobi): do ghníomhairí códaithe mar Tobi ar do ghuthán. A cheadú nó a dhiúltú
iarratais ar chead (Ní mór do mhéarloirg nó glas scáileáin a cheadú), freagair a gcuid ceisteanna, déan comhrá trí AI do ríomhaire
soláthraithe, agus coinnigh deich ngiuirléidí Baile-scáileáin. Dorcha de réir réamhshocraithe le gorm Tobi; solas agus dathanna an ghutháin féin isteach
Socruithe &gt; Taispeáin. Saor in aisce: gan aon fhógraí, gan aon bhilleáil, gan aon anailísíocht, gan chuntas.

Bunaithe ar [Coucou le haghaidh Android](https://github.com/Louis-CFM/coucou/tree/main/android) le Rhytam Biswas ( MIT ), atá mar chuid de
Coucou le Louis Raillé. Is iad Tobi carachtar, ainm, deilbhín agus fuaimeanna Tobi féin; Ní úsáidtear Coucou anseo.

## Suiteáil

1. Íosluchtaigh `Tobi-Android-<version>.apk` ó na [Scaoileadh](https://github.com/sailxx/Tobi/releases) leathanach (Android 11 nó níos déanaí).
2. Ar an ríomhaire, Tobi 0.2.0 nó níos déanaí: Socruithe &gt; Android fón &gt; cas ar *Nasc fón*, ansin *Taispeáin cód péireála*.
3. Scan é leis an aip (nó greamaigh an `tobi://pair` nasc). Fón agus ríomhaire ar an Wi-Fi céanna; as baile trí do chuid sealaíochta féin (roghnach).

## Giuirléidí

Deich gcinn le roghnú as ar an scáileán baile, iad ar fad ar chárta dorcha amháin le glow i ndath an stáit: Achoimre na ngníomhairí, Sracfhéachaint ar Tobi,
Do ghníomhairí go léir, Tobi , mór, Stádas aon líne, Ceaduithe ag fanacht, Úsáid plean, Críochnaithe inniu, giúmar Tobi agus d'fhoireann. Léiríonn siad
ainmneacha gníomhairí agus luaigh focail amháin; Socraítear iarratas i gcónaí san aip, taobh thiar de do mhéarloirg.

## Tógáil agus tástáil

JDK 17 nó 21 agus an Android SDK (ardán 35). Ón bhfillteán seo:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` comharthaí le `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (agus `TOBI_KEY_PASSWORD`);
gan iad níl an scaoileadh APK gan síniú. Ní bhíonn eochracha sa stór riamh. Gan ríomhaire: *Bain triail as an taispeántas* san aip, nó
`node tools/dev-desktop.mjs --host <LAN IP>` (ríomhaire ligean).

Tá an taobh deisce `src-tauri/src/phone_link`; tá an prótacal [doiciméid/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), an roghnach
sealaíochta [doiciméid/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Teangacha

Béarla, Fraincis, Spáinnis, Portaingéilis Brasaíle, Sínis Simplithe, Hiondúis, Beangáilis, Rúisis, Indinéisis agus Araibis. Na Sasanaigh
tá foinse `i18n/app-strings.json`; `node scripts/gen-strings.mjs` scríobhann na hacmhainní.
