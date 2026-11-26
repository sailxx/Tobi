[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi para Android

El lado del teléfono de [Tobi](https://github.com/sailxx/Tobi): sus agentes de codificación como Tobi en su teléfono. Aprobar o negar su
solicitudes de permiso (Permitir necesita su huella digital o bloqueo de pantalla), responder sus preguntas, chatear a través del AI de su computadora
proveedores y conservar diez widgets de la pantalla de inicio. Oscuro por defecto con el azul de Tobi; La luz y los colores propios del teléfono están en
Configuración &gt; Pantalla. Gratis: sin anuncios, sin facturación, sin análisis, sin cuenta.

Residencia en [Coucou para Android](https://github.com/Louis-CFM/coucou/tree/main/android) por Rhytam Biswas (MIT), que forma parte de
Coucou de Louis Raillé. El carácter, el nombre, el icono y los sonidos del Tobi son propios del Tobi; Los Coucou no se utilizan aquí.

## Instalar

1. Descargar `Tobi-Android-<version>.apk` desde [Lanzamientos](https://github.com/sailxx/Tobi/releases) página (Android 11 o posterior).
2. En la computadora, Tobi 0.2.0 o posterior: Configuración &gt; Teléfono Android &gt; encender *Enlace telefónico*, entonces *Mostrar código de emparejamiento*.
3. Escanéelo con la aplicación (o pegue el `tobi://pair` enlace). Teléfono y computadora en el mismo Wi-Fi; fuera de casa a través de tu propio relevo (opcional).

## widgets

Diez para elegir en la pantalla de inicio, todo en una tarjeta oscura con un brillo en el color del estado: Resumen de agentes, Tobi de un vistazo,
Todos sus agentes, Tobi, grande, estado de una línea, aprobaciones en espera, uso del plan, terminado hoy, estado de ánimo de Tobi y su equipo. ellos muestran
nombres de agentes y palabras de estado únicamente; una solicitud siempre se decide en la aplicación, detrás de su huella digital.

## Construir y probar

JDK 17 o 21 y Android SDK (plataforma 35). De esta carpeta:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` signos con `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (y `TOBI_KEY_PASSWORD`);
sin ellos, la versión APK no está firmada. Las claves nunca están en el repositorio. sin computadora: *Pruebe la demostración* en la aplicación, o
`node tools/dev-desktop.mjs --host <LAN IP>` (una computadora imaginaria).

El lado del escritorio es `src-tauri/src/phone_link`; el protocolo es [documentos/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), el opcional
relé [documentos/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Idiomas

Inglés, francés, español, portugués brasileño, chino simplificado, hindi, bengalí, ruso, indonesio y árabe. los ingleses
la fuente es `i18n/app-strings.json`; `node scripts/gen-strings.mjs` Escribe los recursos.
