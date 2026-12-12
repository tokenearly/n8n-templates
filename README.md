English · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

# Tokenearly n8n templates

Import-ready [n8n](https://n8n.io) workflows that deliver crypto exchange **token listing alerts** (plus news, X posts, signals and price alerts) to Telegram, Discord, Slack or Google Sheets without writing code. For traders, community managers and analysts who already run n8n.

They come in two families:

- **Pull from the public feed — no account of any kind.** A schedule trigger polls a free, read-only JSON feed of new listings across 10+ exchanges. Nothing to sign up for, no API key, no Bearer Token. This is the fastest way to get listing alerts into a chat.
- **Read your alerts over the Tokenearly Developer API.** An HTTP Request node calls `GET https://api.tokenearly.com/v1/alerts` with your API key and passes on the alerts the dashboard already sends you (your sources, keywords and language). Tokenearly does not push to an n8n Webhook node: the workflow pulls. The recipe is below; there is no ready-made file for it yet.

Last updated: 2026-12-12

**中文** — 可直接导入的 n8n 工作流：定时读取免费公开的上新接口（无需账号），按交易所和关键词过滤后发到 Telegram、Discord、Slack 或追加到 Google Sheets。要接收自己账号的推送，用 HTTP Request 节点带 API Key 调开发者 API（`GET /v1/alerts`）；Tokenearly 不会往 n8n 的 Webhook 节点推送。[中文说明](README.zh-CN.md)

**한국어** — 바로 가져올 수 있는 n8n 워크플로: 무료 공개 상장 피드(계정 불필요)를 주기적으로 읽어 거래소와 키워드로 필터링한 뒤 Telegram, Discord, Slack으로 보내거나 Google Sheets에 추가합니다. 내 계정의 알림을 받으려면 HTTP Request 노드에서 API 키로 개발자 API(`GET /v1/alerts`)를 호출하십시오. Tokenearly는 n8n Webhook 노드로 푸시하지 않습니다. [한국어 설명](README.ko.md)

## Workflows

### No Tokenearly account needed

| File | Flow | Credentials needed |
|---|---|---|
| [listing-alerts-no-signup-to-telegram.json](listing-alerts-no-signup-to-telegram.json) | Schedule (every 5 min) → Settings → HTTP Request (public listings feed) → guard → Split Out → Remove Duplicates → exchange filter → keyword filter → build message → spot/futures Telegram branches, optional Discord and Google Sheets | Telegram Bot API (Discord and Sheets optional) |
| [listing-alerts-to-discord-and-slack.json](listing-alerts-to-discord-and-slack.json) | Schedule (every 5 min) → Settings → HTTP Request (public listings feed) → guard → Split Out → Remove Duplicates → exchange filter → keyword filter → build fields → green (spot) / orange (futures) Discord embeds via webhook, optional Slack incoming webhook | none (webhook URLs only) |

It reads `https://tokenearly.com/api/public/listings.json`, a free unauthenticated JSON feed of new spot and futures listings across 10+ exchanges. Start here.

The Discord and Slack variant reads the same feed and needs no n8n credential at all: paste a Discord channel webhook URL into `discord_webhook_url` in **Your settings**, and optionally set `send_to_slack` to `true` with a Slack incoming webhook URL. Spot listings arrive as green embeds, futures listings as orange ones.

Everything you may want to change sits in one **Your settings** node: which exchanges, spot or futures, a keyword filter, how far back to look, the message language, and whether to also post to Discord or append to a sheet. *Remove Duplicates* stores every `permalink` already handled, so a listing is announced once even across restarts, and a guard node ends the run quietly when the feed returns nothing.

### Your own alerts via the Developer API

No workflow file for this yet; the [recipe below](#recipe--your-alerts-via-the-developer-api) builds one from standard nodes. Tokenearly does not POST to n8n Webhook nodes (the custom Webhook channel has been retired); the workflow reads `GET /v1/alerts` with your API key. For real-time delivery outside n8n, see the stream forwarders in [stream-examples](https://github.com/tokenearly/stream-examples).

## Import steps — public feed workflow

1. In n8n open **Workflows → Add workflow → ⋯ → Import from file** and pick [listing-alerts-no-signup-to-telegram.json](listing-alerts-no-signup-to-telegram.json).
2. Add a **Telegram** credential (a bot token from [@BotFather](https://t.me/BotFather)).
3. Open **Your settings** and put your chat, group or channel ID in `telegram_chat_id`.
4. Save and **activate**. Nothing else is required — the feed needs no credential.

Everything else is optional and lives in the same **Your settings** node:

| Field | Meaning |
|---|---|
| `exchanges` | comma-separated exchange ids such as `binance,okx`; empty means all |
| `listing_type` | `spot` or `futures`; empty means both |
| `keyword` | only alert when the headline contains it, matched across all three languages; empty means no filter |
| `lookback_days` | 1–30; raise it on the first run to backfill |
| `language` | `en`, `zh` or `ko` for the message headline |
| `send_to_discord` + `discord_webhook_url` | set to `true` and paste a Discord channel webhook URL; needs no n8n credential |
| `log_to_sheet` | set to `true`, then pick a Google Sheets credential and set the spreadsheet ID on *Append to Google Sheets* |

## Recipe — your alerts via the Developer API

This reads *my alerts*: exactly what the dashboard pushes to your Bark, WeCom or Telegram, following your sources, keywords and alert language.

1. In https://tokenearly.com/dashboard create an API key under **Developer API**, and turn on the **Developer API** switch under **Global Notification Management → Channels** (without it no alerts are produced for the API).
2. In n8n create a **Header Auth** credential: name `Authorization`, value `Bearer te_live_…` (your key).
3. Build the workflow:
   - **Schedule Trigger**, every minute. REST is rate-limited per key (`X-RateLimit-*` headers, `429` with `Retry-After`), so do not poll faster than the limit allows.
   - **Code** node named `Cursor`, which remembers the last alert id between runs:
     ```js
     const s = $getWorkflowStaticData('global');
     const base = 'https://api.tokenearly.com/v1/alerts';
     return [{ json: {
       first: !s.lastAlertId,
       url: s.lastAlertId ? `${base}?after=${s.lastAlertId}&limit=200` : `${base}?limit=1`,
     } }];
     ```
   - **HTTP Request**: method `GET`, URL `{{ $json.url }}`, authentication *Generic → Header Auth* with the credential above.
   - **Code** node named `New alerts`, which saves the cursor and emits one item per alert (the first run only records where to start):
     ```js
     const s = $getWorkflowStaticData('global');
     const { alerts } = $input.first().json;
     const first = $('Cursor').first().json.first;
     if (alerts.length) s.lastAlertId = first ? alerts[0].id : alerts[alerts.length - 1].id;
     return first ? [] : alerts.map(a => ({ json: a }));
     ```
   - Your destination: a **Telegram** node, or **HTTP Request** nodes posting to a Discord channel webhook or Slack incoming webhook, with the text `{{ $json.title }}` + `{{ $json.text }}`.
4. Save and **activate**. n8n keeps workflow static data only for production (activated) executions, not for manual test runs.

With `after`, results come oldest first and the server keeps the last 7 days, so a paused workflow catches up when it resumes. A `401` means the key is missing, wrong, reset or revoked; a `403` means the account lacks API access or the IP is not on the key's allowlist.

## Field mapping — public feed

Each item of `items[]` in `listings.json` looks like this in n8n after *Split Out*:

| Field | n8n expression | Example |
|---|---|---|
| `exchange` | `{{ $json.exchange }}` | `binance` |
| `exchange_name` | `{{ $json.exchange_name }}` | `Binance` |
| `type` | `{{ $json.type }}` | `spot` or `futures` |
| `symbols` | `{{ $json.symbols.join(', ') }}` | `ARB, OP` |
| `title` | `{{ $json.title.en }}` / `.zh` / `.ko` | headline in that language |
| `published_at` | `{{ $json.published_at }}` | `2026-09-10T08:12:00Z` |
| `source_url` | `{{ $json.source_url }}` | the exchange's own announcement page |
| `permalink` | `{{ $json.permalink }}` | stable URL, used as the dedupe key |

Two more endpoints on the same feed, equally unauthenticated:

| Endpoint | What it returns |
|---|---|
| `https://tokenearly.com/api/public/exchanges.json` | the monitored exchanges, how each is collected, and 30-day listing counts |
| `https://tokenearly.com/feed/listings.xml` | the same listings as RSS 2.0 |

## Field mapping — my alerts

Each alert from `GET /v1/alerts` (after the `New alerts` node, one item per alert):

| Field | n8n expression | Example |
|---|---|---|
| `id` | `{{ $json.id }}` | 24-hex id, use it for de-duplication |
| `category` | `{{ $json.category }}` | `announcement`, `news`, `twitter`, `signal`, `price_alert`, `contract_movement` |
| `source` | `{{ $json.source.id }}` / `{{ $json.source.name }}` | `binance` / `Binance` |
| `title` | `{{ $json.title }}` | `[BINANCE]` (English and Korean) or `【币安(BINANCE)】` (Chinese) |
| `text` | `{{ $json.text }}` | the alert body exactly as sent to your channels |
| `url` | `{{ $json.url }}` | link in the alert, may be `null` |
| `created_at` | `{{ $json.created_at }}` | Unix seconds when it was sent |

The authoritative field list is the `Alert` schema in [openapi.json](https://api.tokenearly.com/v1/openapi.json) and the [My alerts guide](https://tokenearly.com/en/developers/my-alerts).

## Customising the filter

In the public-feed workflows, set `keyword` in **Your settings** to alert only when the headline contains it (matched across English, Chinese and Korean titles), and `exchanges` / `listing_type` to narrow the stream; the *Matches your exchange filter?* and *Matches your keyword filter?* nodes apply them. For the Developer API recipe, filtering is easier in the dashboard (sources and keywords), because my alerts already follow those settings; you can also add an **If** node on `{{ $json.source.id }}` or `{{ $json.category }}`.

## FAQ

**Can Tokenearly push alerts to an n8n Webhook node?** No. Tokenearly does not send alerts to user-hosted URLs; n8n reads them over the Developer API as in the recipe above. If the HTTP Request node returns `401`, check that the Header Auth value is `Bearer ` followed by the key, with exactly one space.

**Telegram returns "can't parse entities".** The template escapes `&`, `<` and `>` for HTML parse mode. If you edited the message expression, keep the `.replace(...)` chain or switch parse mode off.

**Can I use the Slack or Discord nodes instead of HTTP Request?** Yes. HTTP Request was chosen because incoming-webhook URLs need no n8n credential.

## Data source and attribution

The public feed is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It carries titles, category, timestamp, token symbols and a link to the original announcement; announcement bodies are not reproduced. Attribute as *Data by Tokenearly (https://tokenearly.com)*. Machine-readable notes for agents live at `https://tokenearly.com/llms.txt`.

## Related projects

Everything Tokenearly publishes, so you can pick the entry point that fits:

- Website: [Tokenearly](https://tokenearly.com) — real-time alerts for crypto exchange token listings, announcements, news and X activity; see the [listings timeline](https://tokenearly.com/listings) and the [public listings feed](https://tokenearly.com/api/public/listings.json) (JSON, no key).
- Python package: [tokenearly on PyPI](https://pypi.org/project/tokenearly/) ([source](https://github.com/tokenearly/tokenearly-python)) — `pip install tokenearly`; command line and Python client for the public listings feed.
- Node.js package: [tokenearly on npm](https://www.npmjs.com/package/tokenearly) ([source](https://github.com/tokenearly/tokenearly-js)) — `npm install tokenearly`; command line and Node.js client, zero dependencies.
- This template on n8n.io: [Send new token listing alerts from 10+ crypto exchanges to Telegram, Discord and Sheets](https://n8n.io/workflows/19448-send-new-token-listing-alerts-from-10-crypto-exchanges-to-telegram-discord-and-sheets/) — the public-feed workflow from this repository, ready to import.
- Stream forwarders: [stream-examples](https://github.com/tokenearly/stream-examples) — Python and Node.js programs that read the Developer API real-time stream and forward alerts to Discord, Slack, Feishu and DingTalk.
- Signal SDK: [signal-sdk](https://github.com/tokenearly/signal-sdk) — Python and TypeScript clients for pushing your own signals into Tokenearly.
- Curated list: [awesome-crypto-listing-alerts](https://github.com/tokenearly/awesome-crypto-listing-alerts) — exchange announcement pages, listing alert tools, open-source bots and research on the listing effect.
- GitHub organization: [github.com/tokenearly](https://github.com/tokenearly) — all repositories (organization profile: [.github](https://github.com/tokenearly/.github)).
- Telegram: official channel [@tokenearly_channel](https://t.me/tokenearly_channel), official bot [@tokenearly_bot](https://t.me/tokenearly_bot).

## License

MIT © Tokenearly

---

Tokenearly is a real-time crypto alert platform for exchange token listings, announcements, news and X (Twitter) activity. It monitors 10+ crypto exchanges (Binance, OKX, Bybit, Bitget, MEXC, Gate.io, HTX, KuCoin, Upbit, Bithumb and more) and 8 crypto news sources (Binance and Gate.io over the exchanges' official WebSocket streams, with no polling interval to wait out), tracks chosen X accounts at sub-second latency (as fast as 50 ms from post to detection) for posts, replies, reposts, avatar and bio changes, filters by keywords, and pushes alerts to Telegram, Bark, PushDeer, WeCom, DingTalk and Feishu in Chinese, English and Korean, with a developer API for programmatic access.
