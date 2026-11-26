[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어** · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi 링크 릴레이

키가 필요 없는 작은 Cloudflare Worker *Android용 Tobi* 데스크톱 Tobi는 인터넷을 통해 동기화됩니다.
VPN 및 공유 Wi-Fi가 없는 다른 네트워크. **루이스와는 별개다. `relay/`** (APNs 키를 보유하고 있으며
iPhone 라이브 활동만 수행하며 귀하가 자신의 Cloudflare 계정에 배포합니다.

와이어는 다음과 같이 지정됩니다. `docs/RELAY_LINK.md`; 추론은 `android/RELAY_PLAN.md`; 단계별 배포 및 휴대폰 데이터 테스트가 진행 중입니다. `docs/RELAY_DEPLOY.md`.

## 수행하는 작업과 수행할 수 없는 작업

- 컴퓨터와 휴대폰이 모두 열립니다. **배 밖으로** WebSocket을 사용합니다. 각 바이너리 프레임을 다른 피어에게 전달합니다.
  방, 그대로. 내부의 모든 내용은 두 앱에 의해 엔드투엔드 암호화됩니다.; **릴레이는 콘텐츠 키를 볼 수 없습니다.**.
- 아무것도 저장하지 않으며(KV 없음, R2 없음, 데이터베이스 없음, 스토리지 호출 없음) 아무것도 기록하지 않으며(관찰 가능성 꺼짐) 계정이 없습니다.
  프레임을 버퍼링하지 않습니다. 피어가 없는 경우 프레임이 삭제됩니다.
- 정확하게 들어있습니다 **하나의 비밀**, 요청을 통해서만 룸을 생성하거나 참여할 수 있는 액세스 키입니다. 그것 없이는 릴레이
  모든 것을 거부합니다(실패 시 닫힘).
- 운영자와 Cloudflare는 IP 주소, 쌍이 존재하는지, 양쪽이 온라인일 때, 패딩된 ​​프레임 크기 및
  타이밍. 세션, 명령, 경로, 승인 또는 채팅을 읽을 수 없습니다.

## 배포(1회)

무료 Cloudflare 계정과 Node 22 이상이 필요합니다.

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

`deploy` 다음과 같이 URL 를 인쇄합니다. `https://tobi-link.<you>.workers.dev`. 확인해보세요: `curl https://tobi-link.<you>.workers.dev/`
답변 `Tobi link relay`. 사용 `wss://` 해당 URL 형식과 컴퓨터 설정의 액세스 키(나중 단계).

Wrangler 자체(이 릴레이나 앱이 아닌 Cloudflare의 도구)는 익명의 사용 통계를 보낼 수 있습니다. 그걸로 꺼 줘
`export WRANGLER_SEND_METRICS=false` 당신이 선호한다면.

아무것도 없음 `wrangler.toml` 비밀입니다. 추가하지 않음 `ACCESS_KEY` 그것에, 에 `.dev.vars` git 또는 커밋한 모든 파일에 저장됩니다.

## 액세스 키 순환

1. 새 키를 만들고 (위 명령) 실행 `npx wrangler secret put ACCESS_KEY` 그것으로.
2. 컴퓨터 설정에 동일한 값을 붙여넣습니다. 이전 키와의 새로운 연결은 즉시 거부됩니다. 소켓은
   이미 열려 있는 항목은 다음 프레임에서 닫힙니다. 그런 다음 컴퓨터는 새 키를 장치 내부의 페어링된 휴대폰으로 보냅니다.
   암호화된 채널이므로 다시 스캔할 필요가 없습니다.
3. 열쇠가 누출된 경우 회전하십시오. 이는 데이터(페어링 키로 보호됨)가 아닌 무료 할당량을 보호합니다.

## 프리 티어 한도 및 한도가 소진되면 어떻게 됩니까?

Cloudflare가 게시한 제한 사항을 기억하여 작성되었습니다. 해당 페이지를 확인하세요. 작업자와 내구성 개체는 각각 약 100,000을 허용합니다.
무료 플랜에서는 하루에 요청하고, 들어오는 WebSocket 메시지는 대략 요청의 1/20에 해당하며, 유휴 공간 비용은 거의
최대 절전 모드이므로 아무것도 없습니다. 컴퓨터 한 대와 휴대폰 한 대를 설정하면 하루에 수백 개의 "요청"이 사용됩니다. 할당량이 다음과 같은 경우
지쳐서 Cloudflare는 매일 재설정될 때까지 요청을 거부합니다. 앱에 "릴레이를 사용할 수 없음"이라고 표시되고 집에서 계속 작동합니다.
회로망; 아무것도 저장되지 않기 때문에 아무것도 손실되지 않습니다. 유료 근로자 플랜(월 약 5달러)에서는 한도가 제거됩니다.

## 자체 호스팅

`tools/dev-relay.ts` 일반 노드의 동일한 릴레이입니다(공유 `src/protocol.ts` 작업자와 동일하게 확인됩니다.
행동 테스트). 그것은 말한다 `ws://`, 따라서 인터넷에서 TLS 터미네이터를 앞에 두십시오.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

없이 `ACCESS_KEY` 모든 객실 요청을 거부합니다.

## 개발 및 테스트

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` 작업자를 로컬에서 실행합니다. 세트 `ACCESS_KEY` 그것을 위해 `.dev.vars` 파일 (git 무시).
