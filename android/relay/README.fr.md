[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Relais de liaison Tobi

Un petit Cloudflare Worker sans clé qui permet *Tobi pour Android* et une synchronisation de bureau Tobi sur Internet, à partir de
réseaux différents, sans VPN et sans Wi-Fi partagé. **C'est séparé de celui de Louis `relay/`** (qui détient une clé APNs et
ne fait que les activités iPhone Live) et est déployé par vous, sur votre propre compte Cloudflare.

Le fil est spécifié dans `docs/RELAY_LINK.md`; le raisonnement est dans `android/RELAY_PLAN.md`; le déploiement étape par étape et le test de données téléphoniques sur mobile sont en cours `docs/RELAY_DEPLOY.md`.

## Ce qu'il fait et ce qu'il ne peut pas faire

- L'ordinateur et le téléphone s'ouvrent **sortant** WebSockets pour cela. Il transmet chaque trame binaire à l'autre homologue du
  chambre, telle qu'elle est. Tout à l'intérieur est crypté de bout en bout par les deux applications; **le relais ne voit jamais de clé de contenu**.
- Il ne stocke rien (pas de KV , pas de R2 , pas de base de données, pas d'appel de stockage), n'enregistre rien (l'observabilité est désactivée), n'a pas de compte et
  ne met jamais en mémoire tampon une trame : une trame pour un homologue absent est supprimée.
- Il tient exactement **un secret**, la clé d'accès, qui permet uniquement à une demande de créer ou de rejoindre une salle. Sans cela le relais
  refuse tout (échec fermé).
- L'opérateur et Cloudflare peuvent voir les adresses IP, l'existence d'un couplage, lorsque chaque côté est en ligne, ainsi que les tailles de trame complétées et
  timing. Ils ne peuvent pas lire les sessions, les commandes, les chemins, les approbations ou discuter.

## Déployer (une fois)

Vous avez besoin d'un compte Cloudflare gratuit et d'un Node 22 ou plus récent.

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

`deploy` imprime le URL , comme `https://tobi-link.<you>.workers.dev`. Vérifiez-le: `curl https://tobi-link.<you>.workers.dev/`
réponses `Tobi link relay`. Utilisez le `wss://` forme de ce URL et la clé d'accès dans les paramètres de l'ordinateur (une étape ultérieure).

Wrangler lui-même (l'outil de Cloudflare, pas ce relais ou les applications) peut envoyer des statistiques d'utilisation anonymes ; éteignez ça avec
`export WRANGLER_SEND_METRICS=false` si vous préférez.

Rien dans `wrangler.toml` est secret. Ne pas ajouter `ACCESS_KEY` à cela, à `.dev.vars` dans git, ou dans n'importe quel fichier que vous validez.

## Rotation de la clé d'accès

1. Créez une nouvelle clé (commande ci-dessus) et exécutez `npx wrangler secret put ACCESS_KEY` avec ça.
2. Collez la même valeur dans les paramètres de l'ordinateur. Les nouvelles connexions avec l'ancienne clé sont immédiatement refusées ; des prises qui sont
   déjà ouverts sont fermés à leur prochaine image. L'ordinateur envoie ensuite la nouvelle clé à vos téléphones couplés à l'intérieur du
   chaîne cryptée, afin qu'ils n'aient pas besoin de scanner à nouveau.
3. Si une clé fuit, faites-la pivoter. Il protège votre quota gratuit, pas vos données (qui sont protégées par la clé d'appairage).

## Limites du niveau gratuit et que se passe-t-il lorsqu'elles sont épuisées

Écrit de mémoire des limites publiées de Cloudflare ; consultez leurs pages : les ouvriers et les objets durables autorisent chacun environ 100 000
demandes par jour avec le forfait gratuit, les messages WebSocket entrants comptent pour environ 1/20 d'une demande et une salle inactive coûte presque
rien car il hiberne. Une configuration composée d'un ordinateur et d'un téléphone utilise quelques centaines de « requêtes » par jour. Si le quota est
épuisé, Cloudflare refuse les demandes jusqu'à la réinitialisation quotidienne : l'application indique "Relais indisponible" et continue de fonctionner sur la maison
réseau; rien n'est perdu car rien n'est stocké. Le plan Travailleurs rémunérés (environ 5 $ par mois) supprime le plafond.

## Auto-hébergement

`tools/dev-relay.ts` est le même relais dans Plain Node (il partage `src/protocol.ts` avec le travailleur et est vérifié par le même
tests de comportement). Ça parle `ws://`, alors mettez un terminateur TLS devant lui sur Internet.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Sans `ACCESS_KEY` il refuse toute demande de chambre.

## Développer et tester

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` exécute le Worker localement ; ensemble `ACCESS_KEY` pour ça avec un `.dev.vars` fichier (git-ignoré).
