[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi per Android

Il lato del telefono [Tobi](https://github.com/sailxx/Tobi): i tuoi agenti di codifica come Tobi sul tuo telefono. Approvarli o negarli
richieste di autorizzazione (Consenti è necessaria l'impronta digitale o il blocco dello schermo), rispondi alle loro domande, chatta tramite lo AI del tuo computer
provider e mantieni dieci widget nella schermata Home. Scuro per impostazione predefinita con il blu di Tobi; sono presenti la luce e i colori del telefono
Impostazioni &gt; Schermo. Gratuito: nessuna pubblicità, nessuna fatturazione, nessuna analisi, nessun account.

Basato su [Coucou per Android](https://github.com/Louis-CFM/coucou/tree/main/android) di Rhytam Biswas (MIT), che fa parte di
Coucou di Louis Raillé. Il carattere, il nome, l'icona e i suoni dello Tobi sono di proprietà dello Tobi; I Coucou non sono usati qui.

## Installare

1. Scaricamento `Tobi-Android-<version>.apk` dal [Rilasci](https://github.com/sailxx/Tobi/releases) pagina (Android 11 o successiva).
2. Sul computer, Tobi 0.2.0 o successivo: Impostazioni &gt; Telefono Android &gt; attiva *Collegamento telefonico*, Poi *Mostra il codice di abbinamento*.
3. Scansionalo con l'app (o incolla il file `tobi://pair` collegamento). Telefono e computer sullo stesso Wi-Fi; lontano da casa tramite propria staffetta (facoltativo).

## Widget

Dieci tra cui scegliere sulla schermata principale, tutto su una carta scura con un bagliore nel colore dello stato: riepilogo degli agenti, Tobi in sintesi,
Tutti i tuoi agenti, Tobi, grande, Stato su una riga, Approvazioni in attesa, Utilizzo del piano, Terminato oggi, Stato d'animo di Tobi e Il tuo team. Mostrano
solo nomi di agenti e parole di stato; una richiesta viene sempre decisa nell'app, dietro la tua impronta digitale.

## Costruisci e testa

JDK 17 o 21 e Android SDK (piattaforma 35). Da questa cartella:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` segni con `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (E `TOBI_KEY_PASSWORD`);
senza di essi la versione APK non è firmata. Le chiavi non sono mai nel repository. Senza computer: *Prova la demo* nell'app o
`node tools/dev-desktop.mjs --host <LAN IP>` (un finto computer).

Il lato desktop è `src-tauri/src/phone_link`; il protocollo è [documenti/ANDROID_LINK.md](../docs/ANDROID_LINK.md), l'opzionale
relè [documenti/RELAY_LINK.md](../docs/RELAY_LINK.md).

## Lingue

Inglese, francese, spagnolo, portoghese brasiliano, cinese semplificato, hindi, bengalese, russo, indonesiano e arabo. Gli inglesi
la fonte è `i18n/app-strings.json`; `node scripts/gen-strings.mjs` scrive le risorse.
