[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Un pequeño ayudante que vive en la parte superior de su pantalla y vigila sus agentes de codificación AI, Windows, Linux y macOS. Su aplicación Android vincula su teléfono a través de su propia red.**

Prensa `Ctrl+Alt+N` y Tobi aparece para mostrar lo que está haciendo Claude Code: pensar, leer, editar archivos, ejecutar comandos. Permita o rechace la solicitud de un agente con un solo clic, envíele un archivo, charle con Claude, lea su Telegram, Gmail y otros correos sin dejar lo que está haciendo.

**Sin telemetría, sin cuenta.** Código abierto, Apache 2.0.

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="versión">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | rpm">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="estrellas">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi: la isla en la parte superior de la pantalla con la solicitud de permiso de un agente">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Descargar para Windows"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Descargar para Linux"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Descargar para macOS"></a>&nbsp;;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Qué hay de nuevo"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Características: agentes, permisos, terminal y Código VS, GitHub, chat, personaje">

<details>
<summary><b>Más sobre las características</b></summary>

### 🤖 Agentes en vivo

Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Copilot CLI, OpenCode, Amp, Claude Desktop y más. Cada paso de una sesión muestra en la ventana lo que el agente lee, edita y ejecuta. Una edición de archivo muestra su nombre con `+N −M`, y un clic abre toda la diferencia. Desde la diferencia, **Código** abre el archivo en una ventana propia: en vivo, con números de línea, colores y las nuevas líneas del agente marcadas, y un modo de edición para cambiarlo (Ctrl+S guarda; si el agente escribió el archivo mientras tanto, no se sobrescribe nada). Solo abre archivos dentro de la carpeta de la sesión, nunca secretos como `.env` o claves y las muestra sólo en esta computadora. Cuando termina la tarea, Tobi da un pequeño saltito feliz.

### ✅ Permisos y preguntas

Una solicitud de permiso Claude Code viene con **Permitir / Denegar / Siempre**. `AskUserQuestion` Las indicaciones muestran sus opciones directamente en la ventana, hasta 4 preguntas a la vez. La tarjeta permanece hasta que respondas; doblarlo y volver con `Ctrl+Alt+A`.

### 🧑‍ Terminal 💻 y código VS

`Ctrl+Alt+T` trae la ventana de la sesión al frente. Un botón en la diferencia abre el archivo editado en código VS.

### 🔌 GitHub y servicios

Relaciones públicas abiertas, solicitudes de revisión y estado de CI en GitHub, además de Vercel, Stripe, n8n, Notion, Resend, Cal.com, Spotify y YouTube Music (un mini reproductor: reproducir y pausar, siguiente, anterior, buscar y volumen), cada uno en su propia pastilla de color con un poco de Tobi. Las claves se encuentran en el almacén de claves del sistema: Windows Credential Manager, el Servicio Secreto en Linux (GNOME Keyring, KWallet) o el Llavero en macOS.

### 💬 Chat y archivos

Chatea con Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot o un modelo local (Ollama, LM Studio) con tu propia clave. Suelta un archivo en la ventana: Tobi se convierte en una caja, se la traga y responde preguntas sobre ella.

### ✈️ Telegram, correo y WhatsApp (experimental)

Tus chats no leídos en la isla: abre uno para leer sus últimos mensajes y responder (Introduce envíos, Mayús+Entrar inicia una nueva línea); haga clic en un mensaje para abrirlo en una ventana que puede cambiar de tamaño, con todo su texto seleccionable, su foto (Telegram) y botones para copiar el texto o la foto. Telegram inicia sesión con su propia cuenta a través de su propia identificación de API (gratis, de my.telegram.org), el número de teléfono y el código que envía Telegram; Gmail inicia sesión con su propio cliente Google OAuth (el navegador abre la página de Google), enumera su correo no leído, abre un mensaje como texto sin formato y le permite responder, escribir un mensaje nuevo, archivarlo o eliminarlo en la papelera; Cualquier otro buzón (Yandex, Mail.ru, Yahoo, iCloud o su propio servidor) funciona con IMAP con una contraseña de aplicación; WhatsApp pasa a través de una puerta de enlace en esta computadora. Todos están desactivados de forma predeterminada, mantenga los mensajes solo en la memoria y nunca los escriba en ningún lado: **Configuración → Integraciones**.

### 🫥 Ocultar cuando está inactivo

Si bien Tobi no tiene nada que mostrar, nada permanece en la parte superior de la pantalla. `Ctrl+Alt+N` y las peticiones de tus agentes lo sacan a la luz. Apagar **Configuración → Ocultar cuando esté inactivo** para que se asome cuando el puntero toque el borde superior.

### 🎭 Personaje

Tobi parpadea, sigue el cursor, vitorea, se queda dormido, gruñe cuando lo empujan y se marea si continúa. Arrástrelo al escritorio o haga clic derecho en él para acceder al guardarropa; él también se viste solo para las estaciones. Los 29 sonidos están sintetizados en código.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Atajos de teclado: abrir Tobi, chat, solicitud, terminal, pastillas, sonido">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Estados del Tobi: inactivo, pensando, trabajando, te necesita, hecho, dormido">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="En cifras: 9 MB, sin telemetría, más de 10 agentes, 12 idiomas, 29 sonidos">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Hoja de ruta: últimos lanzamientos, lo que viene a continuación y las lagunas conocidas">

<details>
<summary><b>Instalar</b></summary>

**Windows 10 o 11.** Descargar [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) o [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). El instalador aún no está firmado, por lo que SmartScreen te avisa: **Más información → Ejecutar de todos modos**.

**Linux (x86_64).** Descargar [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` y ejecútelo, o instale el `.deb` / `.rpm` desde [liberar](https://github.com/sailxx/Tobi/releases/latest). La isla se ubica en el borde superior como una superficie de capa-concha en los compositores KDE, COSMIC y wlroots, y a través de XWayland o X11 en GNOME (ver [Plataformas](#platforms)).

**macOS 11 o posterior.** Descargar [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (Silicona de Apple) o [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) y arrastre Tobi a Aplicaciones. La aplicación está firmada ad hoc y **no notariado** (que necesita una cuenta paga de desarrollador de Apple), por lo que macOS rechaza el primer inicio: haga clic derecho en la aplicación y elija **Abierto**, o correr `xattr -dr com.apple.quarantine /Applications/Tobi.app` una vez.

Luego abre Tobi (`Ctrl+Alt+N`) → **Configuración → Agentes** y conecte Claude Code. Tobi hace copias de seguridad `~/.claude/settings.json` y muestra los cambios antes de escribirlos. La interfaz está en ruso por defecto; cambiarlo **Configuración → Idioma**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Plataformas y límites conocidos</b></summary>

CI compila y prueba Tobi en Windows, Ubuntu y macOS para cada cambio, y el lanzamiento incluye los tres. **Windows es la plataforma en la que se desarrolla y utiliza Tobi.** Sus usuarios han ejecutado Linux en escritorios reales. **Su autor nunca ha ejecutado la compilación macOS en una Mac**: compila y sus pruebas pasan en CI, no se afirma nada más. Abra un problema para cualquier cosa que parezca incorrecta.

| | Windows | Linux | macOS |
|---|---|---|---|
| Isla, clic, ojos. | encuesta de cursor | capa-shell (KDE, COSMIC, wlroots), XWayland en GNOME, X11 | encuesta del cursor (no probado en una pantalla con muesca) |
| Ganchos de agente | tubería con nombre | Zócalo Unix en `$XDG_RUNTIME_DIR` | Zócalo Unix en `~/Library/Application Support/Tobi` |
| Misterios | Administrador de credenciales | Servicio secreto | Llavero |
| Bandeja | área de notificación | icono de bandeja (AppIndicator) | barra de menú |
| Salto de terminal/ventana (`Ctrl+Alt+T`) | Sí | KWin, X11, gatito | no: abre la carpeta en Código VS |
| Dictado de flujo (mantenga presionada una tecla) | Sí | Portal X11 y Wayland | no: solo los botones de la pastilla |
| anotador | sonido del micrófono y del sistema | sonido del micrófono y del sistema | solo micrófono (sin captura de sonido del sistema) |
| Pastilla Spotify | Sí | MPRIS | No |
| Pastilla YouTube Music | sí (la aplicación o una pestaña del navegador) | No | No |
| Enlace telefónico, Telegram, correo, WhatsApp, chat | Sí | Sí | sí (compilado; no ejecutado en una Mac) |
| Actualizaciones en la aplicación | instalar desde la tarjeta | abre la página de lanzamiento | abre la página de lanzamiento |
| Firma | no firmado | ninguno | ad hoc, no notariado |

</details>

<details>
<summary><b>Desarrollo</b></summary>

Tauri 2: Óxido en `src-tauri/`, Mecanografiado en `src/`, el relevo del gancho de los agentes en `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Necesita Nodo 24 y Rust. Windows: MSVC y Visual Studio Build Tools con C++. Linux: los paquetes GTK /WebKit enumerados en `.github/workflows/ci.yml`. macOS: herramientas de línea de comandos de Xcode. A `vX.Y.Z` lanzamientos de etiquetas; CI construye los instaladores en los tres sistemas.

El icono es el logo en `assets/logo.png` (entrecortar `src-tauri/icons/`). Se generan los sonidos y las imágenes del README; no los edites a mano:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi se basa en el código de [Coucou para Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, conservado en [NOTICE.md](NOTICE.md)). El personaje, el icono y los sonidos son suyos. Golos Text y JetBrains Mono en las imágenes README están bajo la licencia de fuente abierta SIL 1.1.

</details>
