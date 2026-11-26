[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · **Gaeilge** · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# sealaíochta nasc Tobi

Oibrí Cloudflare beag bídeach gan eochair a ligeann *Tobi le haghaidh Android* agus sioncrónú deisce Tobi thar an idirlíon, ó
líonraí éagsúla, gan aon VPN agus gan aon Wi-Fi roinnte . **Tá sé ar leithligh ó Louis `relay/`** (ag a bhfuil eochair APNs agus
a dhéanann iPhone Gníomhaíochtaí Beo amháin) agus tá sé imlonnaithe agat, ar do chuntas Cloudflare féin.

Tá an sreang sonraithe i `docs/RELAY_LINK.md`; tá an réasúnaíocht i `android/RELAY_PLAN.md`; tá an t-imscaradh céim ar chéim agus an tástáil sonraí gutháin ar shoghluaiste isteach `docs/RELAY_DEPLOY.md`.

## Cad a dhéanann sé, agus cad nach féidir leis a dhéanamh

- Osclaítear an ríomhaire agus an fón araon **amach** WebSockets chuige. Cuireann sé gach fráma dénártha ar aghaidh chuig piaraí eile an
  seomra, mar atá sé. Tá gach rud taobh istigh criptithe deireadh go deireadh ag an dá apps; **ní fheiceann an t-athsheachadán eochair ábhair riamh**.
- Ní stórálann sé aon rud (gan KV , aon R2 , gan aon bhunachar sonraí, gan aon ghlao stórála), ní logálann sé rud ar bith (tá an inbhraiteacht múchta), níl aon chuntais ann, agus
  ní mhaolaíonn fráma riamh: fágtar fráma do phiara as láthair.
- Coinníonn sé go díreach **rún amháin**, an eochair rochtana, nach ligeann ach d'iarratas seomra a chruthú nó a cheangal. Gan é an sealaíocht
  dhiúltaíonn gach rud (teip dúnta).
- Is féidir le hOibreoir agus Cloudflare seoltaí IP a fheiceáil, go bhfuil péireáil ann, nuair a bhíonn gach taobh ar líne, agus méideanna fráma padded agus
  uainiú. Ní féidir leo seisiúin, orduithe, cosáin, ceaduithe ná comhrá a léamh.

## Imscaradh (uair amháin)

Teastaíonn cuntas Cloudflare saor in aisce uait agus Nód 22 nó níos nuaí.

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

`deploy` priontaí an URL , cosúil le `https://tobi-link.<you>.workers.dev`. Seiceáil é: `curl https://tobi-link.<you>.workers.dev/`
freagraí `Tobi link relay`. Bain úsáid as an `wss://` foirm an URL sin agus an eochair rochtana i socruithe an ríomhaire (céim níos déanaí).

Féadfaidh Wrangler féin (uirlis Cloudflare, ní an athsheoladh seo ná na haipeanna) staitisticí úsáide gan ainm a sheoladh; cas é sin le
`export WRANGLER_SEND_METRICS=false` más fearr leat.

Ní dhéanfaidh aon ní isteach `wrangler.toml` is rún. Ná cuir `ACCESS_KEY` dó, chun `.dev.vars` in git, nó chuig aon chomhad a gheall tú.

## Ag rothlú an eochair rochtana

1. Déan eochair nua (ordú thuas) agus rith `npx wrangler secret put ACCESS_KEY` leis.
2. Greamaigh an luach céanna i suíomh an ríomhaire. Diúltaítear naisc nua leis an seaneochair láithreach; soicéid atá
   atá oscailte cheana féin dúnta ag a gcéad fhráma eile. Ansin cuireann an ríomhaire an eochair nua chuig do ghuthán péireáilte taobh istigh den
   cainéal criptithe, ionas nach mbeidh orthu scanadh arís.
3. Má tá eochair sceitheadh, rothlaigh. Cosnaíonn sé do chuóta in aisce, ní do shonraí (atá cosanta ag an eochair péireála).

## Teorainneacha saorshraith agus cad a tharlaíonn nuair a ritheann siad amach

Scríofa ó chuimhne teorainneacha foilsithe Cloudflare; seiceáil a leathanaigh: Ceadaíonn Oibrithe agus Réada CRUA thart ar 100,000 an ceann
iarratais in aghaidh an lae ar an bplean saor in aisce, comhaireamh teachtaireachtaí WebSocket isteach thart ar 1/20 d'iarratas, agus cosnaíonn seomra díomhaoin beagnach
rud ar bith mar gheall ar gheimhridh sé. Úsáideann thus ríomhaire amháin agus fón amháin cúpla céad "iarratas" in aghaidh an lae. Má tá an cuóta
traochta, diúltaíonn Cloudflare iarratais go dtí an t-athshocrú laethúil: deir an aip "Níl an t-athsheachadán ar fáil" agus leanann sé ag obair sa teach
líonra ; ní chailltear aon rud mar ní stóráiltear aon rud. Baineann plean na nOibrithe íoctha (thart ar $5 in aghaidh na míosa) an caipín amach.

## Féin-óstáil

`tools/dev-relay.ts` an sealaíocht chéanna i Nód simplí (roinneann sé `src/protocol.ts` leis an Oibrí agus déantar é a sheiceáil leis an gcéanna
tástálacha iompraíochta). Labhraíonn sé `ws://`, mar sin cuir Críochnóir TLS os a chomhair ar an idirlíon.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Sin `ACCESS_KEY` diúltaíonn sé gach iarratas seomra.

## A fhorbairt agus a thástáil

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` ritheann an Oibrí go háitiúil; leagtha `ACCESS_KEY` chun é le a `.dev.vars` comhad (git-ignored).
