[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi pour Android

Le côté téléphone de [Tobi](https://github.com/sailxx/Tobi): vos agents de codage comme Tobi sur votre téléphone. Approuver ou refuser leur
demandes d'autorisation (Autoriser nécessite votre empreinte digitale ou le verrouillage de l'écran), répondez à leurs questions, discutez via le AI de votre ordinateur
fournisseurs et conservez dix widgets sur l’écran d’accueil. Sombre par défaut avec le bleu du Tobi ; la lumière et les couleurs du téléphone sont présentes
Paramètres &gt; Affichage. Gratuit : pas de publicité, pas de facturation, pas d'analyse, pas de compte.

Basé sur [Coucou pour Android](https://github.com/Louis-CFM/coucou/tree/main/android) par Rhytam Biswas ( MIT ), qui fait partie de
Coucou de Louis Raillé. Le personnage, le nom, l'icône et les sons du Tobi appartiennent au Tobi ; Les Coucou ne sont pas utilisés ici.

## Installer

1. Télécharger `Tobi-Android-<version>.apk` de la [Sorties](https://github.com/sailxx/Tobi/releases) page ( Android 11 ou version ultérieure).
2. Sur l'ordinateur, Tobi 0.2.0 ou version ultérieure : Paramètres &gt; Téléphone Android &gt; allumer *Lien téléphonique*, alors *Afficher le code d'association*.
3. Scannez-le avec l'application (ou collez le `tobi://pair` lien). Téléphone et ordinateur sur le même Wi-Fi ; loin de chez vous via votre propre relais (en option).

## Widgets

Dix parmi lesquels choisir sur l'écran d'accueil, le tout sur une seule carte sombre avec une lueur de la couleur de l'État : Résumé des agents, Tobi en un coup d'œil,
Tous vos agents, Tobi, gros, Statut sur une seule ligne, Approbations en attente, Utilisation du plan, Terminé aujourd'hui, L'humeur de Tobi et Votre équipe. Ils montrent
noms d'agents et mots d'état uniquement ; une demande est toujours décidée dans l'application, derrière votre empreinte digitale.

## Construire et tester

JDK 17 ou 21 et le Android SDK (plateforme 35). De ce dossier:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` signe avec `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (et `TOBI_KEY_PASSWORD`);
sans eux, la version APK n'est pas signée. Les clés ne sont jamais dans le référentiel. Sans ordinateur: *Essayez la démo* dans l'application, ou
`node tools/dev-desktop.mjs --host <LAN IP>` (un faux ordinateur).

Le côté bureau est `src-tauri/src/phone_link`; le protocole est [documents/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), l'optionnel
relais [documents/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Langues

Anglais, français, espagnol, portugais brésilien, chinois simplifié, hindi, bengali, russe, indonésien et arabe. Les Anglais
la source est `i18n/app-strings.json`; `node scripts/gen-strings.mjs` écrit les ressources.
