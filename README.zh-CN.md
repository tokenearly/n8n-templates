[English](README.md) · 简体中文 · [한국어](README.ko.md)

# Tokenearly n8n 模板

可直接导入的 [n8n](https://n8n.io) 工作流：把加密资产交易所的**上新公告**（以及资讯、X 帖子、信号、价格提醒）无需编写代码地送到 Telegram、Discord、Slack 或 Google Sheets。适合已经在使用 n8n 的交易者、社区运营人员和分析师。

分两类：

- **拉取公开接口——不需要注册任何账号。** 用定时触发器轮询一个免费只读的上新 JSON 接口，覆盖 10+ 家交易所。无需注册、无需 API key、无需 Bearer Token。想最快把上新提醒接进聊天工具，选这个。
- **通过 Tokenearly 开发者 API 读取自己的推送。** 用 HTTP Request 节点带 API Key 调 `GET https://api.tokenearly.com/v1/alerts`，取回网页已经推送给你的消息（按你设置的来源、关键词和语言）。Tokenearly 不会往 n8n 的 Webhook 节点推送，而是由工作流主动拉取。做法见下文，目前还没有现成的工作流文件。

Last updated: 2026-12-12

## 工作流

### 不需要 Tokenearly 账号

| 文件 | 流程 | 所需凭据 |
|---|---|---|
| [listing-alerts-no-signup-to-telegram.json](listing-alerts-no-signup-to-telegram.json) | 定时触发（每 5 分钟）→ 设置 → HTTP Request（公开上新接口）→ 守卫 → Split Out → Remove Duplicates → 交易所过滤 → 关键词过滤 → 组装消息 → 现货/合约分支发 Telegram，可选 Discord 与 Google Sheets | Telegram Bot API（Discord 与 Sheets 可选） |
| [listing-alerts-to-discord-and-slack.json](listing-alerts-to-discord-and-slack.json) | 定时触发（每 5 分钟）→ 设置 → HTTP Request（公开上新接口）→ 守卫 → Split Out → Remove Duplicates → 交易所过滤 → 关键词过滤 → 组装字段 → 现货（绿色）/合约（橙色）Discord 嵌入消息经 webhook 发送，可选 Slack incoming webhook | 无（仅需 webhook URL） |

它读取 `https://tokenearly.com/api/public/listings.json`——一个免鉴权的免费 JSON 接口，包含 10+ 家交易所的现货与合约上新。建议从这个模板开始。

Discord 与 Slack 版本读取同一个接口，完全不需要 n8n 凭据：在 **Your settings** 的 `discord_webhook_url` 里粘贴 Discord 频道 webhook URL，可选把 `send_to_slack` 设为 `true` 并填入 Slack incoming webhook URL。现货上新为绿色嵌入消息，合约上新为橙色。

所有你可能想改的东西都集中在一个 **Your settings** 节点里：监控哪些交易所、只要现货还是只要合约、关键词过滤、回看多少天、消息用哪种语言、以及是否同时发 Discord 或写入表格。*Remove Duplicates* 会记住已处理过的每个 `permalink`，重启也不会重复提醒；守卫节点会在接口无返回时安静结束这一轮。

### 通过开发者 API 读取自己的推送

目前还没有对应的工作流文件，可以按[下面的步骤](#做法通过开发者-api-读取自己的推送)用标准节点搭建。Tokenearly 不会向 n8n 的 Webhook 节点 POST 消息（自填 Webhook 渠道已下线），工作流用你的 API Key 读取 `GET /v1/alerts`。需要在 n8n 之外实时接收，请参考 [stream-examples](https://github.com/tokenearly/stream-examples) 里的实时流转发程序。

## 导入步骤——公开接口工作流

1. 在 n8n 中打开 **Workflows → Add workflow → ⋯ → Import from file**，选择 [listing-alerts-no-signup-to-telegram.json](listing-alerts-no-signup-to-telegram.json)。
2. 添加一个 **Telegram** 凭据（在 [@BotFather](https://t.me/BotFather) 申请 bot token）。
3. 打开 **Your settings** 节点，把你的会话、群组或频道 ID 填进 `telegram_chat_id`。
4. 保存并**激活**。到此结束——这个接口不需要任何凭据。

其余都是可选的，全部在同一个 **Your settings** 节点里：

| 字段 | 含义 |
|---|---|
| `exchanges` | 逗号分隔的交易所 id，如 `binance,okx`；留空表示全部 |
| `listing_type` | `spot` 或 `futures`；留空表示两者都要 |
| `keyword` | 只在标题含该词时提醒，三语标题一起匹配；留空表示不过滤 |
| `lookback_days` | 1–30；首次运行想回补历史就调大 |
| `language` | 消息标题用 `en`、`zh` 还是 `ko` |
| `send_to_discord` + `discord_webhook_url` | 设为 `true` 并粘贴 Discord 频道 webhook URL；不需要 n8n 凭据 |
| `log_to_sheet` | 设为 `true`，然后在 *Append to Google Sheets* 上选 Google Sheets 凭据并填表格 ID |

## 做法：通过开发者 API 读取自己的推送

读取的是「我的推送」：和网页推送到你的 Bark、企业微信、Telegram 的完全相同，按你设置的来源、关键词和通知语言。

1. 在 https://tokenearly.com/dashboard 的「开发者 API」里创建 API Key，并在「全局通知管理 → 通知渠道」打开「开发者 API」开关（关着时不会为 API 产生推送）。
2. 在 n8n 新建 **Header Auth** 凭据：名称 `Authorization`，值 `Bearer te_live_…`（你的 Key）。
3. 搭建工作流：
   - **Schedule Trigger**，每分钟一次。REST 按 Key 限频（响应头 `X-RateLimit-*`，超限返回 `429` 并带 `Retry-After`），轮询不要快于限额。
   - 名为 `Cursor` 的 **Code** 节点，在多次运行之间记住最后一条推送的 ID：
     ```js
     const s = $getWorkflowStaticData('global');
     const base = 'https://api.tokenearly.com/v1/alerts';
     return [{ json: {
       first: !s.lastAlertId,
       url: s.lastAlertId ? `${base}?after=${s.lastAlertId}&limit=200` : `${base}?limit=1`,
     } }];
     ```
   - **HTTP Request**：方法 `GET`，URL 填 `{{ $json.url }}`，认证选 *Generic → Header Auth* 并使用上面的凭据。
   - 名为 `New alerts` 的 **Code** 节点，保存游标并把每条推送拆成一个 item（第一次运行只记录起点，不转发历史）：
     ```js
     const s = $getWorkflowStaticData('global');
     const { alerts } = $input.first().json;
     const first = $('Cursor').first().json.first;
     if (alerts.length) s.lastAlertId = first ? alerts[0].id : alerts[alerts.length - 1].id;
     return first ? [] : alerts.map(a => ({ json: a }));
     ```
   - 目标节点：**Telegram** 节点，或用 **HTTP Request** 节点发到 Discord 频道 webhook、Slack incoming webhook，正文用 `{{ $json.title }}` 加 `{{ $json.text }}`。
4. 保存并**激活**。n8n 只在正式（已激活）执行中保存 workflow static data，手动测试运行不会保存。

带 `after` 时结果按时间从旧到新返回，服务端保留最近 7 天，工作流暂停后恢复会自动补上。返回 `401` 表示 Key 缺失、错误、已重置或已作废；`403` 表示账号没有 API 权限，或 IP 不在该 Key 的白名单里。

## 字段映射——公开接口

`listings.json` 的 `items[]` 每一项经 *Split Out* 后在 n8n 中形如：

| 字段 | n8n 表达式 | 示例 |
|---|---|---|
| `exchange` | `{{ $json.exchange }}` | `binance` |
| `exchange_name` | `{{ $json.exchange_name }}` | `Binance` |
| `type` | `{{ $json.type }}` | `spot` 或 `futures` |
| `symbols` | `{{ $json.symbols.join(', ') }}` | `ARB, OP` |
| `title` | `{{ $json.title.zh }}` / `.en` / `.ko` | 对应语言的标题 |
| `published_at` | `{{ $json.published_at }}` | `2026-09-10T08:12:00Z` |
| `source_url` | `{{ $json.source_url }}` | 交易所自己的公告页 |
| `permalink` | `{{ $json.permalink }}` | 固定链接，用作去重键 |

同一套接口还有两个端点，同样免鉴权：

| 端点 | 返回内容 |
|---|---|
| `https://tokenearly.com/api/public/exchanges.json` | 监控的交易所清单、各家的采集方式、近 30 天上新数 |
| `https://tokenearly.com/feed/listings.xml` | 同一份上新数据的 RSS 2.0 |

## 字段映射——我的推送

`GET /v1/alerts` 返回的每条推送（经过 `New alerts` 节点后每条一个 item）：

| 字段 | n8n 表达式 | 示例 |
|---|---|---|
| `id` | `{{ $json.id }}` | 24 位十六进制 ID，可用于去重 |
| `category` | `{{ $json.category }}` | `announcement`、`news`、`twitter`、`signal`、`price_alert`、`contract_movement` |
| `source` | `{{ $json.source.id }}` / `{{ $json.source.name }}` | `binance` / `Binance` |
| `title` | `{{ $json.title }}` | 中文为 `【币安(BINANCE)】`，英文和韩文为 `[BINANCE]` |
| `text` | `{{ $json.text }}` | 与推送到你各渠道的正文完全相同 |
| `url` | `{{ $json.url }}` | 推送里的链接，可能为 `null` |
| `created_at` | `{{ $json.created_at }}` | 发送时间，Unix 秒 |

字段以 [openapi.json](https://api.tokenearly.com/v1/openapi.json) 中的 `Alert` 定义和[我的推送文档](https://tokenearly.com/developers/my-alerts)为准。

## 自定义过滤规则

公开接口工作流里，在 **Your settings** 中设置 `keyword` 只提醒标题包含该词的上新（同时匹配中英韩三种标题），用 `exchanges` / `listing_type` 缩小范围；由 *Matches your exchange filter?* 和 *Matches your keyword filter?* 两个节点执行。开发者 API 的做法里，过滤放在网页上设置更简单（来源和关键词），我的推送本身就按这些设置生成；也可以加一个 **If** 节点按 `{{ $json.source.id }}` 或 `{{ $json.category }}` 判断。

## 常见问题

**Tokenearly 能把推送发到 n8n 的 Webhook 节点吗？** 不能。Tokenearly 不会向用户自建的网址推送，n8n 按上面的做法通过开发者 API 读取。HTTP Request 节点返回 `401` 时，检查 Header Auth 的值是否为 `Bearer ` 加 Key，中间只有一个空格。

**Telegram 返回 "can't parse entities"。** 模板已针对 HTML 解析模式转义了 `&`、`<` 和 `>`。如果你修改过消息表达式，请保留 `.replace(...)` 链式调用，或关闭解析模式。

**能否用 Slack 或 Discord 节点代替 HTTP Request？** 可以。选择 HTTP Request 是因为 incoming webhook URL 不需要 n8n 凭据。

## 数据来源与署名

公开接口以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 发布，包含标题、分类、时间、代币代码与原文链接，不转载公告正文。署名方式：*Data by Tokenearly (https://tokenearly.com)*。面向程序与 AI 代理的说明见 `https://tokenearly.com/llms.txt`。

## 相关项目

Tokenearly 公开的全部资产，按需选择入口：

- 网站：[Tokenearly](https://tokenearly.com) —— 加密资产交易所上新公告、资讯与推特动态的实时提醒；另见[上新时间线](https://tokenearly.com/listings)与[公开上新接口](https://tokenearly.com/api/public/listings.json)（JSON，无需密钥）。
- Python 包：[PyPI 上的 tokenearly](https://pypi.org/project/tokenearly/)（[源码](https://github.com/tokenearly/tokenearly-python)）—— `pip install tokenearly`，读取公开上新接口的命令行与 Python 客户端。
- Node.js 包：[npm 上的 tokenearly](https://www.npmjs.com/package/tokenearly)（[源码](https://github.com/tokenearly/tokenearly-js)）—— `npm install tokenearly`，零依赖的命令行与 Node.js 客户端。
- n8n.io 上的本模板：[将 10+ 家交易所的新币上线提醒发送到 Telegram、Discord 和 Google Sheets](https://n8n.io/workflows/19448-send-new-token-listing-alerts-from-10-crypto-exchanges-to-telegram-discord-and-sheets/) —— 本仓库的公开接口工作流，可直接导入。
- 实时流转发示例：[stream-examples](https://github.com/tokenearly/stream-examples) —— 读取开发者 API 实时流、把推送转发到 Discord、Slack、飞书、钉钉的 Python 与 Node.js 程序。
- 信号 SDK：[signal-sdk](https://github.com/tokenearly/signal-sdk) —— 把你自己的信号推送进 Tokenearly 的 Python 与 TypeScript 客户端。
- 资源清单：[awesome-crypto-listing-alerts](https://github.com/tokenearly/awesome-crypto-listing-alerts) —— 交易所官方公告页、上新提醒工具、开源机器人与上新效应研究的精选清单。
- GitHub 组织：[github.com/tokenearly](https://github.com/tokenearly) —— 全部仓库（组织主页：[.github](https://github.com/tokenearly/.github)）。
- Telegram：官方频道 [@tokenearly_channel](https://t.me/tokenearly_channel)，官方机器人 [@tokenearly_bot](https://t.me/tokenearly_bot)。

## 许可证

MIT © Tokenearly

---

Tokenearly（斥候）是加密资产交易所上新公告、资讯与推特动态的实时监控推送平台：监控 Binance、OKX、Bybit、Bitget、MEXC、Gate.io、HTX、KuCoin、Upbit、Bithumb 等 10+ 家交易所公告与 8 个新闻源（币安与 Gate.io 经交易所官方 WebSocket 实时接收，无轮询等待，其余高频轮询），亚秒级（从发布到检测最快 50 毫秒）监控指定推特账号的推文、回复、转推、头像与简介变更，按关键词过滤，推送到 Telegram、Bark、PushDeer、企业微信、钉钉、飞书，支持中英韩三语，并提供开发者 API 供程序接入。
