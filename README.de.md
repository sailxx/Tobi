[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Ein kleiner Helfer, der oben auf Ihrem Bildschirm wohnt und ein Auge auf Ihre AI-Codierungsagenten, auf Windows, Linux und macOS hat. Seine Android-App verbindet Ihr Telefon über Ihr eigenes Netzwerk.**

Drücken `Ctrl+Alt+N` und Tobi kommt vorbei, um zu zeigen, was Claude Code tut: denken, lesen, Dateien bearbeiten, Befehle ausführen. Erlauben oder lehnen Sie die Anfrage eines Agenten mit einem Klick ab, legen Sie eine Datei auf ihm ab, chatten Sie mit Claude, lesen Sie Ihre Telegram-, Gmail- und andere E-Mails, ohne Ihre Arbeit zu verlassen.

**Keine Telemetrie, kein Konto.** Open Source, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="Version">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | U/min">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Sterne">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi: Die Insel oben auf dem Bildschirm mit der Erlaubnisanfrage eines Agenten">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Herunterladen für Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Herunterladen für Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Herunterladen für macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Was ist neu"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Features: Agenten, Berechtigungen, Terminal und VS-Code, GitHub, Chat, Charakter">

<details>
<summary><b>Mehr zu den Funktionen</b></summary>

### 🤖 Live-Agenten

Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Copilot CLI, OpenCode, Amp, Claude Desktop und mehr. Jeder Schritt einer Sitzung zeigt im Fenster: was der Agent liest, bearbeitet und ausführt. Eine Dateibearbeitung zeigt ihren Namen mit an `+N −M`, und ein Klick öffnet das ganze Diff. Aus dem Diff, **Code** öffnet die Datei in einem eigenen Fenster: live, mit markierten Zeilennummern, Farben und den neuen Zeilen des Agenten sowie einem Bearbeitungsmodus zum Ändern (Strg+S speichert; wenn der Agent die Datei inzwischen geschrieben hat, wird nichts überschrieben). Es werden nur Dateien im Sitzungsordner geöffnet, niemals Geheimnisse wie z `.env` oder Tasten und zeigt sie nur auf diesem Computer an. Wenn die Aufgabe erledigt ist, macht Tobi einen fröhlichen kleinen Sprung.

### ✅ Berechtigungen und Fragen

Eine Claude Code-Berechtigungsanfrage ist im Lieferumfang enthalten **Zulassen/Verweigern/Immer**. `AskUserQuestion` Eingabeaufforderungen zeigen ihre Auswahl direkt im Fenster an, bis zu 4 Fragen gleichzeitig. Die Karte bleibt, bis Sie antworten; Falten Sie es und kommen Sie mit zurück `Ctrl+Alt+A`.

### 🧑‍ 💻-Terminal und VS-Code

`Ctrl+Alt+T` bringt das Sitzungsfenster in den Vordergrund. Eine Schaltfläche im Diff öffnet die bearbeitete Datei im VS-Code.

### 🔌 GitHub und Dienstleistungen

Offene PRs, Bewertungsanfragen und CI-Status auf GitHub sowie Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify und YouTube Music (ein Mini-Player: Wiedergabe und Pause, Weiter, Zurück, Suchen und Lautstärke), jeweils in einer eigenen farbigen Pille mit einem kleinen Tobi. Schlüssel befinden sich im System-Keystore: Windows Credential Manager, der Secret Service auf Linux (GNOME Keyring, KWallet) oder der Schlüsselbund auf macOS.

### 💬 Chat und Dateien

Chatten Sie mit Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot oder einem lokalen Modell (Ollama, LM Studio) mit Ihrem eigenen Schlüssel. Legen Sie eine Datei auf das Fenster: Tobi verwandelt sich in eine Kiste, schluckt sie und beantwortet Fragen dazu.

### ✈️ Telegram, Post und WhatsApp (experimentell)

Ihre ungelesenen Chats auf der Insel: Öffnen Sie einen, um die letzten Nachrichten zu lesen und zu antworten (Eingabetaste sendet, Umschalt+Eingabetaste beginnt eine neue Zeile); Klicken Sie auf eine Nachricht, um sie in einem Fenster zu öffnen, dessen Größe Sie ändern können. Der gesamte Text ist auswählbar, das Foto (Telegram) und Schaltflächen zum Kopieren des Textes oder des Fotos. Telegram meldet sich mit Ihrem eigenen Konto über Ihre eigene API-ID (kostenlos, von my.telegram.org), die Telefonnummer und den von Telegram gesendeten Code an; Gmail meldet sich mit Ihrem eigenen Google OAuth-Client an (der Browser öffnet die Google-Seite), listet Ihre ungelesenen E-Mails auf, öffnet eine Nachricht als Nur-Text und ermöglicht Ihnen, zu antworten, eine neue Nachricht zu schreiben, zu archivieren oder in den Papierkorb zu löschen; Jedes andere Postfach (Yandex, Mail.ru, Yahoo, iCloud oder Ihr eigener Server) funktioniert über IMAP mit einem App-Passwort; WhatsApp durchläuft ein Gateway auf diesem Computer. Alle sind standardmäßig deaktiviert, Nachrichten werden nur im Speicher gespeichert und niemals irgendwohin geschrieben: **Einstellungen → Integrationen**.

### 🫥 Bei Inaktivität ausblenden

Während Tobi nichts zu zeigen hat, bleibt nichts am oberen Bildschirmrand. `Ctrl+Alt+N` und die Anfragen Ihrer Agenten bringen ihn heraus. Ausschalten **Einstellungen → Im Ruhezustand ausblenden** damit er herausschaut, wenn der Zeiger die Oberkante berührt.

### 🎭 Charakter

Tobi blinkt, folgt Ihrem Cursor, jubelt, döst ein, grummelt, wenn er angestupst wird, und ihm wird schwindelig, wenn Sie weitermachen. Ziehen Sie ihn auf den Desktop oder klicken Sie mit der rechten Maustaste auf ihn, um den Kleiderschrank anzuzeigen. Er kleidet sich auch selbst für die Jahreszeiten. Alle 29 Sounds sind im Code synthetisiert.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Tastaturkürzel: Tobi öffnen, Chat, Anfrage, Terminal, Pillen, Ton">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Die Zustände von Tobi lauten: untätig, denkend, arbeitend, braucht dich, erledigt, schlafend">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="In Zahlen ausgedrückt: 9 MB, keine Telemetrie, 10+ Agenten, 12 Sprachen, 29 Sounds">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Roadmap: neueste Veröffentlichungen, was als nächstes kommt und die bekannten Lücken">

<details>
<summary><b>Installieren</b></summary>

**Windows 10 oder 11.** Herunterladen [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) oder [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Das Installationsprogramm ist noch nicht signiert, daher warnt SmartScreen Sie: **Weitere Informationen → Trotzdem ausführen**.

**Linux (x86_64).** Herunterladen [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` es und führen Sie es aus oder installieren Sie es `.deb` / `.rpm` aus dem [freigeben](https://github.com/sailxx/Tobi/releases/latest). Die Insel sitzt am oberen Rand als Layer-Shell-Oberfläche bei KDE-, COSMIC- und wlroots-Compositors und durch XWayland oder X11 bei GNOME (siehe [Plattformen](#platforms)).

**macOS 11 oder höher.** Herunterladen [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Apfelsilikon) oder [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) und ziehen Sie Tobi zu „Anwendungen“. Die App ist Ad-hoc-signiert und **nicht notariell beglaubigt** (das ein kostenpflichtiges Apple Developer-Konto erfordert), daher lehnt macOS den ersten Start ab: Klicken Sie mit der rechten Maustaste auf die App und wählen Sie **Offen**, oder laufen `xattr -dr com.apple.quarantine /Applications/Tobi.app` einmal.

Öffnen Sie dann Tobi (`Ctrl+Alt+N`) → **Einstellungen → Agenten** und Claude Code anschließen. Tobi führt ein Backup durch `~/.claude/settings.json` und zeigt die Änderungen an, bevor sie geschrieben werden. Die Benutzeroberfläche ist standardmäßig auf Russisch; schalten Sie es ein **Einstellungen → Sprache**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Plattformen und bekannte Grenzen</b></summary>

CI erstellt und testet Tobi auf Windows, Ubuntu und macOS für jede Änderung, und die Veröffentlichung enthält alle drei. **Windows ist die Plattform, auf der Tobi entwickelt und verwendet wird.** Linux wurde von seinen Benutzern auf echten Desktops ausgeführt. **Der macOS-Build wurde von seinem Autor noch nie auf einem Mac ausgeführt**: Es wird kompiliert und seine Tests werden in CI bestanden, mehr wird nicht behauptet. Bitte öffnen Sie ein Problem für alles, was falsch aussieht.

| | Windows | Linux | macOS |
|---|---|---|---|
| Insel, Click-through, Augen | Cursor-Umfrage | Layer-Shell ( KDE , COSMIC , wlroots), XWayland auf GNOME , X11 | Cursor-Umfrage (ungetestet auf einem Notch-Display) |
| Agentenhaken | benannte Pfeife | Unix-Socket rein `$XDG_RUNTIME_DIR` | Unix-Socket rein `~/Library/Application Support/Tobi` |
| Geheimnisse | Anmeldeinformationsmanager | Geheimdienst | Schlüsselanhänger |
| Tablett | Benachrichtigungsbereich | Taskleistensymbol (AppIndicator) | Menüleiste |
| Terminal-/Fenstersprung (`Ctrl+Alt+T`) | Ja | KWin, X11, Kätzchen | Nein: Öffnet den Ordner im VS-Code |
| Fließdiktat (Taste gedrückt halten) | Ja | X11- und Wayland-Portal | Nein: nur die Knöpfe der Pille |
| Notizzettel | Mikrofon und Systemton | Mikrofon und Systemton | Nur Mikrofon (keine Systemtonaufnahme) |
| Spotify-Pille | Ja | MPRIS | NEIN |
| YouTube Music-Pille | ja (die App oder ein Browser-Tab) | NEIN | NEIN |
| Telefonverbindung, Telegram, Mail, WhatsApp, Chat | Ja | Ja | ja (kompiliert; nicht auf einem Mac lauffähig) |
| In-App-Updates | von der Karte installieren | öffnet die Release-Seite | öffnet die Release-Seite |
| Unterzeichnung | ohne Vorzeichen | keiner | Ad-hoc, nicht notariell beglaubigt |

</details>

<details>
<summary><b>Entwicklung</b></summary>

Tauri 2: Einrosten `src-tauri/`, TypeScript in `src/`, Die Hook-Relais der Agenten schalten sich ein `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Benötigt Node 24 und Rust. Windows: MSVC und Visual Studio Build Tools mit C++. Linux: die in aufgeführten GTK /WebKit-Pakete `.github/workflows/ci.yml`. macOS: Xcode-Befehlszeilentools. A `vX.Y.Z` Tag-Releases; CI erstellt die Installationsprogramme auf allen drei Systemen.

Das Symbol ist das Logo in `assets/logo.png` (einschneiden `src-tauri/icons/`). Die Töne und die README-Bilder werden erzeugt; Bearbeiten Sie sie nicht von Hand:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi basiert auf dem Code von [Coucou für Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, aufbewahrt in [NOTICE.md](NOTICE.md)). Der Charakter, das Symbol und die Sounds sind seine eigenen. Golos Text und JetBrains Mono in den README-Bildern unterliegen der SIL Open Font License 1.1.

</details>
