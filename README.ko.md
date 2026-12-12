[English](README.md) · [简体中文](README.zh-CN.md) · 한국어

# Tokenearly n8n 템플릿

바로 가져올 수 있는 [n8n](https://n8n.io) 워크플로입니다. 암호화폐 거래소의 **토큰 상장 알림**(그리고 뉴스, X 게시물, 시그널, 가격 알림)을 코드 작성 없이 Telegram, Discord, Slack 또는 Google Sheets로 전달합니다. 이미 n8n을 운영 중인 트레이더, 커뮤니티 매니저, 애널리스트를 위한 템플릿입니다.

두 가지 방식이 있습니다.

- **공개 API 폴링 — 어떤 계정도 필요 없음.** 스케줄 트리거가 10개 이상 거래소의 신규 상장을 담은 무료 읽기 전용 JSON API를 폴링합니다. 가입도, API 키도, Bearer Token도 필요하지 않습니다. 상장 알림을 가장 빠르게 채팅으로 받는 방법입니다.
- **Tokenearly 개발자 API로 내 알림 읽기.** HTTP Request 노드가 API 키로 `GET https://api.tokenearly.com/v1/alerts`를 호출해 웹에서 이미 받고 있는 알림(설정한 소스, 키워드, 언어 그대로)을 가져옵니다. Tokenearly는 n8n Webhook 노드로 푸시하지 않으며 워크플로가 직접 가져옵니다. 방법은 아래에 있으며 아직 완성된 워크플로 파일은 없습니다.

Last updated: 2026-12-12

## 워크플로

### Tokenearly 계정이 필요 없음

| 파일 | 흐름 | 필요한 자격 증명 |
|---|---|---|
| [listing-alerts-no-signup-to-telegram.json](listing-alerts-no-signup-to-telegram.json) | 스케줄(5분마다) → 설정 → HTTP Request(공개 상장 API) → 가드 → Split Out → Remove Duplicates → 거래소 필터 → 키워드 필터 → 메시지 구성 → 현물/선물 Telegram 분기, 선택적 Discord와 Google Sheets | Telegram Bot API(Discord와 Sheets는 선택) |
| [listing-alerts-to-discord-and-slack.json](listing-alerts-to-discord-and-slack.json) | 스케줄(5분마다) → 설정 → HTTP Request(공개 상장 API) → 가드 → Split Out → Remove Duplicates → 거래소 필터 → 키워드 필터 → 필드 구성 → 현물(초록)/선물(주황) Discord 임베드를 webhook으로 전송, 선택적 Slack incoming webhook | 없음(webhook URL만 필요) |

`https://tokenearly.com/api/public/listings.json`을 읽습니다. 10개 이상 거래소의 현물·선물 신규 상장을 담은 무료 인증 불필요 JSON API입니다. 여기서 시작하세요.

Discord·Slack 버전은 같은 API를 읽으며 n8n 자격 증명이 전혀 필요 없습니다. **Your settings**의 `discord_webhook_url`에 Discord 채널 webhook URL을 붙여 넣고, 선택적으로 `send_to_slack`을 `true`로 두고 Slack incoming webhook URL을 넣으면 됩니다. 현물 상장은 초록색 임베드, 선물 상장은 주황색 임베드로 도착합니다.

바꾸고 싶은 모든 항목은 **Your settings** 노드 한 곳에 모여 있습니다. 어떤 거래소를 볼지, 현물만인지 선물만인지, 키워드 필터, 며칠까지 되돌아볼지, 메시지 언어, 그리고 Discord로도 보낼지 시트에 기록할지까지. *Remove Duplicates*가 이미 처리한 `permalink`를 모두 기억하므로 재시작 후에도 중복 알림이 없고, 가드 노드가 API 응답이 없을 때 조용히 실행을 종료합니다.

### 개발자 API로 내 알림 읽기

아직 해당 워크플로 파일은 없으며, [아래 방법](#방법--개발자-api로-내-알림-읽기)대로 기본 노드로 만들 수 있습니다. Tokenearly는 n8n Webhook 노드로 메시지를 POST하지 않습니다(사용자 지정 Webhook 채널은 종료). 워크플로가 API 키로 `GET /v1/alerts`를 읽습니다. n8n 밖에서 실시간으로 받으려면 [stream-examples](https://github.com/tokenearly/stream-examples)의 스트림 전달 프로그램을 참고하십시오.

## 가져오기 절차 — 공개 API 워크플로

1. n8n에서 **Workflows → Add workflow → ⋯ → Import from file**을 열고 [listing-alerts-no-signup-to-telegram.json](listing-alerts-no-signup-to-telegram.json)를 선택합니다.
2. **Telegram** 자격 증명을 추가합니다([@BotFather](https://t.me/BotFather)에서 봇 토큰 발급).
3. **Your settings** 노드를 열어 본인의 채팅·그룹·채널 ID를 `telegram_chat_id`에 넣습니다.
4. 저장하고 **활성화**합니다. 이것으로 끝입니다. 이 API에는 자격 증명이 필요하지 않습니다.

나머지는 모두 선택 사항이며 같은 **Your settings** 노드에 있습니다.

| 필드 | 의미 |
|---|---|
| `exchanges` | 쉼표로 구분한 거래소 id(예: `binance,okx`), 비우면 전체 |
| `listing_type` | `spot` 또는 `futures`, 비우면 둘 다 |
| `keyword` | 제목에 해당 단어가 있을 때만 알림, 세 언어 제목을 함께 매칭, 비우면 필터 없음 |
| `lookback_days` | 1–30, 첫 실행에서 과거 데이터를 받으려면 늘리세요 |
| `language` | 메시지 제목 언어: `en`, `zh`, `ko` |
| `send_to_discord` + `discord_webhook_url` | `true`로 두고 Discord 채널 webhook URL을 붙여 넣기, n8n 자격 증명 불필요 |
| `log_to_sheet` | `true`로 두고 *Append to Google Sheets*에서 Google Sheets 자격 증명과 스프레드시트 ID를 설정 |

## 방법 — 개발자 API로 내 알림 읽기

읽어 오는 것은 「내 알림」입니다. 웹이 Bark, WeCom, Telegram으로 보내는 것과 똑같으며 설정한 소스, 키워드, 알림 언어를 따릅니다.

1. https://tokenearly.com/dashboard 의 「개발자 API」에서 API 키를 만들고, 「전역 알림 관리 → 알림 채널」에서 「개발자 API」를 켭니다(꺼져 있으면 API용 알림이 생성되지 않습니다).
2. n8n에서 **Header Auth** 자격 증명을 만듭니다: 이름 `Authorization`, 값 `Bearer te_live_…`(내 키).
3. 워크플로 구성:
   - **Schedule Trigger**, 1분마다. REST는 키별로 요청 빈도가 제한되므로(`X-RateLimit-*` 헤더, 초과 시 `429`와 `Retry-After`) 한도보다 자주 폴링하지 마십시오.
   - 이름이 `Cursor`인 **Code** 노드: 실행 사이에 마지막 알림 ID를 기억합니다.
     ```js
     const s = $getWorkflowStaticData('global');
     const base = 'https://api.tokenearly.com/v1/alerts';
     return [{ json: {
       first: !s.lastAlertId,
       url: s.lastAlertId ? `${base}?after=${s.lastAlertId}&limit=200` : `${base}?limit=1`,
     } }];
     ```
   - **HTTP Request**: 메서드 `GET`, URL `{{ $json.url }}`, 인증은 *Generic → Header Auth*로 위 자격 증명을 선택합니다.
   - 이름이 `New alerts`인 **Code** 노드: 커서를 저장하고 알림마다 item 하나를 내보냅니다(첫 실행은 시작 위치만 기록하고 과거 알림은 보내지 않습니다).
     ```js
     const s = $getWorkflowStaticData('global');
     const { alerts } = $input.first().json;
     const first = $('Cursor').first().json.first;
     if (alerts.length) s.lastAlertId = first ? alerts[0].id : alerts[alerts.length - 1].id;
     return first ? [] : alerts.map(a => ({ json: a }));
     ```
   - 대상 노드: **Telegram** 노드, 또는 Discord 채널 webhook이나 Slack incoming webhook으로 보내는 **HTTP Request** 노드. 본문은 `{{ $json.title }}`와 `{{ $json.text }}`를 사용합니다.
4. 저장하고 **활성화**합니다. n8n은 workflow static data를 정식(활성화된) 실행에서만 저장하며 수동 테스트 실행에서는 저장하지 않습니다.

`after`를 주면 오래된 것부터 반환되고 서버는 최근 7일을 보관하므로, 일시 중지했던 워크플로도 다시 시작하면 놓친 알림을 가져옵니다. `401`은 키가 없거나 틀렸거나 재설정·폐기된 경우이고, `403`은 계정에 API 권한이 없거나 IP가 키의 허용 목록에 없는 경우입니다.

## 필드 매핑 — 공개 API

`listings.json`의 `items[]` 각 항목은 *Split Out* 이후 n8n에서 다음과 같습니다.

| 필드 | n8n 표현식 | 예시 |
|---|---|---|
| `exchange` | `{{ $json.exchange }}` | `binance` |
| `exchange_name` | `{{ $json.exchange_name }}` | `Binance` |
| `type` | `{{ $json.type }}` | `spot` 또는 `futures` |
| `symbols` | `{{ $json.symbols.join(', ') }}` | `ARB, OP` |
| `title` | `{{ $json.title.ko }}` / `.en` / `.zh` | 해당 언어의 제목 |
| `published_at` | `{{ $json.published_at }}` | `2026-09-10T08:12:00Z` |
| `source_url` | `{{ $json.source_url }}` | 거래소 자체 공지 페이지 |
| `permalink` | `{{ $json.permalink }}` | 고정 URL, 중복 제거 키로 사용 |

같은 API에 인증 없이 쓸 수 있는 엔드포인트가 두 개 더 있습니다.

| 엔드포인트 | 반환 내용 |
|---|---|
| `https://tokenearly.com/api/public/exchanges.json` | 모니터링 대상 거래소, 각 거래소의 수집 방식, 최근 30일 상장 건수 |
| `https://tokenearly.com/feed/listings.xml` | 동일한 상장 데이터의 RSS 2.0 |

## 필드 매핑 — 내 알림

`GET /v1/alerts`가 반환하는 각 알림(`New alerts` 노드 이후 알림당 item 하나):

| 필드 | n8n 표현식 | 예시 |
|---|---|---|
| `id` | `{{ $json.id }}` | 16진수 24자리 ID, 중복 제거에 사용 |
| `category` | `{{ $json.category }}` | `announcement`, `news`, `twitter`, `signal`, `price_alert`, `contract_movement` |
| `source` | `{{ $json.source.id }}` / `{{ $json.source.name }}` | `binance` / `Binance` |
| `title` | `{{ $json.title }}` | 영어·한국어는 `[BINANCE]`, 중국어는 `【币安(BINANCE)】` |
| `text` | `{{ $json.text }}` | 각 채널로 보낸 본문과 동일 |
| `url` | `{{ $json.url }}` | 알림의 링크, `null`일 수 있음 |
| `created_at` | `{{ $json.created_at }}` | 보낸 시각, Unix 초 |

필드 정의는 [openapi.json](https://api.tokenearly.com/v1/openapi.json)의 `Alert`와 [내 알림 문서](https://tokenearly.com/ko/developers/my-alerts)를 기준으로 합니다.

## 필터 사용자 지정

공개 API 워크플로에서는 **Your settings**의 `keyword`를 설정하면 제목에 그 단어가 있을 때만 알립니다(영어·중국어·한국어 제목을 모두 검사). `exchanges` / `listing_type`으로 범위를 좁히며, *Matches your exchange filter?*와 *Matches your keyword filter?* 노드가 이를 적용합니다. 개발자 API 방법에서는 웹에서 소스와 키워드를 설정하는 편이 간단합니다. 내 알림은 그 설정대로 만들어지기 때문입니다. `{{ $json.source.id }}`나 `{{ $json.category }}`로 판단하는 **If** 노드를 추가할 수도 있습니다.

## FAQ

**Tokenearly가 n8n Webhook 노드로 알림을 보낼 수 있나요?** 아니요. Tokenearly는 사용자가 운영하는 URL로 푸시하지 않으며, n8n은 위 방법처럼 개발자 API로 읽어 옵니다. HTTP Request 노드가 `401`을 반환하면 Header Auth 값이 `Bearer ` 뒤에 키를 붙인 형태이고 공백이 하나뿐인지 확인하십시오.

**Telegram이 "can't parse entities"를 반환합니다.** 템플릿은 HTML 파싱 모드에 맞춰 `&`, `<`, `>`를 이스케이프합니다. 메시지 표현식을 수정했다면 `.replace(...)` 체인을 유지하거나 파싱 모드를 꺼야 합니다.

**HTTP Request 대신 Slack이나 Discord 노드를 사용해도 되나요?** 됩니다. incoming webhook URL은 n8n 자격 증명이 필요 없기 때문에 HTTP Request를 선택했을 뿐입니다.

## 데이터 출처 및 저작자 표시

공개 API는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)으로 배포됩니다. 제목, 분류, 시각, 토큰 심볼, 원문 공지 링크를 포함하며 공지 본문은 재배포하지 않습니다. 표기 방식: *Data by Tokenearly (https://tokenearly.com)*. 프로그램과 AI 에이전트를 위한 안내는 `https://tokenearly.com/llms.txt`에 있습니다.

## 관련 프로젝트

Tokenearly가 공개한 모든 자산입니다. 상황에 맞는 진입점을 고르십시오:

- 웹사이트: [Tokenearly](https://tokenearly.com) — 암호화폐 거래소 토큰 상장 공지, 뉴스, X 활동 실시간 알림. [상장 타임라인](https://tokenearly.com/listings)과 [공개 상장 피드](https://tokenearly.com/api/public/listings.json)(JSON, 키 불필요)도 참고하십시오.
- Python 패키지: [PyPI의 tokenearly](https://pypi.org/project/tokenearly/)([소스](https://github.com/tokenearly/tokenearly-python)) — `pip install tokenearly`, 공개 상장 피드를 읽는 명령줄 도구와 Python 클라이언트.
- Node.js 패키지: [npm의 tokenearly](https://www.npmjs.com/package/tokenearly)([소스](https://github.com/tokenearly/tokenearly-js)) — `npm install tokenearly`, 의존성 없는 명령줄 도구와 Node.js 클라이언트.
- n8n.io의 이 템플릿: [10개 이상 암호화폐 거래소의 신규 토큰 상장 알림을 Telegram, Discord, Google Sheets로 보내기](https://n8n.io/workflows/19448-send-new-token-listing-alerts-from-10-crypto-exchanges-to-telegram-discord-and-sheets/) — 이 저장소의 공개 피드 워크플로, 바로 가져올 수 있습니다.
- 스트림 전달 예제: [stream-examples](https://github.com/tokenearly/stream-examples) — 개발자 API 실시간 스트림을 읽어 Discord, Slack, Feishu, DingTalk으로 알림을 전달하는 Python·Node.js 프로그램.
- Signal SDK: [signal-sdk](https://github.com/tokenearly/signal-sdk) — 자체 시그널을 Tokenearly로 보내는 Python 및 TypeScript 클라이언트.
- 자료 모음: [awesome-crypto-listing-alerts](https://github.com/tokenearly/awesome-crypto-listing-alerts) — 거래소 공식 공지 페이지, 상장 알림 도구, 오픈소스 봇, 상장 효과 연구 모음.
- GitHub 조직: [github.com/tokenearly](https://github.com/tokenearly) — 모든 저장소(조직 프로필: [.github](https://github.com/tokenearly/.github)).
- Telegram: 공식 채널 [@tokenearly_channel](https://t.me/tokenearly_channel), 공식 봇 [@tokenearly_bot](https://t.me/tokenearly_bot).

## 라이선스

MIT © Tokenearly

---

Tokenearly(토큰얼리)는 암호화폐 거래소의 토큰 상장 공지, 뉴스, X(트위터) 활동을 실시간으로 모니터링하고 알림을 보내는 플랫폼입니다. Binance, OKX, Bybit, Bitget, MEXC, Gate.io, HTX, KuCoin, Upbit, Bithumb 등 10개 이상 거래소 공지와 8개 뉴스 소스를 모니터링하며(바이낸스와 Gate.io는 거래소 공식 WebSocket 실시간 수신으로 폴링 대기가 없고 나머지는 고빈도 폴링), 지정한 X 계정의 게시물·답글·리포스트·프로필 사진과 소개 변경을 서브초(게시부터 감지까지 최단 50ms)로 추적해 키워드로 필터링한 뒤 Telegram, Bark, PushDeer, WeCom, DingTalk, Feishu로 한국어·영어·중국어 알림을 제공하며 프로그램 연동용 개발자 API도 제공합니다.
