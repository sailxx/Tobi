[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi releu de legătură

Un lucrător Cloudflare minuscul, fără cheie, care permite *Tobi pentru Android* și o sincronizare desktop Tobi prin internet, de la
rețele diferite, fără VPN și fără Wi-Fi partajat. **Este separat de a lui Louis `relay/`** (care deține o cheie APN-uri și
face doar activități live iPhone) și este implementat de dvs., pe propriul cont Cloudflare.

Firul este specificat în `docs/RELAY_LINK.md`; raționamentul este în `android/RELAY_PLAN.md`; implementarea pas cu pas și testul telefonului pe date mobile sunt în curs `docs/RELAY_DEPLOY.md`.

## Ce face și ce nu poate face

- Se deschid atât computerul, cât și telefonul **ieșire** WebSockets la el. Redirecționează fiecare cadru binar către celălalt peer al
  camera, asa cum este. Totul din interior este criptat de la capăt la capăt de către cele două aplicații; **releul nu vede niciodată o cheie de conținut**.
- Nu stochează nimic (fără KV, fără R2, fără bază de date, fără apel de stocare), nu înregistrează nimic (observabilitatea este dezactivată), nu are conturi și
  nu tamponează niciodată un cadru: un cadru pentru un peer absent este abandonat.
- Se tine exact **un secret**, cheia de acces, care permite doar unei cereri să creeze sau să se alăture unei camere. Fără el releul
  refuză totul (eșuare închis).
- Operatorul și Cloudflare pot vedea adresele IP, că există o împerechere, atunci când fiecare parte este online, și dimensiunile cadrului căptușite și
  sincronizare. Ei nu pot citi sesiuni, comenzi, căi, aprobări sau chat.

## Implementează (o dată)

Aveți nevoie de un cont Cloudflare gratuit și de Node 22 sau mai nou.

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

`deploy` imprimă URL, cum ar fi `https://tobi-link.<you>.workers.dev`. Verificați: `curl https://tobi-link.<you>.workers.dev/`
răspunsuri `Tobi link relay`. Utilizați `wss://` forma acelui URL și cheia de acces în setările computerului (o etapă ulterioară).

Wrangler însuși (instrumentul Cloudflare, nu acest releu sau aplicațiile) poate trimite statistici de utilizare anonime; dezactivează-l cu
`export WRANGLER_SEND_METRICS=false` daca preferi.

Nimic în `wrangler.toml` este secret. Nu adăugați `ACCESS_KEY` la ea, la `.dev.vars` în git sau în orice fișier pe care îl comiteți.

## Rotirea cheii de acces

1. Faceți o nouă cheie (comanda de mai sus) și rulați `npx wrangler secret put ACCESS_KEY` cu ea.
2. Lipiți aceeași valoare în setările computerului. Noile conexiuni cu vechea cheie sunt refuzate imediat; prize care sunt
   deja deschise sunt închise la următorul lor cadru. Computerul trimite apoi noua cheie la telefoanele dvs. asociate din interiorul
   canal criptat, astfel încât să nu fie nevoiți să scaneze din nou.
3. Dacă o cheie a scurs, rotiți. Îți protejează cota gratuită, nu datele (care sunt protejate de cheia de asociere).

## Limitele nivelului gratuit și ce se întâmplă atunci când acestea se epuizează

Scris din memoria limitelor publicate de Cloudflare; verificați-le paginile: lucrătorii și obiectele durabile permit fiecare aproximativ 100.000
solicitările pe zi pe planul gratuit, mesajele WebSocket primite contează la aproximativ 1/20 dintr-o solicitare, iar o cameră inactivă costă aproape
nimic pentru ca hiberneaza. O configurare a unui computer și a unui telefon utilizează câteva sute de „cereri” pe zi. Dacă cota este
epuizat, Cloudflare refuză solicitările până la resetarea zilnică: aplicația spune „Releu indisponibil” și continuă să lucreze la domiciliu
reţea; nimic nu se pierde pentru că nimic nu este stocat. Planul lucrătorilor plătit (aproximativ 5 USD pe lună) elimină plafonul.

## Auto-găzduire

`tools/dev-relay.ts` este același releu în simplu Node (împarte `src/protocol.ts` cu Muncitorul si este verificat de acesta
teste de comportament). Vorbeste `ws://`, așa că pune un terminator TLS în fața lui pe internet.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Fără `ACCESS_KEY` refuză orice cerere de cameră.

## Dezvoltați și testați

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` conduce Muncitorul la nivel local; set `ACCESS_KEY` pentru ea cu a `.dev.vars` fișier (ignorat de git).
