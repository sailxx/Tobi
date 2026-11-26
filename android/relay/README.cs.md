[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Linkové relé Tobi

Malý, bezklíčový Cloudflare Worker, který umožňuje *Tobi pro Android* a synchronizaci stolního počítače Tobi přes internet, od
různé sítě, bez VPN a bez sdíleného Wi-Fi. **Je oddělená od Louisovy `relay/`** (která obsahuje klíč APN a
provádí pouze iPhone Live Activities) a je nasazen vámi na vašem vlastním účtu Cloudflare.

Drát je specifikován v `docs/RELAY_LINK.md`; zdůvodnění je v `android/RELAY_PLAN.md`; je zde postupné nasazení a test dat z telefonu na mobilu `docs/RELAY_DEPLOY.md`.

## Co umí a co neumí

- Otevře se počítač i telefon **odchozí** K tomu WebSockets. Předává každý binární rámec druhému partnerovi
  pokoj, tak jak je. Vše uvnitř je end-to-end šifrováno těmito dvěma aplikacemi; **relé nikdy neuvidí klíč obsahu**.
- Neukládá nic (žádné KV , žádné R2 , žádná databáze, žádné volání úložiště), nic nezaznamenává (pozorovatelnost je vypnutá), nemá žádné účty a
  nikdy neukládá rámec do vyrovnávací paměti: rámec pro nepřítomného partnera je zahozen.
- Přesně drží **jedno tajemství**, přístupový klíč, který umožňuje pouze vytvořit požadavek nebo se připojit k místnosti. Bez toho relé
  vše odmítá (fail closed).
- Operátor a Cloudflare vidí adresy IP, že existuje párování, když je každá strana online, a velikosti vycpaných rámců a
  načasování. Nemohou číst relace, příkazy, cesty, schválení nebo chat.

## Nasadit (jednou)

Potřebujete bezplatný účet Cloudflare a Node 22 nebo novější.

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

`deploy` vytiskne URL, jako `https://tobi-link.<you>.workers.dev`. Zkontrolujte to: `curl https://tobi-link.<you>.workers.dev/`
odpovědi `Tobi link relay`. Použijte `wss://` formulář tohoto URL a přístupový klíč v nastavení počítače (pozdější fáze).

Samotný Wrangler (nástroj Cloudflare, nikoli toto relé nebo aplikace) může odesílat anonymní statistiky používání; vypněte to pomocí
`export WRANGLER_SEND_METRICS=false` pokud dáváte přednost.

Nic dovnitř `wrangler.toml` je tajný. Nepřidávejte `ACCESS_KEY` k tomu, k `.dev.vars` v git nebo do jakéhokoli souboru, který odevzdáte.

## Otáčení přístupového klíče

1. Vytvořte nový klíč (příkaz výše) a spusťte `npx wrangler secret put ACCESS_KEY` s tím.
2. Vložte stejnou hodnotu do nastavení počítače. Nová spojení se starým klíčem jsou okamžitě odmítnuta; zásuvky, které jsou
   již otevřené jsou uzavřeny na svém dalším snímku. Počítač poté odešle nový klíč do spárovaných telefonů uvnitř
   šifrovaný kanál, takže nemusí znovu skenovat.
3. Pokud klíč uniká, otočte. Chrání vaši bezplatnou kvótu, nikoli vaše data (která jsou chráněna párovacím klíčem).

## Free-tier limity a co se stane, když dojdou

Napsáno z paměti publikovaných limitů Cloudflare; podívejte se na jejich stránky: Pracovníci a Trvanlivé předměty povolují každý asi 100 000
žádostí za den v bezplatném plánu, příchozí zprávy WebSocket se počítají zhruba na 1/20 požadavku a nečinná místnost stojí téměř
nic, protože hibernuje. Nastavení jednoho počítače a jednoho telefonu spotřebuje několik stovek „požadavků“ denně. Pokud je kvóta
vyčerpán, Cloudflare odmítá požadavky až do denního resetu: aplikace říká „Relé nedostupné“ a pokračuje v práci z domova
síť; nic se neztratí, protože se nic neuloží. Placený plán pracovníků (asi 5 USD měsíčně) odstraňuje omezení.

## Vlastní hosting

`tools/dev-relay.ts` je stejné relé v prostém uzlu (sdílí `src/protocol.ts` s Pracovníkem a je jím kontrolován
testy chování). to mluví `ws://`, tak si před něj na internet dejte terminátor TLS.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Bez `ACCESS_KEY` odmítne každou žádost o pokoj.

## Vyvíjet a testovat

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` provozuje pracovníka lokálně; soubor `ACCESS_KEY` za to s a `.dev.vars` soubor (ignorován git).
