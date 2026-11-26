[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · **Русский** · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Маленький помощник, который живет в верхней части экрана и следит за вашими агентами кодирования AI, на Windows, Linux и macOS. Его приложение Android связывает ваш телефон через вашу собственную сеть.**

Нажимать `Ctrl+Alt+N` и Tobi заходит, чтобы показать, что делает Claude Code: думает, читает, редактирует файлы, выполняет команды. Разрешите или отклоните запрос агента в один клик, скиньте на него файл, пообщайтесь с Клодом, прочитайте свою Telegram, Gmail и другую почту, не отрываясь от того, что вы делаете.

**Ни телеметрии, ни аккаунта.** Открытый исходный код, Apache 2.0.

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="версия">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | деб | об/мин">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Звезды">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi: остров вверху экрана с запросом разрешения агента.">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Скачать для Windows"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Скачать для Linux"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Скачать для macOS"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Что нового"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Особенности: агенты, разрешения, терминал и код VS, GitHub, чат, персонаж.">

<details>
<summary><b>Подробнее о функциях</b></summary>

### 🤖 Живые агенты

Claude Code, Codex, Курсор, Gemini CLI, Антигравитация, Copilot CLI, OpenCode, Amp, Claude Desktop и другие. В окне отображается каждый шаг сеанса: что агент читает, редактирует и запускает. При редактировании файла его имя отображается с помощью `+N −M`, и щелчок открывает весь дифф. Из разницы, **Код** открывает файл в отдельном окне: в реальном времени, с номерами строк, цветами и отмеченными новыми строками агента, а также режимом редактирования для его изменения (Ctrl+S сохраняет; если агент тем временем записывал файл, ничего не перезаписывается). Он открывает только файлы внутри папки сеанса, а не секреты, такие как `.env` или ключи и показывает их только на этом компьютере. Когда задача выполнена, Tobi совершает небольшой счастливый прыжок.

### ✅ Разрешения и вопросы

Запрос разрешения Claude Code поставляется с **Разрешить/Запретить/Всегда**. `AskUserQuestion` подсказки показывают их выбор прямо в окне, до 4 вопросов одновременно. Карта остается до тех пор, пока вы не ответите; сложите его и вернитесь с `Ctrl+Alt+A`.

### 🧑‍ Терминал 💻 и код VS

`Ctrl+Alt+T` выводит окно сеанса на передний план. Одна кнопка в диффе открывает отредактированный файл в VS Code.

### 🔌 GitHub и услуги

Открытые PR, запросы на просмотр и статус CI на GitHub, а также Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify и YouTube Music (мини-плеер: воспроизведение и пауза, следующий, предыдущий, поиск и громкость), каждый в отдельной цветной таблетке с маленьким Tobi. Ключи хранятся в системном хранилище ключей: Windows Credential Manager, Secret Service на Linux (GNOME Keyring, KWallet) или Keychain на macOS.

### 💬 Чат и файлы

Общайтесь с Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot или местной моделью (Ollama, LM Studio) с помощью собственного ключа. Бросьте файл в окно: Tobi превращается в коробку, проглатывает ее и отвечает на вопросы о ней.

### ✈️ Telegram, почта и WhatsApp (экспериментальный)

Ваши непрочитанные чаты на острове: откройте один, чтобы прочитать последние сообщения и ответить (Enter отправляет, Shift+Enter запускает новую строку); щелкните сообщение, чтобы открыть его в окне, размер которого можно изменить, с возможностью выбора всего его текста, его фотографии ( Telegram ) и кнопок для копирования текста или фотографии. Telegram входит в свою учетную запись, используя собственный идентификатор API (бесплатно, с my.telegram.org), номер телефона и код, который отправляет Telegram; Gmail входит в систему с помощью вашего собственного клиента Google OAuth (браузер открывает страницу Google), перечисляет вашу непрочитанную почту, открывает сообщение в виде обычного текста и позволяет вам ответить, написать новое сообщение, заархивировать или удалить его в корзину; Любой другой почтовый ящик (Яндекс, Mail.ru, Yahoo, iCloud или собственный сервер) работает через IMAP с паролем приложения; WhatsApp проходит через шлюз на этом компьютере. По умолчанию все отключено, держите сообщения только в памяти и никогда никуда их не записывайте.: **Настройки → Интеграции**.

### 🫥 Скрывать при простое

Хотя Tobi нечего показывать, в верхней части экрана ничего не остается. `Ctrl+Alt+N` и запросы ваших агентов выводят его на свободу. Выключать **Настройки → Скрывать при бездействии** чтобы он выглянул, когда указатель коснется верхнего края.

### 🎭 Характер

Tobi мигает, следует за курсором, радуется, дремлет, ворчит, когда его тыкают, и у него кружится голова, если вы продолжаете идти. Перетащите его на рабочий стол или щелкните правой кнопкой мыши, чтобы открыть гардероб; он также самостоятельно одевается по сезонам. Все 29 звуков синтезируются в коде.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Сочетания клавиш: открыть Tobi, чат, запрос, терминал, таблетки, звук">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Состояния Tobi: бездельничает, думает, работает, нуждается в тебе, готово, спит.">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="По цифрам: 9 MB, без телеметрии, 10+ агентов, 12 языков, 29 звуков.">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Дорожная карта: последние выпуски, что будет дальше и известные пробелы">

<details>
<summary><b>Установить</b></summary>

**Windows 10 или 11.** Скачать [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) или [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Установщик еще не подписан, поэтому SmartScreen предупреждает вас: **Подробнее → Бежать в любом случае**.

**Linux (x86_64).** Скачать [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` его и запустите или установите `.deb` / `.rpm` из [выпускать](https://github.com/sailxx/Tobi/releases/latest). Остров расположен на верхнем крае в виде поверхности слоя-оболочки в композиторах KDE, COSMIC и wlroots, а также через XWayland или X11 в GNOME (см. [Платформы](#platforms)).

**macOS 11 или новее.** Скачать [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Apple, кремний) или [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) и перетащите Tobi в Приложения. Приложение специально подписано и **не нотариально заверенный** (для этого требуется платная учетная запись Apple Developer), поэтому macOS отказывается от первого запуска: щелкните приложение правой кнопкой мыши и выберите **Открыть**, или беги `xattr -dr com.apple.quarantine /Applications/Tobi.app` один раз.

Затем откройте Tobi (`Ctrl+Alt+N`) → **Настройки → Агенты** и подключите Claude Code. Tobi делает резервную копию `~/.claude/settings.json` и показывает изменения перед их записью. Интерфейс по умолчанию на русском языке; включи его **Настройки → Язык**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Платформы и известные ограничения</b></summary>

CI собирает и тестирует Tobi на Windows, Ubuntu и macOS на предмет каждого изменения, и в выпуске присутствуют все три. **Windows — это платформа Tobi, на которой разработан и используется.** Linux запускался пользователями на реальных настольных компьютерах. **Сборка macOS никогда не запускалась на Mac ее автором.**: он компилируется и его тесты проходят в CI, больше ничего не заявлено. Пожалуйста, откройте проблему, если что-то кажется неправильным.

| | Windows | Linux | macOS |
|---|---|---|---|
| Остров, кликабельность, глаза | курсорный опрос | слой-оболочка ( KDE , COSMIC , wlroots), XWayland на GNOME, X11 | опрос курсора (не тестировался на дисплее с вырезом) |
| Агентские крючки | именованный канал | Unix-сокет в `$XDG_RUNTIME_DIR` | Unix-сокет в `~/Library/Application Support/Tobi` |
| Секреты | Менеджер учетных данных | Секретная служба | Брелок |
| Поднос | область уведомлений | значок в трее (AppIndicator) | строка меню |
| Терминал/прыжок в окно (`Ctrl+Alt+T`) | да | KWin, X11, котенок | нет: открывает папку в VS Code |
| Потоковый диктант (удерживать клавишу) | да | Портал X11 и Wayland | нет: только кнопки планшета |
| Блокнот | микрофон и системный звук | микрофон и системный звук | только микрофон (без захвата системного звука) |
| Spotify таблетка | да | MPRIS | нет |
| YouTube Music таблетка | да (приложение или вкладка браузера) | нет | нет |
| Ссылка на телефон, Telegram, почта, WhatsApp, чат | да | да | да (скомпилировано; не запускается на Mac) |
| Обновления в приложении | установить с карты | открывает страницу релиза | открывает страницу релиза |
| Подписание | без подписи | никто | разовое, не нотариально заверенное |

</details>

<details>
<summary><b>Разработка</b></summary>

Tauri 2: Ржавчина `src-tauri/`, TypeScript в `src/`, ретрансляция крюка агентов в `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Требуется Node 24 и Rust. Windows: MSVC и инструменты сборки Visual Studio с C++. Linux: пакеты GTK/WebKit, перечисленные в `.github/workflows/ci.yml`. macOS: инструменты командной строки Xcode. А `vX.Y.Z` релизы тегов; CI собирает установщики для всех трех систем.

Значок является логотипом в `assets/logo.png` (разрезать на `src-tauri/icons/`). Генерируются звуки и изображения README; не редактируйте их вручную:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi основан на коде [Куку для Windows](https://github.com/louis-cfm/coucou) (MIT, © Луи Райле, хранится в [NOTICE.md](NOTICE.md)). Персонаж, иконка и звуки собственные. Golos Text и JetBrains Mono в изображениях README находятся под лицензией SIL Open Font License 1.1.

</details>
