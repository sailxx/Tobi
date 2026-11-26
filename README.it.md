[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Un piccolo aiutante che vive nella parte superiore dello schermo e tiene d'occhio i tuoi agenti di codifica AI, su Windows , Linux e macOS . La sua app Android collega il tuo telefono alla tua rete.**

Premere `Ctrl+Alt+N` e Tobi interviene per mostrare cosa sta facendo Claude Code: pensare, leggere, modificare file, eseguire comandi. Consenti o nega la richiesta di un agente con un clic, rilasciagli un file, chatta con Claude, leggi il tuo Telegram, Gmail e altra posta senza abbandonare ciò che stai facendo.

**Nessuna telemetria, nessun account.** Sorgente aperta, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="versione">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | giri/min">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Stelle">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi: l&#x27;isola nella parte superiore dello schermo con la richiesta di autorizzazione di un agente">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Scarica per Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Scarica per Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Scarica per macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Cosa c&#x27;è di nuovo"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caratteristiche: agenti, permessi, terminale e codice VS, GitHub, chat, personaggio">

<details>
<summary><b>Maggiori informazioni sulle funzionalità</b></summary>

### 🤖 Agenti vivi

Claude Code, Codex, Cursore, Gemini CLI, Antigravity, Copilot CLI, OpenCode, Amp, Claude Desktop e altro ancora. Ogni passaggio di una sessione mostra nella finestra: ciò che l'agente legge, modifica ed esegue. Una modifica del file mostra il suo nome con `+N −M`, e un clic apre l'intero diff. Dal diff, **Codice** apre il file in una propria finestra: live, con numeri di riga, colori e le nuove righe dell'agente contrassegnate, e una modalità Modifica per modificarlo (Ctrl+S salva; se nel frattempo l'agente ha scritto il file, nulla viene sovrascritto). Apre solo i file all'interno della cartella della sessione, mai segreti come `.env` o tasti e li mostra solo su questo computer. Una volta terminato il compito, Tobi fa un piccolo salto felice.

### ✅ Autorizzazioni e domande

Viene fornita una richiesta di autorizzazione Claude Code **Consenti / Nega / Sempre**. `AskUserQuestion` i suggerimenti mostrano le loro scelte direttamente nella finestra, fino a 4 domande contemporaneamente. La carta rimane finché non rispondi; piegalo e torna con `Ctrl+Alt+A`.

### 🧑‍ Terminale 💻 e codice VS

`Ctrl+Alt+T` porta in primo piano la finestra della sessione. Un pulsante nel differenziale apre il file modificato nel codice VS.

### 🔌 GitHub e servizi

PR aperti, richieste di revisione e stato CI su GitHub, oltre a Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify e YouTube Music (un mini player: riproduci e metti in pausa, successivo, precedente, ricerca e volume), ciascuno nella propria pillola colorata con un piccolo Tobi. Le chiavi risiedono nell'archivio chiavi del sistema: Windows Credential Manager, Secret Service su Linux (GNOME Keyring, KWallet) o Portachiavi su macOS.

### 💬 Chat e file

Chatta con Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot o un modello locale (Ollama, LM Studio) con la tua chiave. Rilascia un file sulla finestra: Tobi si trasforma in una scatola, lo ingoia e risponde a domande a riguardo.

### ✈️ Telegram , posta e WhatsApp (sperimentale)

Le tue chat non lette nell'isola: aprine una per leggere i suoi ultimi messaggi e rispondere (Invio invia, Maiusc+Invio inizia una nuova riga); fai clic su un messaggio per aprirlo in una finestra che puoi ridimensionare, con tutto il testo selezionabile, la sua foto ( Telegram ) e i pulsanti per copiare il testo o la foto. Telegram accede con il proprio account tramite il proprio ID API (gratuito, da my.telegram.org), il numero di telefono e il codice Telegram invia; Gmail accede con il tuo client Google OAuth (il browser apre la pagina di Google), elenca la posta non letta, apre un messaggio come testo normale e ti consente di rispondere, scrivere un nuovo messaggio, archiviare o eliminare nel cestino; Qualsiasi altra casella di posta (Yandex, Mail.ru, Yahoo, iCloud o il tuo server) funziona su IMAP con una password dell'app; WhatsApp passa attraverso un gateway su questo computer. Sono tutti disattivati ​​per impostazione predefinita, mantengono i messaggi solo in memoria e non li scrivono mai da nessuna parte: **Impostazioni → Integrazioni**.

### 🫥 Nasconditi quando inattivo

Sebbene Tobi non abbia nulla da mostrare, nulla rimane nella parte superiore dello schermo. `Ctrl+Alt+N` e le richieste dei tuoi agenti lo fanno uscire. Spegnere **Impostazioni → Nascondi quando inattivo** per farlo sbirciare quando il puntatore tocca il bordo superiore.

### 🎭 Carattere

Tobi lampeggia, segue il cursore, esulta, si addormenta, borbotta quando viene colpito e ha le vertigini se continui. Trascinalo sul desktop o fai clic con il pulsante destro del mouse per accedere all'armadio; si veste anche da solo per le stagioni. Tutti i 29 suoni sono sintetizzati in codice.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Scorciatoie da tastiera: apri Tobi, chat, richiesta, terminale, pillole, suono">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Stati di Tobi: inattivo, pensante, lavorativo, ha bisogno di te, fatto, addormentato">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="In numeri: 9 MB, nessuna telemetria, più di 10 agenti, 12 lingue, 29 suoni">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Roadmap: ultime versioni, cosa verrà dopo e le lacune conosciute">

<details>
<summary><b>Installare</b></summary>

**Windows 10 o 11.** Scaricamento [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) O [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Il programma di installazione non è ancora firmato, quindi SmartScreen ti avvisa: **Maggiori informazioni → Corri comunque**.

**Linux (x86_64).** Scaricamento [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` ed eseguilo o installa il file `.deb` / `.rpm` dal [pubblicazione](https://github.com/sailxx/Tobi/releases/latest). L'isola si trova sul bordo superiore come superficie a strati sui compositori KDE, COSMIC e wlroots, e attraverso XWayland o X11 su GNOME (vedi [Piattaforme](#platforms)).

**macOS 11 o successivo.** Scaricamento [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Silicio di mela) o [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) e trascina Tobi su Applicazioni. L'app è firmata ad hoc e **non autenticato** (che necessita di un account Apple Developer a pagamento), quindi macOS rifiuta il primo avvio: fare clic con il tasto destro sull'app e scegliere **Aprire**, o correre `xattr -dr com.apple.quarantine /Applications/Tobi.app` una volta.

Quindi apri Tobi (`Ctrl+Alt+N`) → **Impostazioni → Agenti** e collegare Claude Code . Tobi esegue il backup `~/.claude/settings.json` e mostra le modifiche prima di scriverle. L'interfaccia è in russo per impostazione predefinita; accenderlo **Impostazioni → Lingua**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Piattaforme e limiti conosciuti</b></summary>

CI costruisce e testa Tobi su Windows, Ubuntu e macOS per ogni modifica e la versione li porta tutti e tre. **Windows è la piattaforma su cui è sviluppata e utilizzata Tobi.** Linux è stato eseguito su desktop reali dai suoi utenti. **La build macOS non è mai stata eseguita su un Mac dal suo autore**: si compila e i suoi test passano in CI, non si afferma altro. Per favore apri un problema per tutto ciò che sembra sbagliato.

| | Windows | Linux | macOS |
|---|---|---|---|
| Isola, click-through, occhi | sondaggio del cursore | layer-shell (KDE, COSMIC, wlroots), XWayland su GNOME, X11 | sondaggio del cursore (non testato su un display notch) |
| Ganci dell'agente | pipa denominata | Presa Unix inserita `$XDG_RUNTIME_DIR` | Presa Unix inserita `~/Library/Application Support/Tobi` |
| Segreti | Gestore credenziali | Servizi segreti | Portachiavi |
| Vassoio | area di notifica | icona nella barra delle applicazioni (AppIndicator) | barra dei menu |
| Salto terminale/finestra (`Ctrl+Alt+T`) | SÌ | KWin, X11, gattino | no: apre la cartella in VS Code |
| Dettatura del flusso (tieni premuto un tasto) | SÌ | Portale X11 e Wayland | no: solo i bottoni della pillola |
| Notetaker | microfono e suono del sistema | microfono e suono del sistema | solo microfono (nessuna acquisizione del suono del sistema) |
| Pillola Spotify | SÌ | MPRIS | NO |
| Pillola YouTube Music | sì (l'app o una scheda del browser) | NO | NO |
| Collegamento telefonico, Telegram, posta, WhatsApp, chat | SÌ | SÌ | sì (compilato; non eseguito su un Mac) |
| Aggiornamenti in-app | installare dalla scheda | apre la pagina di rilascio | apre la pagina di rilascio |
| Firma | non firmato | nessuno | ad hoc, non autenticato |

</details>

<details>
<summary><b>Sviluppo</b></summary>

Tauri 2: Arrugginisce `src-tauri/`, TypeScript dentro `src/`, il rilancio degli agenti si attiva `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Ha bisogno di Nodo 24 e Rust. Windows: MSVC e Visual Studio creano strumenti con C++. Linux: i pacchetti GTK /WebKit elencati in `.github/workflows/ci.yml`. macOS: strumenti da riga di comando Xcode. UN `vX.Y.Z` rilasci di tag; CI crea i programmi di installazione su tutti e tre i sistemi.

L'icona è il logo in `assets/logo.png` (tagliare in `src-tauri/icons/`). Vengono generati i suoni e le immagini README; non modificarli a mano:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi si basa sul codice di [Coucou per Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, conservato [NOTICE.md](NOTICE.md)). Il personaggio, l'icona e i suoni sono suoi. Golos Text e JetBrains Mono nelle immagini README sono coperti dalla licenza SIL Open Font 1.1.

</details>
