[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Une petite assistante qui vit en haut de votre écran et garde un œil sur vos agents de codage AI, sur Windows , Linux et macOS . Son application Android relie votre téléphone à votre propre réseau.**

Presse `Ctrl+Alt+N` et Tobi arrive pour montrer ce que fait Claude Code : réfléchir, lire, éditer des fichiers, exécuter des commandes. Autorisez ou refusez la demande d'un agent en un clic, déposez un dossier sur lui, discutez avec Claude, lisez votre Telegram, Gmail et autres mails sans quitter ce que vous faites.

**Pas de télémétrie, pas de compte.** Source ouverte, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="version">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | tr/min">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Étoiles">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : l&#x27;îlot en haut de l&#x27;écran avec demande d&#x27;autorisation d&#x27;un agent">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Télécharger pour Windows"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Télécharger pour Linux"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Télécharger pour macOS"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Quoi de neuf"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caractéristiques : agents, autorisations, terminal et code VS, GitHub, chat, personnage">

<details>
<summary><b>En savoir plus sur les fonctionnalités</b></summary>

### 🤖 Agents en direct

Claude Code , Codex , Cursor, Gemini CLI , Antigravity, Copilot CLI , OpenCode, Amp, Claude Desktop et plus encore. Chaque étape d'une session s'affiche dans la fenêtre : ce que l'agent lit, modifie et exécute. Une modification de fichier affiche son nom avec `+N −M`, et un clic ouvre tout le diff. De la différence, **Code** ouvre le fichier dans une fenêtre qui lui est propre : en direct, avec les numéros de ligne, les couleurs et les nouvelles lignes de l'agent marquées, et un mode Édition pour le modifier (Ctrl+S enregistre ; si l'agent a écrit le fichier entre-temps, rien n'est écrasé). Il ouvre uniquement les fichiers contenus dans le dossier de la session, jamais les secrets tels que `.env` ou des clés, et les affiche uniquement sur cet ordinateur. Lorsque la tâche est terminée, le Tobi fait un petit saut joyeux.

### ✅ Autorisations et questions

Une demande d'autorisation Claude Code est accompagnée **Autoriser / Refuser / Toujours**. `AskUserQuestion` les invites affichent leurs choix directement dans la fenêtre, jusqu'à 4 questions à la fois. La carte reste jusqu'à ce que vous répondiez ; pliez-le et revenez avec `Ctrl+Alt+A`.

### 🧑‍ Borne 💻 et code VS

`Ctrl+Alt+T` amène la fenêtre de la session au premier plan. Un bouton dans le diff ouvre le fichier modifié dans le code VS.

### 🔌 GitHub et services

PR ouverts, demandes de révision et statut CI sur GitHub, plus Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify et YouTube Music (un mini lecteur : lecture et pause, suivant, précédent, recherche et volume), chacun dans sa propre pilule colorée avec un petit Tobi. Les clés résident dans le magasin de clés du système : Windows Credential Manager, les services secrets sur Linux ( GNOME Keyring, KWallet) ou le trousseau sur macOS .

### 💬 Chat et fichiers

Discutez avec Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot ou un modèle local ( Ollama , LM Studio) avec votre propre clé. Déposez un fichier sur la fenêtre : Tobi se transforme en boîte, l'avale et répond aux questions à son sujet.

### ✈️ Telegram , mail et WhatsApp (expérimental)

Vos chats non lus dans l'île : ouvrez-en un pour lire ses derniers messages et répondre (Entrée envoie, Maj+Entrée démarre une nouvelle ligne) ; cliquez sur un message pour l'ouvrir dans une fenêtre que vous pouvez redimensionner, avec tout son texte sélectionnable, sa photo ( Telegram ) et des boutons pour copier le texte ou la photo. Telegram se connecte avec votre propre compte via votre propre identifiant API (gratuit, depuis my.telegram.org), le numéro de téléphone et le code envoyé par Telegram ; Gmail se connecte avec votre propre client Google OAuth (le navigateur ouvre la page Google), répertorie vos messages non lus, ouvre un message sous forme de texte brut et vous permet de répondre, d'écrire un nouveau message, de l'archiver ou de le supprimer dans la corbeille ; Toute autre boîte aux lettres (Yandex, Mail.ru, Yahoo, iCloud ou votre propre serveur) fonctionne sur IMAP avec un mot de passe d'application ; Le WhatsApp passe par une passerelle sur cet ordinateur. Tous sont désactivés par défaut, conservez les messages en mémoire uniquement et ne les écrivez jamais nulle part: **Paramètres → Intégrations**.

### 🫥 Se cacher en cas d'inactivité

Bien que le Tobi n'ait rien à afficher, rien ne reste en haut de l'écran. `Ctrl+Alt+N` et les demandes de vos agents le font ressortir. Éteindre **Paramètres → Masquer en cas d'inactivité** pour qu'il jette un coup d'œil lorsque le pointeur touche le bord supérieur.

### 🎭 Personnage

Tobi clignote, suit votre curseur, applaudit, s'assoupit, grogne lorsqu'on le pousse et a le vertige si vous continuez. Faites-le glisser sur le bureau ou cliquez dessus avec le bouton droit pour accéder à la garde-robe ; il s'habille également seul pour les saisons. Les 29 sons sont synthétisés dans le code.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Raccourcis clavier : ouvrir Tobi, chat, demande, terminal, pilules, son">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="États du Tobi : inactif, réfléchissant, travaillant, a besoin de vous, terminé, endormi">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="En chiffres : 9 MB, pas de télémétrie, plus de 10 agents, 12 langues, 29 sons">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Feuille de route : dernières versions, prochaines étapes et lacunes connues">

<details>
<summary><b>Installer</b></summary>

**Windows 10 ou 11.** Télécharger [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) ou [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Le programme d'installation n'est pas encore signé, donc SmartScreen vous avertit: **Plus d'infos → Courir quand même**.

**Linux (x86_64).** Télécharger [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` et exécutez-le, ou installez le `.deb` / `.rpm` de la [libérer](https://github.com/sailxx/Tobi/releases/latest). L'îlot se trouve sur le bord supérieur en tant que surface couche-coque sur les compositeurs KDE, COSMIC et wlroots, et via XWayland ou X11 sur GNOME (voir [Plateformes](#platforms)).

**macOS 11 ou version ultérieure.** Télécharger [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Silicium Apple) ou [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) et faites glisser Tobi vers Applications. L'application est signée ad hoc et **non notarié** (qui nécessite un compte développeur Apple payant), donc macOS refuse le premier lancement : faites un clic droit sur l'application et choisissez **Ouvrir**, ou courir `xattr -dr com.apple.quarantine /Applications/Tobi.app` une fois.

Puis ouvrez Tobi (`Ctrl+Alt+N`) → **Paramètres → Agents** et connectez Claude Code. Tobi sauvegarde `~/.claude/settings.json` et montre les modifications avant de les écrire. L'interface est en russe par défaut ; allumez-le **Paramètres → Langue**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Plateformes et limites connues</b></summary>

CI construit et teste Tobi sur Windows, Ubuntu et macOS pour chaque modification, et la version contient les trois. **Windows est la plate-forme sur laquelle Tobi est développée et utilisée.** Linux a été exécuté sur de vrais ordinateurs de bureau par ses utilisateurs. **La version macOS n'a jamais été exécutée sur Mac par son auteur**: il compile et ses tests passent en CI , rien de plus n'est réclamé. Veuillez ouvrir un problème pour tout ce qui semble faux.

| | Windows | Linux | macOS |
|---|---|---|---|
| Île, clic, yeux | sondage du curseur | couche-coque ( KDE , COSMIC , wlroots), XWayland sur GNOME , X11 | sondage du curseur (non testé sur un écran à encoche) |
| Crochets d'agent | canal nommé | Prise Unix dans `$XDG_RUNTIME_DIR` | Prise Unix dans `~/Library/Application Support/Tobi` |
| Secrets | Gestionnaire d'informations d'identification | Service secret | Porte-clés |
| Plateau | zone de notification | icône de la barre d'état (AppIndicator) | barre de menu |
| Saut de terminal/fenêtre (`Ctrl+Alt+T`) | Oui | KWin , X11 , minou | non : ouvre le dossier dans le code VS |
| Dictée de flux (maintenir une touche) | Oui | Portail X11 et Wayland | non : uniquement les boutons de la pilule |
| Preneur de notes | son du micro et du système | son du micro et du système | micro uniquement (pas de capture du son du système) |
| Pilule Spotify | Oui | MPRIS | Non |
| Pilule YouTube Music | oui (l'application ou un onglet du navigateur) | Non | Non |
| Liaison téléphonique, Telegram, mail, WhatsApp, chat | Oui | Oui | oui (compilé ; ne fonctionne pas sur Mac) |
| Mises à jour dans l'application | installer à partir de la carte | ouvre la page de version | ouvre la page de version |
| Signature | non signé | aucun | ad hoc, non notarié |

</details>

<details>
<summary><b>Développement</b></summary>

Tauri 2 : Rouille dedans `src-tauri/`, Taper du script dans `src/`, le relais crochet des agents dans `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Nécessite le nœud 24 et Rust. Windows : MSVC et Visual Studio Build Tools avec C++. Linux : les packages GTK /WebKit répertoriés dans `.github/workflows/ci.yml`. macOS : Outils de ligne de commande Xcode. UN `vX.Y.Z` versions de balises ; CI construit les installateurs sur les trois systèmes.

L'icône est le logo dans `assets/logo.png` (couper en `src-tauri/icons/`). Les sons et les images README sont générés ; ne les modifiez pas à la main:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi est basé sur le code de [Coucou pour Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, conservé [NOTICE.md](NOTICE.md)). Le personnage, l'icône et les sons sont les siens. Les Golos Text et JetBrains Mono dans les images README sont sous la licence de police ouverte SIL 1.1.

</details>
