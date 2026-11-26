[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Mały pomocnik, który mieszka na górze ekranu i pilnuje agentów kodujących AI na Windows, Linux i macOS. Jego aplikacja Android łączy Twój telefon z Twoją własną siecią.**

Naciskać `Ctrl+Alt+N` i Tobi wpada, aby pokazać, co robi Claude Code: myśli, czyta, edytuje pliki, uruchamia polecenia. Zezwól lub odrzuć prośbę agenta jednym kliknięciem, prześlij mu plik, porozmawiaj z Claudem, czytaj pocztę Telegram, Gmaila i inną pocztę, nie zostawiając tego, co robisz.

**Żadnej telemetrii, żadnego konta.** Otwarte źródło, Apache 2.0.

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="wersja">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | obr./min">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Gwiazdy">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : wyspa u góry ekranu z prośbą o pozwolenie agenta">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Pobierz dla Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Pobierz dla Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Pobierz dla macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Co nowego"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Funkcje: agenci, uprawnienia, terminal i kod VS, GitHub, czat, postać">

<details>
<summary><b>Więcej o funkcjach</b></summary>

### 🤖 Agenci na żywo

Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Copilot CLI, OpenCode, Amp, Claude Desktop i więcej. Każdy krok sesji pokazuje w oknie: co agent czyta, edytuje i uruchamia. Edycja pliku pokazuje jego nazwę za pomocą `+N −M`, i kliknięcie otwiera całą różnicę. Z różnicy, **Kod** otwiera plik w osobnym oknie: na żywo, z zaznaczonymi numerami linii, kolorami i nowymi liniami agenta oraz trybem edycji umożliwiającym jego zmianę (Ctrl+S zapisuje; jeśli w międzyczasie agent napisał plik, nic nie jest nadpisywane). Otwiera tylko pliki znajdujące się w folderze sesji, nigdy sekrety takie jak `.env` lub klucze i pokazuje je tylko na tym komputerze. Kiedy zadanie zostanie wykonane, Tobi wykonuje mały, szczęśliwy skok.

### ✅ Uprawnienia i pytania

Dołączona jest prośba o pozwolenie na Claude Code **Zezwalaj / Odmawiaj / Zawsze**. `AskUserQuestion` podpowiedzi pokazują wybory bezpośrednio w oknie, maksymalnie 4 pytania na raz. Karta pozostaje do momentu udzielenia odpowiedzi; złóż go i wróć z `Ctrl+Alt+A`.

### 🧑‍ Terminal 💻 i kod VS

`Ctrl+Alt+T` przenosi okno sesji na przód. Jeden przycisk w dyferencjale otwiera edytowany plik w kodzie VS.

### 🔌 GitHub i usługi

Otwórz PR, prośby o sprawdzenie i status CI na GitHub, a także Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify i YouTube Music (miniodtwarzacz: odtwarzanie i pauza, następny, poprzedni, wyszukiwanie i głośność), każdy w swojej własnej kolorowej pigułce z małym Tobi. Klucze znajdują się w systemowym magazynie kluczy: Menedżer poświadczeń Windows, Secret Service na Linux (GNOME Keyring, KWallet) lub Keychain na macOS.

### 💬 Czat i pliki

Czatuj z Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot lub lokalnym modelem (Ollama, LM Studio) za pomocą własnego klucza. Upuść plik na oknie: Tobi zamienia się w pudełko, połyka je i odpowiada na pytania na jego temat.

### ✈️ Telegram, poczta i WhatsApp (eksperymentalne)

Twoje nieprzeczytane czaty na wyspie: otwórz jeden, aby przeczytać ostatnie wiadomości i odpowiedzieć (Enter wysyła, Shift+Enter rozpoczyna nową linię); kliknij wiadomość, aby otworzyć ją w oknie, którego rozmiar możesz zmienić, z możliwością zaznaczenia całego tekstu, zdjęcia ( Telegram ) i przycisków umożliwiających skopiowanie tekstu lub zdjęcia. Telegram loguje się na własne konto za pomocą własnego identyfikatora API (bezpłatnego, z my.telegram.org), numeru telefonu i kodu wysyłanego przez Telegram; Gmail loguje się za pomocą własnego klienta Google OAuth (przeglądarka otwiera stronę Google), wyświetla listę nieprzeczytanych wiadomości, otwiera wiadomość jako zwykły tekst i pozwala odpowiedzieć, napisać nową wiadomość, zarchiwizować lub usunąć do kosza; Każda inna skrzynka pocztowa (Yandex, Mail.ru, Yahoo, iCloud lub Twój własny serwer) działa na IMAP z hasłem aplikacji; WhatsApp przechodzi przez bramę na tym komputerze. Wszystkie są domyślnie wyłączone. Wiadomości przechowuj tylko w pamięci i nigdy ich nigdzie nie zapisuj: **Ustawienia → Integracje**.

### 🫥 Ukryj, gdy jesteś bezczynny

Chociaż Tobi nie ma nic do pokazania, nic nie pozostaje na górze ekranu. `Ctrl+Alt+N` a prośby twoich agentów go wyprowadzają. Wyłączyć coś **Ustawienia → Ukryj w stanie bezczynności** aby wyjrzał, gdy wskaźnik dotknie górnej krawędzi.

### 🎭 Charakter

Tobi mruga, podąża za kursorem, wiwatuje, zasypia, narzeka, gdy szturcha, i dostaje zawrotów głowy, jeśli idziesz dalej. Przeciągnij go na pulpit lub kliknij prawym przyciskiem myszy, aby wyświetlić szafę; sam też ubiera się stosownie do pory roku. Wszystkie 29 dźwięków jest syntetyzowanych w kodzie.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Skróty klawiaturowe: otwórz Tobi, czat, żądanie, terminal, pigułki, dźwięk">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Stany Tobi: bezczynność, myślenie, praca, potrzebuje cię, zrobione, śpi">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="W liczbach: 9 MB, brak telemetrii, ponad 10 agentów, 12 języków, 29 dźwięków">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Plan działania: najnowsze wydania, co będzie dalej i znane luki">

<details>
<summary><b>Zainstalować</b></summary>

**Windows 10 lub 11.** Pobierać [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) Lub [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Instalator nie jest jeszcze podpisany, więc SmartScreen wyświetli ostrzeżenie: **Więcej informacji → Uruchom mimo to**.

**Linux (x86_64).** Pobierać [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` i uruchom go lub zainstaluj `.deb` / `.rpm` z [uwolnienie](https://github.com/sailxx/Tobi/releases/latest). Wyspa znajduje się na górnej krawędzi jako powierzchnia warstwy-powłoki na KDE, COSMIC i kompozytorach wlroots oraz poprzez XWayland lub X11 na GNOME (patrz [Platformy](#platforms)).

**macOS 11 lub nowszy.** Pobierać [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Krzem jabłkowy) lub [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) i przeciągnij Tobi do aplikacji. Aplikacja jest podpisana ad hoc i **nie notarialnie** (która wymaga płatnego konta Apple Developer), więc macOS odmawia pierwszego uruchomienia: kliknij aplikację prawym przyciskiem myszy i wybierz **Otwarte**, lub biegnij `xattr -dr com.apple.quarantine /Applications/Tobi.app` raz.

Następnie otwórz Tobi (`Ctrl+Alt+N`) → **Ustawienia → Agenci** i podłącz Claude Code . Tobi tworzy kopię zapasową `~/.claude/settings.json` i pokazuje zmiany przed ich zapisaniem. Interfejs jest domyślnie w języku rosyjskim; włącz to **Ustawienia → Język**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Platformy i znane ograniczenia</b></summary>

CI kompiluje i testuje Tobi na Windows, Ubuntu i macOS pod kątem każdej zmiany, a wydanie zawiera wszystkie trzy. **Windows to platforma, na której opracowano i używa się Tobi.** Linux był uruchamiany przez użytkowników na prawdziwych komputerach stacjonarnych. **Kompilacja macOS nigdy nie była uruchamiana przez autora na komputerze Mac**: kompiluje się i testy przechodzą w CI, nic więcej nie jest wymagane. Otwórz problem w przypadku wszystkiego, co wygląda nieprawidłowo.

| | Windows | Linux | macOS |
|---|---|---|---|
| Wyspa, kliknięcie, oczy | ankieta kursora | warstwa-powłoka ( KDE , COSMIC , wlroots), XWayland na GNOME , X11 | odpytywanie kursora (nietestowane na wyświetlaczu z wcięciem) |
| Haki agenta | nazwana rura | Wejście na Unix `$XDG_RUNTIME_DIR` | Wejście na Unix `~/Library/Application Support/Tobi` |
| Tajniki | Menedżer poświadczeń | Wywiad | Brelok |
| Taca | obszar powiadomień | ikona w zasobniku (AppIndicator) | pasek menu |
| Skok terminala/okna (`Ctrl+Alt+T`) | Tak | KWin, X11, kotek | nie: otwiera folder w kodzie VS |
| Dyktowanie przepływu (przytrzymaj klawisz) | Tak | Portal X11 i Wayland | nie: tylko przyciski pigułki |
| Notatnik | mikrofon i dźwięk systemowy | mikrofon i dźwięk systemowy | tylko mikrofon (bez przechwytywania dźwięku systemowego) |
| Pigułka Spotify | Tak | MPRIS | NIE |
| Pigułka YouTube Music | tak (aplikacja lub zakładka przeglądarki) | NIE | NIE |
| Link telefoniczny, Telegram, poczta, WhatsApp, czat | Tak | Tak | tak (skompilowany; nie uruchamiany na komputerze Mac) |
| Aktualizacje w aplikacji | zainstaluj z karty | otwiera stronę wydania | otwiera stronę wydania |
| Podpisywanie | niepodpisany | nic | ad hoc, nie notarialnie |

</details>

<details>
<summary><b>Rozwój</b></summary>

Tauri 2: Rdza `src-tauri/`, TypeScript w `src/`, przekaźnik haka agentów `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Potrzebuje węzła 24 i Rusta. Windows: MSVC i narzędzia do tworzenia Visual Studio w języku C++. Linux: pakiety GTK /WebKit wymienione w `.github/workflows/ci.yml`. macOS: Narzędzia wiersza poleceń Xcode. A `vX.Y.Z` wydania tagów; CI buduje instalatory dla wszystkich trzech systemów.

Ikona to logo `assets/logo.png` (wtrącić się `src-tauri/icons/`). Generowane są dźwięki i obrazy README; nie edytuj ich ręcznie:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi opiera się na kodzie [Coucou dla Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Rallé, zachowany [NOTICE.md](NOTICE.md)). Postać, ikona i dźwięki są jego własne. Golos Text i JetBrains Mono na obrazach README podlegają licencji SIL Open Font License 1.1.

</details>
