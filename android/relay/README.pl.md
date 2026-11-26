[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Przekaźnik łącza Tobi

Mały, niewymagający klucza Cloudflare Worker, który to umożliwia *Tobi dla Android* i synchronizację komputera stacjonarnego Tobi przez Internet z
różne sieci, bez VPN i bez współdzielonego Wi-Fi. **Jest oddzielny od Louisa `relay/`** (który przechowuje klucz APNs i
obsługuje tylko działania na żywo na iPhone'ie) i jest wdrażany przez Ciebie na Twoim własnym koncie Cloudflare.

Drut jest określony w `docs/RELAY_LINK.md`; uzasadnienie jest zawarte `android/RELAY_PLAN.md`; Trwa etapowe wdrażanie i test transmisji danych w telefonie komórkowym `docs/RELAY_DEPLOY.md`.

## Co potrafi, a czego nie może

- Zarówno komputer jak i telefon otwierają się **wychodzący** WebSockets do tego. Przekazuje każdą ramkę binarną do innego elementu równorzędnego
  pokój, taki jaki jest. Wszystko w środku jest kompleksowo szyfrowane przez obie aplikacje; **przekaźnik nigdy nie widzi klucza zawartości**.
- Niczego nie przechowuje (żadnego KV, żadnego R2, żadnej bazy danych, żadnego wywołania pamięci), niczego nie rejestruje (obserwacja jest wyłączona), nie ma kont i
  nigdy nie buforuje ramki: ramka dla nieobecnego partnera jest odrzucana.
- Trzyma dokładnie **jeden sekret**, klucz dostępu, który umożliwia jedynie utworzenie pokoju lub dołączenie do niego na żądanie. Bez tego przekaźnik
  odrzuca wszystko (awaria zamknięta).
- Operator i Cloudflare mogą zobaczyć adresy IP, informację o istnieniu parowania, gdy każda strona jest online, a także doprecyzować rozmiary ramek i
  chronometraż. Nie mogą czytać sesji, poleceń, ścieżek, zatwierdzeń ani czatu.

## Wdróż (raz)

Potrzebujesz darmowego konta Cloudflare i Node 22 lub nowszego.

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

`deploy` drukuje URL, np `https://tobi-link.<you>.workers.dev`. Sprawdź to: `curl https://tobi-link.<you>.workers.dev/`
odpowiedzi `Tobi link relay`. Skorzystaj z `wss://` postaci tego URL i klucza dostępu w ustawieniach komputera (późniejszy etap).

Sam Wrangler (narzędzie Cloudflare, a nie ten przekaźnik czy aplikacje) może wysyłać anonimowe statystyki użytkowania; wyłącz to za pomocą
`export WRANGLER_SEND_METRICS=false` jeśli wolisz.

Nic w `wrangler.toml` jest tajne. Nie dodawaj `ACCESS_KEY` do tego, do `.dev.vars` w git lub do dowolnego pliku, który zatwierdzisz.

## Obracanie klucza dostępu

1. Utwórz nowy klucz (polecenie powyżej) i uruchom `npx wrangler secret put ACCESS_KEY` z tym.
2. Wklej tę samą wartość w ustawieniach komputera. Nowe połączenia ze starym kluczem są natychmiast odrzucane; gniazdka jakie są
   już otwarte, zostaną zamknięte w następnej klatce. Następnie komputer wyśle ​​nowy klucz do sparowanych telefonów wewnątrz
   zaszyfrowany kanał, więc nie muszą skanować ponownie.
3. Jeśli klucz wyciekł, obróć go. Chroni Twój bezpłatny limit, a nie Twoje dane (które są chronione kluczem parowania).

## Limity poziomów bezpłatnych i co się stanie, gdy się wyczerpią

Napisane z pamięci opublikowanych limitów Cloudflare; sprawdź ich strony: Robotnicy i Obiekty Trwałe pozwalają na około 100 000
żądań dziennie w planie bezpłatnym, przychodzące wiadomości WebSocket stanowią około 1/20 żądań, a bezczynny pokój kosztuje prawie
nic, bo zapada w sen zimowy. Konfiguracja jednego komputera i jednego telefonu wymaga kilkuset „żądań” dziennie. Jeśli kwota jest
wyczerpany, Cloudflare odrzuca żądania aż do codziennego resetu: aplikacja wyświetla komunikat „Przekaźnik niedostępny” i kontynuuje pracę w domu
sieć; nic nie zostaje utracone, ponieważ nic nie jest przechowywane. Płatny plan Workers (około 5 dolarów miesięcznie) usuwa ten limit.

## Hosting własny

`tools/dev-relay.ts` jest tym samym przekaźnikiem w zwykłym węźle (udostępnia `src/protocol.ts` z Pracownikiem i jest przez niego sprawdzany
testy behawioralne). To mówi `ws://`, więc umieść przed nim terminator TLS w Internecie.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Bez `ACCESS_KEY` odrzuca każdą prośbę o pokój.

## Rozwijaj i testuj

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` uruchamia Workera lokalnie; ustawić `ACCESS_KEY` za to z `.dev.vars` plik (ignorowany przez Git).
