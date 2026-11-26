[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Українська** · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Маленький помічник, який живе у верхній частині екрана та стежить за вашими агентами кодування AI, Windows, Linux та macOS. Його програма Android з’єднує ваш телефон через вашу власну мережу.**

Прес `Ctrl+Alt+N` і Tobi заходить, щоб показати, що робить Claude Code: думає, читає, редагує файли, виконує команди. Дозвольте або відхиліть запит агента одним клацанням миші, скиньте на нього файл, спілкуйтеся з Клодом, читайте свою пошту Telegram, Gmail та іншу пошту, не відриваючись від того, що ви робите.

**Немає телеметрії, немає облікового запису.** Відкритий код, Apache 2.0.

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="версія">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | деб | об/хв">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Зірки">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : острів у верхній частині екрана із запитом дозволу агента">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Завантажити для Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Завантажити для Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Завантажити для macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Що нового"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Особливості: агенти, дозволи, термінал і код VS, GitHub, чат, персонаж">

<details>
<summary><b>Детальніше про особливості</b></summary>

### 🤖 Живі агенти

Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Copilot CLI, OpenCode, Amp, Claude Desktop тощо. Кожен крок сеансу показує у вікні: що агент читає, редагує та запускає. Редагований файл відображає його ім'я з `+N −M`, і клацання відкриває всю різницю. З диф, **Код** відкриває файл у власному вікні: живому, з номерами рядків, кольорами та позначеними новими рядками агента, а також режимом редагування, щоб змінити його (Ctrl+S зберігає; якщо агент написав файл тим часом, нічого не перезаписується). Він відкриває лише файли в папці сеансу, а не секрети, такі як `.env` або ключі та показує їх лише на цьому комп’ютері. Коли завдання виконано, Tobi весело стрибає.

### ✅ Дозволи та запитання

З запитом на дозвіл Claude Code постачається **Дозволити / Заборонити / Завжди**. `AskUserQuestion` підказки показують їхній вибір прямо у вікні, до 4 запитань одночасно. Картка залишається, поки ви не відповісте; складіть його та поверніться `Ctrl+Alt+A`.

### 🧑Термінал 💻 і код VS

`Ctrl+Alt+T` виводить вікно сеансу на передній план. Одна кнопка в diff відкриває відредагований файл у коді VS.

### 🔌 GitHub та послуги

Відкриті PR, запити на перегляд і статус CI на GitHub, а також Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify і YouTube Music (міні-програвач: відтворення та пауза, наступний, попередній, пошук і гучність), кожен у своїй кольоровій таблетці з маленьким Tobi. Ключі знаходяться в системному сховищі ключів: Windows Credential Manager, Секретна служба на Linux (GNOME Keyring, KWallet) або Keychain на macOS.

### 💬 Чат і файли

Спілкуйтеся з Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot або місцевою моделлю (Ollama, LM Studio) за допомогою власного ключа. Киньте файл у вікно: Tobi перетворюється на коробку, ковтає її та відповідає на запитання про неї.

### ✈️ Telegram , пошта та WhatsApp (експериментальний)

Ваші непрочитані чати на острові: відкрийте один, щоб прочитати його останні повідомлення та відповісти (Enter відправляє, Shift+Enter починає новий рядок); клацніть повідомлення, щоб відкрити його у вікні, розмір якого можна змінити, де можна вибрати весь текст, фотографію ( Telegram ) і кнопки для копіювання тексту чи фотографії. Telegram входить у свій обліковий запис за допомогою власного ідентифікатора API (безкоштовно, з my.telegram.org), номера телефону та коду, який надсилає Telegram; Gmail виконує вхід за допомогою вашого власного клієнта Google OAuth (браузер відкриває сторінку Google), перераховує вашу непрочитану пошту, відкриває повідомлення як звичайний текст і дозволяє вам відповісти, написати нове повідомлення, архівувати або видалити в кошик; Будь-яка інша поштова скринька (Яндекс, Mail.ru, Yahoo, iCloud або ваш власний сервер) працює через IMAP з паролем програми; WhatsApp проходить через шлюз на цьому комп’ютері. За замовчуванням усі вимкнено, зберігайте повідомлення лише в пам’яті та ніколи їх ніде не записуйте: **Параметри → Інтеграції**.

### 🫥 Ховати, коли не працює

Незважаючи на те, що Tobi нічого показувати, нічого не залишається у верхній частині екрана. `Ctrl+Alt+N` і запити ваших агентів виводять його. Вимкнути **Налаштування → Приховувати під час очікування** щоб він визирав, коли покажчик торкається верхнього краю.

### 🎭 характер

Tobi моргає, стежить за вашим курсором, підбадьорює, дрімає, бурчить, коли тицяють, і у нього паморочиться голова, якщо ти продовжуєш. Перетягніть його на робочий стіл або клацніть правою кнопкою миші, щоб відкрити гардероб; він також одягається відповідно до пори року самостійно. Всі 29 звуків синтезовані в коді.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Комбінації клавіш: відкрити Tobi, чат, запит, термінал, таблетки, звук">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Стани Tobi: бездіяльність, роздуми, робота, ти потребуєш, зроблено, спиш">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="За цифрами: 9 MB, без телеметрії, 10+ агентів, 12 мов, 29 звуків">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Дорожня карта: останні випуски, що буде далі та відомі прогалини">

<details>
<summary><b>встановити</b></summary>

**Windows 10 або 11.** Завантажити [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) або [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Програма встановлення ще не підписана, тому SmartScreen попередить вас: **Більше інформації → Все одно запустити**.

**Linux (x86_64).** Завантажити [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` і запустіть його або встановіть `.deb` / `.rpm` від [реліз](https://github.com/sailxx/Tobi/releases/latest). Острів знаходиться на верхньому краю як поверхня шару-оболонки на KDE, COSMIC і wlroots композиторах, а також через XWayland або X11 на GNOME (див. [Платформи](#platforms)).

**macOS 11 або новішої версії.** Завантажити [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Яблучний кремній) або [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) і перетягніть Tobi до програм. Програма спеціально підписана і **не завірений нотаріально** (який потребує платного облікового запису розробника Apple), тому macOS відмовляється від першого запуску: клацніть програму правою кнопкою миші та виберіть **ВІДЧИНЕНО**, або бігти `xattr -dr com.apple.quarantine /Applications/Tobi.app` один раз.

Потім відкрийте Tobi (`Ctrl+Alt+N`) → **Налаштування → Агенти** і підключіть Claude Code. Tobi виконує резервне копіювання `~/.claude/settings.json` і показує зміни перед їх записом. Інтерфейс за замовчуванням російськомовний; увімкніть його **Налаштування → Мова**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Платформи та відомі обмеження</b></summary>

CI будує та тестує Tobi на Windows, Ubuntu та macOS для кожної зміни, і випуск містить усі три. **Windows — це платформа, на якій розроблено та використовується Tobi.** Користувачі запускали Linux на реальних робочих столах. **Автор збірки macOS ніколи не запускав її на Mac**: він компілюється та його тести проходять у CI, більше нічого не заявлено. Будь ласка, відкрийте проблему для всього, що виглядає не так.

| | Windows | Linux | macOS |
|---|---|---|---|
| Острів, наскрізний, очі | опитування курсору | шар оболонки (KDE, COSMIC, wlroots), XWayland на GNOME, X11 | опитування курсору (не тестувалося на дисплеї з вирізами) |
| Агентські гачки | іменована труба | Unix сокет в `$XDG_RUNTIME_DIR` | Unix сокет в `~/Library/Application Support/Tobi` |
| Секрети | Менеджер облікових даних | Секретна служба | Брелок |
| Піднос | область сповіщень | іконка в треї (AppIndicator) | рядок меню |
| Стрибок терміналу/вікна (`Ctrl+Alt+T`) | так | KWin , X11 , кошеня | ні: відкриває папку в коді VS |
| Диктування потоку (утримуйте клавішу) | так | Портал X11 і Wayland | ні: лише кнопки таблетки |
| Нотатник | мікрофон і системний звук | мікрофон і системний звук | лише мікрофон (без захоплення системного звуку) |
| Таблетки Spotify | так | MPRIS | немає |
| Таблетки YouTube Music | так (програма або вкладка браузера) | немає | немає |
| Посилання на телефон, Telegram, пошта, WhatsApp, чат | так | так | так (скомпільовано; не працює на Mac) |
| Оновлення в програмі | встановити з карти | відкриває сторінку випуску | відкриває сторінку випуску |
| Підписання | без підпису | немає | позачергові, нотаріально не посвідчені |

</details>

<details>
<summary><b>розвиток</b></summary>

Tauri 2: Іржавіє `src-tauri/`, TypeScript в `src/`, реле агентів `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Потрібен Node 24 і Rust. Windows : MSVC і інструменти збірки Visual Studio з C++. Linux : пакети GTK /WebKit, перелічені в `.github/workflows/ci.yml`. macOS : інструменти командного рядка Xcode. А `vX.Y.Z` звільнення тегів; CI збирає інсталятори для всіх трьох систем.

Піктограма є логотипом `assets/logo.png` (нарізати `src-tauri/icons/`). Генеруються звуки та зображення README; не редагуйте їх вручну:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi базується на коді [Coucou для Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, зберігається в [NOTICE.md](NOTICE.md)). Персонаж, значок і звуки його власні. Golos Text і JetBrains Mono на зображеннях README знаходяться під ліцензією SIL Open Font License 1.1.

</details>
