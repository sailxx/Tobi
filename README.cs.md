[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Malý pomocník, který žije v horní části vaší obrazovky a dohlíží na vaše kódovací agenty AI, na Windows , Linux a macOS . Jeho aplikace Android propojí váš telefon přes vaši vlastní síť.**

Stiskněte `Ctrl+Alt+N` a Tobi zapadne, aby ukázal, co Claude Code dělá: myslí, čte, upravuje soubory, spouští příkazy. Povolte nebo zamítněte požadavek agenta jedním kliknutím, pusťte na něj soubor, chatujte s Claudem, čtěte si Telegram, Gmail a další poštu, aniž byste opustili to, co právě děláte.

**Žádná telemetrie, žádný účet.** Open source, Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="verze">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | ot./min">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="hvězdy">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : ostrov v horní části obrazovky s žádostí o povolení agenta">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Stáhnout pro Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Stáhnout pro Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Stáhnout pro macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Co je nového"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Vlastnosti: agenti, oprávnění, terminál a kód VS, GitHub, chat, postava">

<details>
<summary><b>Více o funkcích</b></summary>

### 🤖 Živí agenti

Claude Code , Codex , Cursor, Gemini CLI , Antigravity, Copilot CLI , OpenCode, Amp, Claude Desktop a další. Každý krok relace ukazuje v okně: co agent čte, upravuje a spouští. Úprava souboru zobrazuje jeho název s `+N −M`, a kliknutím se otevře celý rozdíl. Z dif, **Kód** otevře soubor ve vlastním okně: živý, s označenými čísly řádků, barvami a novými řádky agenta a režimem úprav pro jeho změnu (Ctrl+S uloží; pokud agent mezitím soubor napsal, nic se nepřepíše). Otevírá pouze soubory ve složce relace, nikdy tajemství, jako je `.env` nebo klíče a zobrazí je pouze na tomto počítači. Když je úkol hotový, Tobi udělá šťastný malý skok.

### ✅ Oprávnění a otázky

Součástí je žádost o povolení Claude Code **Povolit / Zakázat / Vždy**. `AskUserQuestion` výzvy zobrazují jejich volby přímo v okně, až 4 otázky najednou. Karta zůstává, dokud neodpovíte; složte a vraťte se s `Ctrl+Alt+A`.

### 🧑‍ Terminál 💻 a kód VS

`Ctrl+Alt+T` přenese okno relace do popředí. Jedno tlačítko v diffu otevře upravený soubor v kódu VS.

### 🔌 GitHub a služby

Otevřete PR, zkontrolujte žádosti a stav CI na GitHub, plus Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify a YouTube Music (mini přehrávač: přehrávání a pauza, další, předchozí, hledání a hlasitost), každý ve své vlastní barevné pilulce s malým Tobi. Klíče jsou uloženy v systémovém úložišti klíčů: Windows Credential Manager, Secret Service na Linux (GNOME Keyring, KWallet) nebo Keychain na macOS.

### 💬 Chat a soubory

Chatujte s Claudem, OpenAI, Gemini, DeepSeek, Qwen, Moonshot nebo s místním modelem (Ollama, LM Studio) pomocí vlastního klíče. Pusťte soubor na okno: Tobi se promění v krabici, spolkne ji a odpoví na otázky o ní.

### ✈️ Telegram , pošta a WhatsApp (experimentální)

Vaše nepřečtené chaty na ostrově: otevřete jeden, přečtěte si jeho poslední zprávy a odpovězte (Enter odešle, Shift+Enter zahájí nový řádek); kliknutím na zprávu ji otevřete v okně, jehož velikost můžete změnit, přičemž lze vybrat veškerý text, fotografii ( Telegram ) a tlačítka pro kopírování textu nebo fotografie. Telegram se přihlásí svým vlastním účtem prostřednictvím svého vlastního ID API (zdarma, z my.telegram.org), telefonního čísla a kódu, který Telegram odešle; Gmail se přihlašuje pomocí vašeho vlastního klienta Google OAuth (prohlížeč otevře stránku Google), vypíše vaši nepřečtenou poštu, otevře zprávu jako prostý text a umožní vám odpovědět, napsat novou zprávu, archivovat nebo smazat do koše; Jakákoli jiná poštovní schránka (Yandex, Mail.ru, Yahoo, iCloud nebo váš vlastní server) funguje přes IMAP s heslem aplikace; WhatsApp prochází bránou na tomto počítači. Všechny jsou ve výchozím nastavení vypnuté, uchovávejte zprávy pouze v paměti a nikdy je nikam nepište: **Nastavení → Integrace**.

### 🫥 Skrýt při nečinnosti

Zatímco Tobi nemá co ukázat, nic nezůstává v horní části obrazovky. `Ctrl+Alt+N` a žádosti vašich agentů ho přivedou ven. Vypnout **Nastavení → Skrýt při nečinnosti** aby vykoukl, když se ukazatel dotkne horního okraje.

### 🎭 Charakter

Tobi bliká, sleduje váš kurzor, jásá, dřímá, bručí, když šťouchnete, a pokud budete pokračovat, dostane se mu hlava. Přetáhněte ho na plochu nebo na něj klikněte pravým tlačítkem myši pro skříň; sám se také obléká do ročních období. Všech 29 zvuků je syntetizováno v kódu.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Klávesové zkratky: otevřít Tobi , chat, žádost, terminál, pilulky, zvuk">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Stavy Tobi: nečinný, přemýšlím, pracujete, potřebuje vás, hotovo, spí">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Podle čísel: 9 MB , žádná telemetrie, 10+ agentů, 12 jazyků, 29 zvuků">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Plán: nejnovější verze, co přijde dál a známé mezery">

<details>
<summary><b>Instalovat</b></summary>

**Windows 10 nebo 11.** Stáhnout [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) nebo [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Instalační program ještě není podepsaný, takže vás SmartScreen varuje: **Další informace → Přesto spustit**.

**Linux (x86_64).** Stáhnout [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` a spusťte jej nebo nainstalujte `.deb` / `.rpm` z [uvolnění](https://github.com/sailxx/Tobi/releases/latest). Ostrůvek sedí na horním okraji jako povrch vrstva-shell u KDE, COSMIC a wlroots sazátorů a přes XWayland nebo X11 u GNOME (viz [Platformy](#platforms)).

**macOS 11 nebo novější.** Stáhnout [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Apple křemík) popř [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) a přetáhněte Tobi do Aplikace. Aplikace je podepsána ad-hoc a **notářsky ověřeno** (která potřebuje placený účet Apple Developer), takže macOS odmítne první spuštění: klikněte pravým tlačítkem na aplikaci a vyberte **OTEVŘENO**, nebo běžet `xattr -dr com.apple.quarantine /Applications/Tobi.app` jednou.

Poté otevřete Tobi (`Ctrl+Alt+N`) → **Nastavení → Agenti** a připojte Claude Code . Tobi zálohuje `~/.claude/settings.json` a zobrazí změny před jejich zapsáním. Rozhraní je standardně v ruštině; zapněte to **Nastavení → Jazyk**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Platformy a známé limity</b></summary>

CI staví a testuje Tobi na Windows, Ubuntu a macOS pro každou změnu a vydání nese všechny tři. **Windows je platforma, na které je Tobi vyvinuta a používána.** Linux byl svými uživateli spuštěn na skutečných desktopech. **Sestavení macOS jeho autor nikdy nespustil na Macu**: zkompiluje se a jeho testy projdou v CI, nic víc se netvrdí. Otevřete problém pro cokoli, co vypadá špatně.

| | Windows | Linux | macOS |
|---|---|---|---|
| Ostrov, proklik, oči | průzkum kurzoru | vrstva-shell (KDE, COSMIC, wlroots), XWayland na GNOME, X11 | průzkum kurzoru (netestováno na notch displeji) |
| Agent háčky | pojmenované potrubí | Unix socket in `$XDG_RUNTIME_DIR` | Unix socket in `~/Library/Application Support/Tobi` |
| Tajemství | Správce pověření | tajná služba | Klíčenka |
| Zásobník | oznamovací oblast | ikona na hlavním panelu (AppIndicator) | menu |
| Terminál / skok okna (`Ctrl+Alt+T`) | Ano | KWin , X11 , kočička | ne: otevře složku v kódu VS |
| Diktování toku (podržte klávesu) | Ano | Portál X11 a Wayland | ne: pouze tlačítka pilulky |
| Poznámkový aparát | zvuk mikrofonu a systému | zvuk mikrofonu a systému | pouze mikrofon (žádné zachycení zvuku systému) |
| Pilulka Spotify | Ano | MPRIS | žádný |
| Pilulka YouTube Music | ano (aplikace nebo karta prohlížeče) | žádný | žádný |
| Telefonní odkaz, Telegram , mail, WhatsApp , chat | Ano | Ano | ano (zkompilováno; neběží na Macu) |
| Aktualizace v aplikaci | nainstalovat z karty | otevře stránku vydání | otevře stránku vydání |
| Podepisování | nepodepsaný | žádný | ad-hoc, notářsky ověřeno |

</details>

<details>
<summary><b>Rozvoj</b></summary>

Tauri 2: Rez dovnitř `src-tauri/`, TypeScript v `src/`, hákové relé agentů `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Potřebuje Node 24 a Rust. Windows: MSVC a Visual Studio Build Tools s C++. Linux: balíčky GTK /WebKit uvedené v `.github/workflows/ci.yml`. macOS : Nástroje příkazového řádku Xcode. A `vX.Y.Z` uvolnění štítků; CI staví instalační programy na všech třech systémech.

Ikona je logo in `assets/logo.png` (nakrájet do `src-tauri/icons/`). Jsou generovány zvuky a obrázky README; neupravujte je ručně:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi je založen na kódu [Coucou pro Windows](https://github.com/louis-cfm/coucou) (MIT, © Louis Raillé, ponecháno v [NOTICE.md](NOTICE.md)). Postava, ikona a zvuky jsou jeho vlastní. Golos Text a JetBrains Mono na obrázcích README jsou pod licencí SIL Open Font License 1.1.

</details>
