[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Relé de enlace Tobi

Un pequeño Cloudflare Worker sin llave que permite *Tobi para Android* y una sincronización Tobi de escritorio a través de Internet, desde
Redes diferentes, sin VPN ni Wi-Fi compartido. **Está separado del de Louis. `relay/`** (que contiene una clave APN y
solo realiza actividades en vivo de iPhone) y usted lo implementa en su propia cuenta de Cloudflare.

El cable se especifica en `docs/RELAY_LINK.md`; el razonamiento está en `android/RELAY_PLAN.md`; la implementación paso a paso y la prueba de teléfono en datos móviles están en `docs/RELAY_DEPLOY.md`.

## Qué hace y qué no puede hacer

- Tanto el ordenador como el teléfono se abren. **saliente** WebSockets para ello. Reenvía cada trama binaria al otro par del
  habitación, tal como está. Todo lo que hay dentro está cifrado de extremo a extremo por las dos aplicaciones.; **el relé nunca ve una clave de contenido**.
- No almacena nada (ni KV, ni R2, ni base de datos, ni llamada de almacenamiento), no registra nada (la observabilidad está desactivada), no tiene cuentas y
  nunca almacena en buffer un fotograma: un fotograma para un par ausente se elimina.
- Se mantiene exactamente **un secreto**, la clave de acceso, que solo permite una solicitud para crear o unirse a una sala. Sin él el relevo
  rechaza todo (falla cerrada).
- El operador y Cloudflare pueden ver las direcciones IP, que existe un emparejamiento, cuando cada lado está en línea, y los tamaños de marco acolchados y
  momento. No pueden leer sesiones, comandos, rutas, aprobaciones ni chatear.

## Implementar (una vez)

Necesita una cuenta gratuita de Cloudflare y Node 22 o más reciente.

```
cd android/relay
npm install
npx wrangler login
# 1. Make a random access key (43 characters) and keep it for the next step and for the computer's setting:
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='
# 2. Store it as a secret (it prompts for the value; it is never written to a file or to git):
npx wrangler secret put ACCESS_KEY
# 3. Deploy:
npx wrangler deploy
```

`deploy` imprime el URL, como `https://tobi-link.<you>.workers.dev`. Compruébalo: `curl https://tobi-link.<you>.workers.dev/`
respuestas `Tobi link relay`. Utilice el `wss://` formulario de ese URL y la clave de acceso en la configuración de la computadora (una etapa posterior).

El propio Wrangler (la herramienta de Cloudflare, no este repetidor ni las aplicaciones) puede enviar estadísticas de uso anónimas; apaga eso con
`export WRANGLER_SEND_METRICS=false` si lo prefieres.

Nada en `wrangler.toml` es secreto. no agregar `ACCESS_KEY` a eso, a `.dev.vars` en git, o a cualquier archivo que confirme.

## Girar la clave de acceso

1. Cree una nueva clave (comando arriba) y ejecútela `npx wrangler secret put ACCESS_KEY` con eso.
2. Pegue el mismo valor en la configuración de la computadora. Las nuevas conexiones con la clave antigua se rechazan inmediatamente; enchufes que son
   ya abiertos se cierran en el siguiente fotograma. Luego, la computadora envía la nueva clave a sus teléfonos emparejados dentro del
   canal cifrado, para que no tengan que escanear nuevamente.
3. Si una llave se filtró, gírela. Protege tu cuota gratuita, no tus datos (que están protegidos por la clave de emparejamiento).

## Límites de nivel gratuito y qué sucede cuando se agotan

Escrito a partir de la memoria de los límites publicados de Cloudflare; consulte sus páginas: Trabajadores y objetos duraderos permiten cada uno alrededor de 100.000
solicitudes por día en el plan gratuito, los mensajes entrantes de WebSocket cuentan aproximadamente 1/20 de una solicitud y una sala inactiva cuesta casi
nada porque hiberna. Una configuración de una computadora y un teléfono utiliza unos cientos de "solicitudes" al día. Si la cuota es
Agotado, Cloudflare rechaza las solicitudes hasta el reinicio diario: la aplicación dice "Retransmisión no disponible" y sigue funcionando en casa
red; nada se pierde porque nada se almacena. El plan de trabajadores remunerados (alrededor de 5 dólares al mes) elimina el límite.

## Autohospedaje

`tools/dev-relay.ts` es el mismo relé en Nodo simple (comparte `src/protocol.ts` con el Trabajador y es verificado por el mismo
pruebas de comportamiento). habla `ws://`, así que coloque un terminador TLS frente a él en Internet.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Sin `ACCESS_KEY` rechaza todas las solicitudes de habitación.

## Desarrollar y probar

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` ejecuta el Trabajador localmente; colocar `ACCESS_KEY` por ello con un `.dev.vars` archivo (git-ignorado).
