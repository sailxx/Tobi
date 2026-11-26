[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Un mic ajutor care locuiește în partea de sus a ecranului și ține un ochi pe agenții tăi de codare AI, pe Windows , Linux și macOS . Aplicația lui Android vă conectează telefonul prin propria rețea.**

Presa `Ctrl+Alt+N` iar Tobi apare pentru a arăta ce face Claude Code: gândește, citește, edita fișiere, rulează comenzi. Permiteți sau respingeți solicitarea unui agent cu un singur clic, aruncați un fișier pe el, discutați cu Claude, citiți-vă Telegram , Gmail și alte e-mailuri fără a părăsi ceea ce faceți.

**Fără telemetrie, fără cont.** Sursă deschisă, Apache 2.0.

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="versiune">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | rpm">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Stele">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : insula din partea de sus a ecranului cu cererea de permisiune a unui agent">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Descărcați pentru Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Descărcați pentru Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Descărcați pentru macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Ce este nou"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caracteristici: agenți, permisiuni, terminal și cod VS, GitHub, chat, caracter">

<details>
<summary><b>Mai multe despre caracteristici</b></summary>

### 🤖 Agenți vii

Claude Code , Codex , Cursor, Gemini CLI , Antigravity, Copilot CLI , OpenCode, Amp, Claude Desktop și multe altele. Fiecare pas al unei sesiuni arată în fereastră: ce citește, editează și rulează agentul. O editare de fișier își arată numele cu `+N −M`, și un clic deschide întreaga diferență. Din difer, **Cod** deschide fișierul într-o fereastră proprie: live, cu numerele de linii, culorile și noile linii ale agentului marcate și un mod Edit pentru a-l schimba (Ctrl+S salvează; dacă agentul a scris fișierul între timp, nimic nu este suprascris). Deschide doar fișierele din dosarul sesiunii, niciodată secrete precum `.env` sau chei și le arată numai pe acest computer. Când sarcina este încheiată, Tobi face un mic salt fericit.

### ✅ Permisiuni și întrebări

O cerere de permisiune Claude Code vine cu **Permite / Refuza / Întotdeauna**. `AskUserQuestion` solicitările arată alegerile lor chiar în fereastră, până la 4 întrebări simultan. Cardul rămâne până când răspunzi; pliază-l și revino cu `Ctrl+Alt+A`.

### 🧑‍ Terminalul 💻 și codul VS

`Ctrl+Alt+T` aduce fereastra sesiunii în față. Un buton din diferență deschide fișierul editat în codul VS.

### 🔌 GitHub și servicii

Deschideți PR-uri, solicitări de revizuire și statutul CI pe GitHub , plus Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify și YouTube Music (un mini player: redare și pauză, următor, anterior, căutare și volum), fiecare în pastila sa colorată cu puțin Tobi . Cheile se află în depozitul de chei de sistem: Windows Credential Manager, Serviciul Secret pe Linux (GNOME Keyring, KWallet) sau Keychain pe macOS.

### 💬 Chat și fișiere

Chat cu Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot sau un model local (Ollama, LM Studio) cu propria ta cheie. Aruncă un fișier pe fereastră: Tobi se transformă într-o cutie, îl înghite și răspunde la întrebări despre acesta.

### ✈️ Telegram , mail și WhatsApp (experimental)

Chaturile dvs. necitite de pe insulă: deschideți unul pentru a citi ultimele mesaje și a răspunde (Enter trimite, Shift+Enter începe o nouă linie); faceți clic pe un mesaj pentru a-l deschide într-o fereastră pe care o puteți redimensiona, cu tot textul selectabil, fotografia ( Telegram ) și butoanele pentru a copia textul sau fotografia. Telegram se conectează cu propriul cont prin propriul ID API (gratuit, de pe my.telegram.org), numărul de telefon și codul trimis de Telegram; Gmail se conectează cu propriul client Google OAuth (browserul deschide pagina Google), listează e-mailurile necitite, deschide un mesaj ca text simplu și vă permite să răspundeți, să scrieți un mesaj nou, să arhivați sau să ștergeți în coș; Orice altă cutie poștală (Yandex, Mail.ru, Yahoo, iCloud sau propriul server) funcționează peste IMAP cu o parolă pentru aplicație; WhatsApp trece printr-un gateway pe acest computer. Toate sunt dezactivate în mod implicit, păstrați mesajele numai în memorie și nu le scrieți niciodată nicăieri: **Setări → Integrari**.

### 🫥 Ascunde-te când este inactiv

În timp ce Tobi nu are nimic de afișat, nimic nu rămâne în partea de sus a ecranului. `Ctrl+Alt+N` iar cererile agenților tăi îl scot afară. Opriți **Setări → Ascundere când este inactiv** pentru a-l face să se uite când indicatorul atinge marginea de sus.

### 🎭 Caracter

Tobi clipește, urmărește cursorul, se urale, moțește, mormăie când este împuns și amețește dacă continui. Trageți-l pe desktop sau faceți clic dreapta pe el pentru garderobă; el se îmbracă singur pentru anotimpuri. Toate cele 29 de sunete sunt sintetizate în cod.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Comenzi rapide de la tastatură: deschideți Tobi, chat, solicitare, terminal, pastile, sunet">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Stările lui Tobi: inactiv, gândesc, lucrează, are nevoie de tine, gata, adormit">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="După numere: 9 MB, fără telemetrie, peste 10 agenți, 12 limbi, 29 de sunete">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Foaia de parcurs: ultimele lansări, ce urmează și lacunele cunoscute">

<details>
<summary><b>Instala</b></summary>

**Windows 10 sau 11.** Descărcați [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) sau [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Programul de instalare nu este încă semnat, așa că SmartScreen vă avertizează: **Mai multe informații → Rulați oricum**.

**Linux (x86_64).** Descărcați [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` și rulați-l sau instalați `.deb` / `.rpm` din [eliberare](https://github.com/sailxx/Tobi/releases/latest). Insula se află pe marginea superioară ca suprafață strat-shell pe KDE , COSMIC și compozitorii wlroots și prin XWayland sau X11 pe GNOME (vezi [Platforme](#platforms)).

**macOS 11 sau mai recent.** Descărcați [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (silicon Apple) sau [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) și trageți Tobi în Aplicații. Aplicația este semnată ad-hoc și **nelegalizat** (care are nevoie de un cont Apple Developer plătit), așa că macOS refuză prima lansare: faceți clic dreapta pe aplicație și alegeți **Deschide**, sau fugi `xattr -dr com.apple.quarantine /Applications/Tobi.app` dată.

Apoi deschideți Tobi (`Ctrl+Alt+N`) → **Setări → Agenți** și conectați Claude Code. Tobi face backup `~/.claude/settings.json` și arată modificările înainte de a le scrie. Interfața este implicită în limba rusă; comutați-l **Setări → Limbă**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Platforme și limite cunoscute</b></summary>

CI construiește și testează Tobi pe Windows , Ubuntu și macOS pentru fiecare modificare, iar versiunea include toate trei. **Windows este platforma pe care este dezvoltată și utilizată Tobi.** Linux a fost rulat pe desktop-uri reale de către utilizatorii săi. **Versiunea macOS nu a fost niciodată rulată pe un Mac de către autorul său**: se compilează și testele sale trec în CI , nu se pretinde nimic mai mult. Vă rugăm să deschideți o problemă pentru orice pare greșit.

| | Windows | Linux | macOS |
|---|---|---|---|
| Insulă, click-through, ochi | sondajul cursorului | layer-shell ( KDE , COSMIC , wlroots), XWayland pe GNOME , X11 | sondaj cursor (netestat pe un afișaj cu crestătură) |
| Cârlige de agent | conductă numită | Socket Unix in `$XDG_RUNTIME_DIR` | Socket Unix in `~/Library/Application Support/Tobi` |
| Secrete | Manager de acreditări | Serviciul Secret | Breloc |
| Tavă | zona de notificare | pictograma tavă (AppIndicator) | bara de meniu |
| Salt terminal / fereastră (`Ctrl+Alt+T`) | Da | KWin , X11 , pisicuta | nu: deschide folderul în codul VS |
| Dictarea fluxului (ține apăsat o tastă) | Da | Portalul X11 și Wayland | nu: numai butoanele pilulei |
| Notă | microfon și sunet de sistem | microfon și sunet de sistem | numai microfon (fără captură de sunet de sistem) |
| pastila Spotify | Da | MPRIS | nu |
| pastila YouTube Music | da (aplicația sau o filă de browser) | nu | nu |
| Link telefonic, Telegram , e-mail, WhatsApp , chat | Da | Da | da (compilat; nu rulează pe un Mac) |
| Actualizări în aplicație | instalați de pe card | deschide pagina de lansare | deschide pagina de lansare |
| Semnare | nesemnat | nici unul | ad-hoc, nelegalizat |

</details>

<details>
<summary><b>Dezvoltare</b></summary>

Tauri 2: Ruginește `src-tauri/`, TypeScript în `src/`, ștafeta cârligului agenților în `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Are nevoie de Nod 24 și Rust. Windows : MSVC și Visual Studio Build Tools cu C++. Linux : pachetele GTK /WebKit listate în `.github/workflows/ci.yml`. macOS : instrumente de linie de comandă Xcode. O `vX.Y.Z` lansări de etichete; CI construiește instalatorii pe toate cele trei sisteme.

Pictograma este logo-ul în `assets/logo.png` (tăiat în `src-tauri/icons/`). Sunetele și imaginile README sunt generate; nu le editați manual:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi se bazează pe codul de [Coucou pentru Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, păstrat [NOTICE.md](NOTICE.md)). Personajul, icoana și sunetele sunt ale lui. Golos Text și JetBrains Mono din imaginile README se află sub Licența pentru font deschis SIL 1.1.

</details>
