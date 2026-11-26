[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Relè di collegamento Tobi

Un piccolo Cloudflare Worker senza chiavi che consente *Tobi per Android* e una sincronizzazione desktop Tobi su Internet, da
reti diverse, senza VPN e senza Wi-Fi condiviso. **È separato da quello di Louis `relay/`** (che contiene una chiave APN e
esegue solo le attività live dell'iPhone) e viene distribuito da te, sul tuo account Cloudflare.

Il filo è specificato in `docs/RELAY_LINK.md`; il ragionamento c'è `android/RELAY_PLAN.md`; sono iniziati l'implementazione passo passo e il test dei dati telefono su cellulare `docs/RELAY_DEPLOY.md`.

## Cosa fa e cosa non può fare

- Sia il computer che il telefono si aprono **in uscita** WebSocket ad esso. Inoltra ogni frame binario all'altro peer del file
  stanza, così com'è. Tutto all'interno è crittografato end-to-end dalle due app; **il relè non vede mai una chiave di contenuto**.
- Non memorizza nulla (nessun KV , nessun R2 , nessun database, nessuna chiamata di archiviazione), non registra nulla (l'osservabilità è disattivata), non ha account e
  non memorizza mai nel buffer un frame: un frame per un peer assente viene eliminato.
- Tiene esattamente **un segreto**, la chiave di accesso, che consente solo a una richiesta di creare o unirsi a una stanza. Senza di esso il relè
  rifiuta tutto (fail closed).
- L'operatore e Cloudflare possono vedere gli indirizzi IP, l'esistenza di un accoppiamento, quando ciascun lato è online, le dimensioni dei frame imbottiti e
  tempistica. Non possono leggere sessioni, comandi, percorsi, approvazioni o chat.

## Distribuisci (una volta)

Hai bisogno di un account Cloudflare gratuito e di Node 22 o successivo.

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

`deploy` stampa lo URL, come `https://tobi-link.<you>.workers.dev`. Controllalo: `curl https://tobi-link.<you>.workers.dev/`
risposte `Tobi link relay`. Usa il `wss://` sotto forma di URL e la chiave di accesso nelle impostazioni del computer (una fase successiva).

Lo stesso Wrangler (lo strumento Cloudflare, non questo relè o le app) può inviare statistiche di utilizzo anonime; disattivalo con
`export WRANGLER_SEND_METRICS=false` se preferisci.

Niente dentro `wrangler.toml` è segreto. Non aggiungere `ACCESS_KEY` ad esso, a `.dev.vars` in git o in qualsiasi file che impegni.

## Rotazione della chiave di accesso

1. Crea una nuova chiave (comando sopra) ed esegui `npx wrangler secret put ACCESS_KEY` con esso.
2. Incolla lo stesso valore nelle impostazioni del computer. Le nuove connessioni con la vecchia chiave vengono immediatamente rifiutate; prese che sono
   già aperti vengono chiusi al frame successivo. Il computer invia quindi la nuova chiave ai telefoni associati all'interno del file
   canale crittografato, in modo da non dover ripetere la scansione.
3. Se una chiave perde, ruotare. Protegge la tua quota gratuita, non i tuoi dati (che sono protetti dalla chiave di accoppiamento).

## Limiti del livello gratuito e cosa succede quando scadono

Scritto dalla memoria dei limiti pubblicati di Cloudflare; controlla le loro pagine: Lavoratori e Oggetti durevoli ne consentono circa 100.000 ciascuno
richieste al giorno con il piano gratuito, i messaggi WebSocket in entrata contano circa 1/20 di una richiesta e una stanza inattiva costa quasi
niente perchè va in letargo. Una configurazione composta da un computer e un telefono utilizza alcune centinaia di "richieste" al giorno. Se la quota è
esaurito, Cloudflare rifiuta le richieste fino al reset giornaliero: l'app dice "Relay non disponibile" e continua a funzionare sulla casa
rete; nulla va perduto perché nulla viene conservato. Il piano Workers retribuito (circa $ 5 al mese) rimuove il limite.

## Hosting autonomo

`tools/dev-relay.ts` è lo stesso relè in Node semplice (condivide `src/protocol.ts` con il Lavoratore ed è controllato dallo stesso
test comportamentali). Parla `ws://`, quindi mettigli davanti un terminatore TLS su Internet.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Senza `ACCESS_KEY` rifiuta ogni richiesta di camera.

## Sviluppare e testare

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` gestisce il lavoratore localmente; impostato `ACCESS_KEY` per questo con a `.dev.vars` file (ignorato da git).
