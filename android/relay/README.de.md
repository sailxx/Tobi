[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi-Verbindungsrelais

Ein winziger, schlüsselloser Cloudflare Worker, der das ermöglicht *Tobi für Android* und einen Desktop-Tobi über das Internet synchronisieren
verschiedene Netzwerke, ohne VPN und ohne gemeinsames Wi-Fi . **Es ist getrennt von Louis `relay/`** (das einen APNs-Schlüssel enthält und
führt nur iPhone-Live-Aktivitäten aus) und wird von Ihnen auf Ihrem eigenen Cloudflare-Konto bereitgestellt.

Der Draht ist in angegeben `docs/RELAY_LINK.md`; die Begründung ist drin `android/RELAY_PLAN.md`; Die schrittweise Bereitstellung und der Phone-on-Mobile-Data-Test sind in Planung `docs/RELAY_DEPLOY.md`.

## Was es kann und was es nicht kann

- Sowohl der Computer als auch das Telefon öffnen sich **ausgehend** WebSockets dazu. Es leitet jeden Binärrahmen an den anderen Peer weiter
  Zimmer, so wie es ist. Alles darin wird von den beiden Apps Ende-zu-Ende-verschlüsselt; **Das Relay sieht niemals einen Inhaltsschlüssel**.
- Es speichert nichts (kein KV, kein R2, keine Datenbank, kein Speicheraufruf), protokolliert nichts (Beobachtbarkeit ist deaktiviert), hat keine Konten und
  Puffert niemals einen Frame: Ein Frame für einen abwesenden Peer wird verworfen.
- Es hält genau **ein Geheimnis**, Der Zugangsschlüssel, der es nur einer Anfrage ermöglicht, einen Raum zu erstellen oder ihm beizutreten. Ohne es das Relais
  lehnt alles ab (Fail Closed).
- Betreiber und Cloudflare können IP-Adressen sehen, dass eine Paarung besteht, wenn jede Seite online ist, sowie gepolsterte Rahmengrößen und
  Timing. Sie können keine Sitzungen, Befehle, Pfade, Genehmigungen oder Chats lesen.

## Bereitstellen (einmalig)

Sie benötigen ein kostenloses Cloudflare-Konto und Node 22 oder neuer.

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

`deploy` druckt den URL, wie `https://tobi-link.<you>.workers.dev`. Überprüfen Sie es: `curl https://tobi-link.<you>.workers.dev/`
Antworten `Tobi link relay`. Benutzen Sie die `wss://` Form dieses URL und des Zugriffsschlüssels in den Einstellungen des Computers (zu einem späteren Zeitpunkt).

Wrangler selbst (das Tool von Cloudflare, nicht dieses Relay oder die Apps) sendet möglicherweise anonyme Nutzungsstatistiken. schalte das mit aus
`export WRANGLER_SEND_METRICS=false` wenn Sie es vorziehen.

Nichts drin `wrangler.toml` ist geheim. Nicht hinzufügen `ACCESS_KEY` dazu, dazu `.dev.vars` in Git oder in eine beliebige Datei, die Sie festschreiben.

## Drehen des Zugangsschlüssels

1. Erstellen Sie einen neuen Schlüssel (Befehl oben) und führen Sie ihn aus `npx wrangler secret put ACCESS_KEY` damit.
2. Fügen Sie den gleichen Wert in die Einstellungen des Computers ein. Neue Verbindungen mit dem alten Schlüssel werden sofort abgelehnt; Steckdosen, die sind
   bereits geöffnete Elemente werden beim nächsten Frame geschlossen. Der Computer sendet dann den neuen Schlüssel an Ihre gekoppelten Telefone im Inneren
   verschlüsselten Kanal, so dass sie nicht erneut scannen müssen.
3. Wenn ein Schlüssel ausgelaufen ist, drehen Sie ihn. Es schützt Ihr kostenloses Kontingent, nicht Ihre Daten (die durch den Kopplungsschlüssel geschützt sind).

## Free-Kontingent-Limits und was passiert, wenn sie aufgebraucht sind

Geschrieben aus der Erinnerung an die von Cloudflare veröffentlichten Grenzen; Überprüfen Sie ihre Seiten: Arbeiter und langlebige Objekte erlauben jeweils etwa 100.000
Anfragen pro Tag im kostenlosen Plan, eingehende WebSocket-Nachrichten machen etwa 1/20 einer Anfrage aus und ein ungenutzter Raum kostet fast
nichts, weil es Winterschlaf hält. Ein Aufbau aus einem Computer und einem Telefon erfordert mehrere hundert „Anfragen“ pro Tag. Wenn das Kontingent ist
Erschöpft lehnt Cloudflare Anfragen bis zum täglichen Reset ab: Die App meldet „Relais nicht verfügbar“ und arbeitet weiterhin über das Haus
Netzwerk; Nichts geht verloren, weil nichts gespeichert wird. Beim bezahlten Arbeiterplan (ca. 5 US-Dollar pro Monat) entfällt die Obergrenze.

## Selbsthosting

`tools/dev-relay.ts` ist das gleiche Relais im einfachen Knoten (es teilt sich `src/protocol.ts` mit dem Worker und wird von diesem überprüft
Verhaltenstests). Es spricht `ws://`, Stellen Sie also im Internet einen TLS-Terminator davor.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Ohne `ACCESS_KEY` es lehnt jeden Zimmerwunsch ab.

## Entwickeln und testen

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` führt den Worker lokal aus; Satz `ACCESS_KEY` dafür mit einem `.dev.vars` Datei (git-ignored).
