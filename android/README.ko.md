[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어** · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Android용 Tobi

전화쪽은 [Tobi](https://github.com/sailxx/Tobi): 귀하의 전화기에서 코딩 에이전트를 Tobi로 사용하세요. 승인 또는 거부
권한 요청(지문 또는 화면 잠금 필요 허용), 질문에 답변, 컴퓨터의 AI를 통해 채팅
제공하고 10개의 홈 화면 위젯을 유지합니다. Tobi의 파란색은 기본적으로 어둡습니다. 빛과 휴대폰 고유의 색상이 있습니다.
설정 &gt; 디스플레이. 무료: 광고 없음, 청구 없음, 분석 없음, 계정 없음.

기반 [Android용 쿠쿠](https://github.com/Louis-CFM/coucou/tree/main/android) Rhytam Biswas(MIT)의 일부입니다.
루이 라예의 쿠쿠(Coucou). Tobi 캐릭터, 이름, 아이콘 및 사운드는 Tobi 고유의 것입니다. Coucou는 여기서 사용되지 않습니다.

## 설치하다

1. 다운로드 `Tobi-Android-<version>.apk` 에서 [릴리스](https://github.com/sailxx/Tobi/releases) 페이지(Android 11 이상).
2. 컴퓨터에서 Tobi 0.2.0 이상: 설정 &gt; Android 휴대폰 &gt; 켜기 *전화 링크*, 그 다음에 *페어링 코드 표시*.
3. 앱으로 스캔(또는 붙여넣기) `tobi://pair` 링크). 동일한 Wi-Fi의 전화와 컴퓨터; 자신의 릴레이를 통해 집에서 멀리 떨어져 있습니다(선택 사항).

## 위젯

상태 색상이 빛나는 하나의 어두운 카드에 있는 홈 화면에서 선택할 수 있는 10가지: 에이전트 요약, Tobi 한눈에 보기,
모든 상담원, Tobi, 대규모, 한 줄 상태, 승인 대기 중, 계획 사용량, 오늘 완료됨, Tobi의 기분 및 팀. 그들은 보여줍니다
대리인 이름과 진술 단어만; 요청은 항상 지문 뒤에 있는 앱에서 결정됩니다.

## 빌드 및 테스트

JDK 17 또는 21 및 Android SDK(플랫폼 35). 이 폴더에서:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` 표지판 `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (그리고 `TOBI_KEY_PASSWORD`);
그것들이 없으면 APK 릴리스는 서명되지 않습니다. 키는 저장소에 없습니다. 컴퓨터 없이: *데모를 사용해 보세요* 앱에서 또는
`node tools/dev-desktop.mjs --host <LAN IP>` (가상 컴퓨터).

데스크탑 쪽은 `src-tauri/src/phone_link`; 프로토콜은 [문서/ANDROID_LINK.md](../docs/ANDROID_LINK.md), 선택적
계전기 [문서/RELAY_LINK.md](../docs/RELAY_LINK.md).

## 언어

영어, 프랑스어, 스페인어, 브라질 포르투갈어, 중국어 간체, 힌디어, 벵골어, 러시아어, 인도네시아어 및 아랍어. 영어
출처는 `i18n/app-strings.json`; `node scripts/gen-strings.mjs` 자원을 씁니다.
