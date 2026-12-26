<p align="center">
  <a href="https://shuita.xyz"><img src="assets/logo-400.png" width="96" height="96" alt="水獭 shuita.xyz logo"></a>
</p>

<h1 align="center">shuita-ai-price</h1>

<p align="center">
  <b>AI subscription price comparison for AI assistants: MCP server + Agent Skill</b><br>
  ChatGPT Plus / Pro · Claude Pro / Max · Gemini · Grok · Cursor · Codex · API relays<br>
  <b>AI 订阅比价 MCP 与 Skill</b>：让 Claude、Cursor、Codex 等 AI 助手直接查询 AI 会员的渠道实时价格
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/ai-price-mcp"><img src="https://img.shields.io/npm/v/ai-price-mcp?label=npm&color=cb3837" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/ai-price-mcp"><img src="https://img.shields.io/npm/dm/ai-price-mcp?color=cb3837" alt="npm downloads"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=xyz.shuita"><img src="https://img.shields.io/badge/MCP%20Registry-xyz.shuita%2Fai--price-1f6feb" alt="Official MCP Registry"></a>
  <a href="https://toolsdk-ai.github.io/toolsdk-mcp-registry/#ai-price-mcp"><img src="https://badges.toolsdk.ai/badge/ai-price-mcp" alt="ToolSDK MCP Registry"></a>
  <a href="https://glama.ai/mcp/servers/gm365/shuita-ai-price"><img src="https://glama.ai/mcp/servers/gm365/shuita-ai-price/badges/score.svg" alt="Glama MCP Score"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license"></a>
</p>

<p align="center"><a href="#english">English</a> · <a href="#中文说明">中文</a> · <a href="https://shuita.xyz">shuita.xyz</a> · <a href="https://shuita.xyz/mcp">MCP docs</a></p>

---

## English

**shuita-ai-price** connects AI assistants to [水獭 shuita.xyz](https://shuita.xyz), a price tracker for AI subscriptions and accounts sold through Chinese card shops (发卡网), independent stores and Telegram bots. Ask your assistant *"What's the cheapest ChatGPT Plus top-up right now?"* and it answers with verified in-stock prices, the shop that has them, and when each price was last checked.

- <!-- stats:en:start -->**256 verified shops · 28854 in-stock listings · 70+ products** (refreshed daily; `get_site_stats` returns live numbers).<!-- stats:en:end -->
- **Updated hourly.** Every shop is scanned in full at least twice a day (Liandong shops every 3 hours), and the top-ranked offers for each product are rechecked every hour.
- **Verified prices, not ads.** Prices come from the shops' own storefronts and count only in-stock items. Telegram broadcast prices are shown separately and marked unverified.
- **The price you actually pay.** CNY price including the cheapest Alipay / WeChat payment fee, plus a separate USDT price when paying in crypto is cheaper.
- **Daily price snapshot** of the main products is in the [中文 section](#每日行情快照) below (CNY, refreshed every morning).
- **No API key, read-only.** Version 1.6.0 reads public summary feeds from shuita.xyz (5-minute cache) and sends no user data.

### Quick start

Requires Node.js 18+.

| Client | Install |
| :--- | :--- |
| Claude Code | `claude mcp add ai-price -- npx -y ai-price-mcp` |
| Codex CLI | `codex mcp add ai-price -- npx -y ai-price-mcp` |
| Gemini CLI | `gemini mcp add ai-price npx -y ai-price-mcp` |
| Claude Desktop · Cursor · Windsurf · Cline | add the JSON below to the client's MCP config |
| VS Code (Copilot) | `.vscode/mcp.json` → `{"servers":{"ai-price":{"type":"stdio","command":"npx","args":["-y","ai-price-mcp"]}}}` |

```json
{
  "mcpServers": {
    "ai-price": { "command": "npx", "args": ["-y", "ai-price-mcp"] }
  }
}
```

Instructions for agent-assisted installs are in [`llms-install.md`](llms-install.md). The Agent Skill lives in [`skills/shuita-ai-price/`](skills/shuita-ai-price): copy it into `~/.claude/skills/`, or run `npx skills add gm365/shuita-ai-price`. It teaches the assistant how to read product specs and quote prices responsibly, and falls back to <https://shuita.xyz/llms.txt> when the MCP server isn't installed.

### Tools

| Tool | Input | Returns |
| :--- | :--- | :--- |
| `search_products` | keyword (English, Chinese or slang, e.g. "克劳德") | matching products with SKU, verified price range and shop count |
| `get_lowest_price` | `sku` | lowest in-stock price, which shop has it, price range, product page |
| `get_offers` | `sku`, optional `limit` (1–3), `include_out_of_stock` | top-3 verified offers: landed price incl. fees / USDT mode, stock status, shop link & full-list URL |
| `get_price_trend` | `sku` | 7-day daily low, change %, period high/low (full 30-day chart on product page) |
| `list_shops` | optional `limit` (1–10), `platform` | top-10 representative shops ranked by listing count |
| `list_all_products` | sort by `price` / `hits` / `merchants` | the full product catalog |
| `get_site_stats` | — | shop, bot, product and listing counts; last update time |

Every tool returns readable Chinese text plus `structuredContent` (typed JSON) for agents. Prices are in CNY (¥).

### Data scope (1.6.0+)

Version 1.6.0 focuses on lightweight summary responses for AI assistants: top-3 verified offers per SKU, 7-day lowest-price trends, and top-10 representative shops, each with direct links to the full real-time comparison pages on `shuita.xyz`. Local 5-minute cache; no API key required. Always use the latest package.

### Example

> **You:** Which shop has the cheapest ChatGPT Plus top-up?
>
> **`get_offers("gpt_plus_topup", limit: 3)`**
> ```text
> 🏪 Plus 月付直充（gpt_plus_topup）共 103 家店铺报价，前 3 家（有货优先，按人民币到手价排序）：
> 1. 02Ai — ¥105（库存 30，57 分钟前核验）
> 2. AI批发站 — ¥105.34（库存 1，58 分钟前核验）
> 3. APIHub订阅批发站 — ¥105.34（库存 26，57 分钟前核验）
> 🔗 全部报价：https://shuita.xyz/sku/gpt_plus_topup
> ```

---

## 中文说明

**shuita-ai-price** 是 [水獭 shuita.xyz](https://shuita.xyz) 的官方 MCP 服务与 Agent Skill。水獭追踪 ChatGPT、Claude、Gemini、Grok、Cursor 等 AI 订阅与账号在发卡网、独立小铺和 Telegram 发卡 Bot 上的渠道行情。装好之后直接问 AI 助手「Claude Pro 现在最低多少钱」「Plus 直充哪家最便宜」，它会给出**有现货的店内实价**、最低价来自哪家店，以及这条报价是多久前核验的。

*注：本站与会议转写工具 Otter.ai（中文常译「水獭 AI」）无关。*

### 和自己搜群、搜店比

| | 水獭 MCP | 自己搜群 / 搜店 |
| :--- | :--- | :--- |
| 价格来源 | 店铺前台货架实价，只算有货 | 群发广告价，常是引流虚标 |
| 价格口径 | 人民币到手价（标价 + 最便宜的支付宝 / 微信手续费），USDT 更便宜时另列 | 标价，结算时才看到手续费 |
| 覆盖范围 | <!-- stats:zh:start -->256 家店铺、28854 件在售商品、70+ 种产品<!-- stats:zh:end --> | 看到哪家算哪家 |
| 时效 | 每小时更新，每条报价标明「N 分钟前核验」 | 不知道价格是不是过期了 |
| 历史走势 | 近 7 天每日可买最低价摘要（详情页含 30 天完整走势） | 无 |

### 快速开始

需要 Node.js 18 及以上，开箱即用，无需 API Key。

```bash
# Claude Code
claude mcp add ai-price -- npx -y ai-price-mcp

# Codex CLI
codex mcp add ai-price -- npx -y ai-price-mcp
```

Claude Desktop、Cursor、Windsurf、Cline 等客户端，把下面这段写进 MCP 配置文件：

```json
{
  "mcpServers": {
    "ai-price": { "command": "npx", "args": ["-y", "ai-price-mcp"] }
  }
}
```

**安装 Skill**（以 Claude Code 为例）：

```bash
git clone https://github.com/gm365/shuita-ai-price.git
cp -R shuita-ai-price/skills/shuita-ai-price ~/.claude/skills/
```

MCP 负责查数据，Skill 负责解读：规格差异、报价口径和风险提示。两者一起装效果最好；只装 Skill 时，它会改读 <https://shuita.xyz/llms.txt>。

### 可以这样问

- 「Claude Pro 现在最低多少钱？多少家店有货？」
- 「ChatGPT Plus 直充哪家店最便宜？手续费算进去了吗？」
- 「Plus 直充和成品号、短效号差在哪？该买哪种？」
- 「Grok Heavy 官方价和渠道价差多少？」
- 「最近一个月 Plus 的价格是涨还是跌？现在是低点吗？」
- 「用 USDT 付款买 Claude Max 20X 能便宜多少？」
- 「有哪些 API 中转站？价格区间是多少？」

### 每日行情快照

<!-- snapshot:start -->
数据时间：2026-12-26 15:34（北京时间），每天自动从 [shuita.xyz/llms.txt](https://shuita.xyz/llms.txt) 刷新。只作量级参考，实时价格以 MCP 返回或商品页为准。「低至」是公开有货店铺里的最低人民币到手价；同一产品的低价往往对应短效、拼车或短质保等不同规格。

| 产品 | SKU | 低至 | 店内最高 | 在售店铺 | 美区官方月价 |
| :--- | :--- | ---: | ---: | ---: | ---: |
| [ChatGPT Plus 月付直充](https://shuita.xyz/sku/gpt_plus_topup) | `gpt_plus_topup` | ¥92.7 | ¥168 | 202 | $20 |
| [ChatGPT Plus 月付成品号（GPT 成品号）](https://shuita.xyz/sku/gpt_plus_month) | `gpt_plus_month` | ¥51 | ¥153.47 | 111 | $20 |
| [ChatGPT Go 订阅充值](https://shuita.xyz/sku/gpt_go) | `gpt_go` | ¥26 | ¥78 | 111 | $8 |
| [ChatGPT Pro 100 账号](https://shuita.xyz/sku/gpt_pro_5x) | `gpt_pro_5x` | ¥580 | ¥799 | 189 | $100 |
| [ChatGPT Pro 200 账号](https://shuita.xyz/sku/gpt_pro_20x) | `gpt_pro_20x` | ¥960 | ¥1606.25 | 186 | $200 |
| [ChatGPT Pro 500 账号](https://shuita.xyz/sku/gpt_pro_500) | `gpt_pro_500` | ¥2266 | ¥3990.22 | 145 | — |
| [ChatGPT Plus 短效账号（GPT 日抛号）](https://shuita.xyz/sku/gpt_plus_short) | `gpt_plus_short` | ¥5.2 | ¥86.52 | 85 | — |
| [ChatGPT Team Business 正规席位](https://shuita.xyz/sku/gpt_team_seat) | `gpt_team_seat` | ¥33.99 | ¥206 | 37 | $25 |
| [ChatGPT Team 5X 非轮转账号](https://shuita.xyz/sku/gpt_team_nonrotation) | `gpt_team_nonrotation` | ¥37.93 | ¥98.88 | 39 | — |
| [ChatGPT Team 5X 轮换短时席位](https://shuita.xyz/sku/gpt_team_rotation) | `gpt_team_rotation` | ¥46.13 | ¥88.84 | 21 | — |
| [ChatGPT Team 10X 车位](https://shuita.xyz/sku/gpt_team_10x) | `gpt_team_10x` | ¥17.43 | ¥133.9 | 45 | — |
| [OpenAI Codex 额度充值](https://shuita.xyz/sku/codex_credit) | `codex_credit` | ¥28.31 | ¥747.99 | 89 | — |
| [Claude Pro 会员直充与自助卡密](https://shuita.xyz/sku/claude_pro) | `claude_pro` | ¥138.97 | ¥317.24 | 50 | $20 |
| [Claude Max 5X 会员直充与代充](https://shuita.xyz/sku/claude_5x) | `claude_5x` | ¥754.56 | ¥1345.94 | 66 | $100 |
| [Claude Max 20X 会员直充与代充](https://shuita.xyz/sku/claude_20x) | `claude_20x` | ¥1498.65 | ¥2412.98 | 58 | $200 |
| [Claude Team 6.25X 高级席位（$125 档）](https://shuita.xyz/sku/claude_team) | `claude_team` | ¥1091.8 | ¥1470.04 | 23 | $125 |
| [Claude KYC 身份认证代过服务](https://shuita.xyz/sku/claude_kyc) | `claude_kyc` | ¥11.33 | ¥298.7 | 65 | — |
| [Gemini Pro 正规月卡直充与代充](https://shuita.xyz/sku/gemini_pro) | `gemini_pro` | ¥87.87 | ¥407.2 | 119 | $19.99 |
| [Gemini Ultra 5x（$100 档）独享月卡与代充](https://shuita.xyz/sku/gemini_ultra) | `gemini_ultra` | ¥414.87 | ¥1004.87 | 109 | $99.99 |
| [Google Antigravity 反重力 Pro 成品号](https://shuita.xyz/sku/antigravity) | `antigravity` | ¥89.33 | ¥242.87 | 24 | — |
| [SuperGrok / Grok Premium 会员](https://shuita.xyz/sku/grok_super) | `grok_super` | ¥60.5 | ¥339.9 | 86 | $30 |
| [SuperGrok 15x 会员](https://shuita.xyz/sku/grok_super_15x) | `grok_super_15x` | ¥413.79 | ¥1028.97 | 79 | — |
| [SuperGrok Heavy / Grok Ultra 会员](https://shuita.xyz/sku/grok_heavy) | `grok_heavy` | ¥1270 | ¥2160 | 76 | $300 |
| [Cursor Pro 会员账号](https://shuita.xyz/sku/cursor_pro) | `cursor_pro` | ¥35.69 | ¥210 | 8 | — |
| [Cursor Ultra 会员账号](https://shuita.xyz/sku/cursor_ultra) | `cursor_ultra` | ¥947.6 | ¥1454.88 | 14 | — |
| [Muse AI 成品号（Muse 账号购买）](https://shuita.xyz/sku/muse_account) | `muse_account` | ¥0.22 | ¥30.8 | 88 | — |
| [ChatGPT Team 短效账号](https://shuita.xyz/sku/gpt_team_short) | `gpt_team_short` | ¥7.18 | ¥43 | 21 | — |
| [ChatGPT Plus 共享拼车](https://shuita.xyz/sku/gpt_plus_shared) | `gpt_plus_shared` | ¥32.86 | ¥83.69 | 14 | — |
| [ChatGPT Plus 半价直充](https://shuita.xyz/sku/gpt_plus_topup_half) | `gpt_plus_topup_half` | ¥56 | ¥82.16 | 51 | — |
| [ChatGPT Team Business 管理员母号](https://shuita.xyz/sku/gpt_team_admin) | `gpt_team_admin` | ¥87.34 | ¥1399 | 36 | — |
| [ChatGPT Pro 短质保成品号](https://shuita.xyz/sku/gpt_pro_short) | `gpt_pro_short` | ¥572 | ¥2060 | 29 | — |
| [ChatGPT OpenAI Cyber 安全认证与已过认证成品号](https://shuita.xyz/sku/gpt_cyber) | `gpt_cyber` | ¥1110 | ¥3172.4 | 13 | — |
| [ChatGPT Plus 年卡账号](https://shuita.xyz/sku/gpt_plus_year) | `gpt_plus_year` | ¥1280 | ¥1850.4 | 51 | — |
| [Claude 已过 KYC 普号成品（不含会员）](https://shuita.xyz/sku/claude_kyc_account) | `claude_kyc_account` | ¥90.64 | ¥188 | 37 | — |
| [Claude Pro 免 KYC / 过K 满月成品号](https://shuita.xyz/sku/claude_pro_account) | `claude_pro_account` | ¥210 | ¥588.02 | 71 | $20 |
| [Claude Max 5X 免 KYC / 过K 满月成品号](https://shuita.xyz/sku/claude_5x_account) | `claude_5x_account` | ¥1116.5 | ¥1497.52 | 29 | $100 |
| [Claude Max 20X / Ultra 免 KYC 满月成品号](https://shuita.xyz/sku/claude_20x_account) | `claude_20x_account` | ¥1752.74 | ¥2960.64 | 39 | $200 |
| [Claude Mac mini 海外独享主机托管月卡](https://shuita.xyz/sku/claude_mac_mini) | `claude_mac_mini` | ¥2183.6 | ¥2832.5 | 8 | — |
| [Gemini / 反重力单次扫码与二次验证代过服务](https://shuita.xyz/sku/gemini_verify) | `gemini_verify` | ¥8.03 | ¥52.39 | 65 | — |
| [短效 / 无反重力 Gemini Pro 成品号与促销链接](https://shuita.xyz/sku/gemini_pro_short) | `gemini_pro_short` | ¥26 | ¥360 | 43 | — |
| [Gemini AI Plus 月付会员（Google 400GB）](https://shuita.xyz/sku/gemini_plus) | `gemini_plus` | ¥38.11 | ¥89 | 20 | — |
| [Gemini 学生认证（谷歌 Google AI 学生优惠）](https://shuita.xyz/sku/gemini_student) | `gemini_student` | ¥55.52 | ¥150 | 22 | — |
| [Gemini Ultra 家庭组席位](https://shuita.xyz/sku/gemini_ultra_family) | `gemini_ultra_family` | ¥305.7 | ¥533.54 | 9 | — |
| [Gemini Ultra 20x（$200 档）独享月卡与代充](https://shuita.xyz/sku/gemini_ultra_20x) | `gemini_ultra_20x` | ¥600 | ¥1696.2 | 102 | $199.99 |
| [Gemini Pro 12 个月官方正价年卡](https://shuita.xyz/sku/gemini_pro_year) | `gemini_pro_year` | ¥1225.7 | ¥1438.91 | 12 | — |
| [Google Antigravity 反重力白号 / 资格普号](https://shuita.xyz/sku/antigravity_free) | `antigravity_free` | ¥12 | ¥92.7 | 68 | — |
| [SuperGrok 短效周卡账号](https://shuita.xyz/sku/grok_short) | `grok_short` | ¥1.13 | ¥114.07 | 31 | — |
| [Grok Plus 会员](https://shuita.xyz/sku/grok_plus) | `grok_plus` | ¥25 | ¥98 | 86 | — |
| [SuperGrok Heavy / Grok Ultra 短质保月卡成品](https://shuita.xyz/sku/grok_heavy_short) | `grok_heavy_short` | ¥574.74 | ¥1004.25 | 30 | — |
| [Cursor 接码收码号](https://shuita.xyz/sku/cursor_otp) | `cursor_otp` | ¥0.55 | ¥16.75 | 30 | — |
| [Muse AI 单次邀请助力 10 亿词元](https://shuita.xyz/sku/muse_boost_1b) | `muse_boost_1b` | ¥0.08 | ¥1.83 | 30 | — |
| [PayPal / WhatsApp 等平台接码号](https://shuita.xyz/sku/other_otp) | `other_otp` | ¥0.11 | ¥108.15 | 27 | — |
| [Gmail / 谷歌邮箱与谷歌账号成品号](https://shuita.xyz/sku/gmail_account) | `gmail_account` | ¥0.37 | ¥56.86 | 109 | — |
| [Google 谷歌接码收码号](https://shuita.xyz/sku/google_otp) | `google_otp` | ¥0.55 | ¥16.48 | 47 | — |
| [Kiro 普号低价账号](https://shuita.xyz/sku/kiro_free) | `kiro_free` | ¥0.62 | ¥1.54 | 9 | — |
| [Meta / Muse 接码收码号](https://shuita.xyz/sku/meta_otp) | `meta_otp` | ¥1.03 | ¥16.26 | 35 | — |
| [Muse AI 30 次拉满 300 亿词元](https://shuita.xyz/sku/muse_boost_30b) | `muse_boost_30b` | ¥2.04 | ¥23.13 | 26 | — |
| [Adobe Express Premium 年卡订阅](https://shuita.xyz/sku/adobe_express) | `adobe_express` | ¥2.1 | ¥5.18 | 14 | — |
| [Notion AI 商业版会员](https://shuita.xyz/sku/notion_ai) | `notion_ai` | ¥5.5 | ¥409.43 | 25 | — |
| [CapCut Pro 会员账号（支持 Seedance）](https://shuita.xyz/sku/capcut_pro) | `capcut_pro` | ¥13.6 | ¥30.63 | 31 | — |
| [Figma 教育认证专业版](https://shuita.xyz/sku/figma) | `figma` | ¥38 | ¥91.55 | 12 | — |
| [Kling 可灵 AI 国际版会员账号](https://shuita.xyz/sku/kling) | `kling` | ¥38.5 | ¥329.27 | 13 | — |
| [美国 .edu 教育邮箱成品号与租用](https://shuita.xyz/sku/edu_mail) | `edu_mail` | ¥41.12 | ¥189 | 12 | — |
| [海外实体 SIM 卡（giffgaff 等）](https://shuita.xyz/sku/sim_card) | `sim_card` | ¥55.52 | ¥193.13 | 10 | — |
| [苹果 iTunes 礼品卡充值卡](https://shuita.xyz/sku/apple_gift_card) | `apple_gift_card` | ¥81.42 | ¥110.21 | 8 | — |
| [Telegram Premium 会员](https://shuita.xyz/sku/tg_premium) | `tg_premium` | ¥88.8 | ¥138 | 8 | — |
| [Kiro Pro 会员账号](https://shuita.xyz/sku/kiro_pro) | `kiro_pro` | ¥97.85 | ¥288.4 | 24 | $20 |
| [即梦 Dreamina 会员积分号](https://shuita.xyz/sku/dreamina) | `dreamina` | ¥149.5 | ¥498 | 27 | — |
| [Runway AI 会员充值](https://shuita.xyz/sku/runwayml) | `runwayml` | ¥206 | ¥721 | 14 | — |
| [Kiro 5000 / 1 万积分高配与企业号](https://shuita.xyz/sku/kiro_high) | `kiro_high` | ¥566.5 | ¥1812.8 | 11 | — |
<!-- snapshot:end -->

全部 73 种产品可以调用 `list_all_products`，或访问 [shuita.xyz](https://shuita.xyz)。每月的价格变化见[月度价格报告（含 CSV 下载）](https://shuita.xyz/reports)。

### MCP 工具一览

| 工具名 | 作用 |
| :--- | :--- |
| `search_products` | 按关键词检索产品（支持中英文与俗称，如「克劳德」「反重力」），返回 SKU、店内价格区间与在售店铺数 |
| `get_lowest_price` | 按 SKU 查询可买最低价、最低价来自哪家店与详情链接 |
| `get_offers` | 按 SKU 列出精选前 3 低价店铺：到手价、手续费 / USDT 付款提示、库存状态与店铺链接 |
| `get_price_trend` | 按 SKU 查询近 7 天每日可买最低价走势与涨跌幅（完整 30 天见详情页） |
| `list_shops` | 查看在售商品数前 10 家代表收录店铺，可按平台筛选 |
| `list_all_products` | 按价格、广告热度或在售店铺数浏览全站品类 |
| `get_site_stats` | 查看全站收录店铺数、商品总数及最近更新时间 |

### 规格速查：同一个产品为什么差几倍价

| 说法 | 含义 | 要留意 |
| :--- | :--- | :--- |
| 直充 | 把会员开通到你自己的账号上 | 需提供账号信息，看清质保条款 |
| 代充 | 商家登录你的账号代为开通 | 账号要交给对方操作 |
| 成品号 | 商家注册好并开通会员的账号 | 是否独享、质保几天 |
| 短效 / 日抛 | 几小时到几天就失效 | 价格最低，基本不售后 |
| 拼车 / 车位 | 多人共用一个账号或 Team 席位 | 轮转车会定时踢人，「炸车」时全员失效 |
| 质保首登 | 只保证第一次能登录 | 之后掉会员一般不赔 |
| 卡密 / CDK | 一串兑换码，自己去指定页面兑换 | 是否需要绑卡、是否限区 |
| API 中转站 | 第三方转售的 API 调用额度 | 不是官方账号，注意倍率换算 |

完整术语见[《AI 卡网术语释义》](https://shuita.xyz/guide/ai-card-shop-glossary)。

### 选购指南

- [AI 订阅价格对照表：官方基准价、低价区与渠道价构成](https://shuita.xyz/guide/official-vs-channel-prices)
- [ChatGPT 订阅梯度全解析：Go、Plus、Pro 与 Team](https://shuita.xyz/guide/chatgpt-plan-guide)
- [ChatGPT Plus 采购形态辨析：直充、成品号、短效号与团队拼车](https://shuita.xyz/guide/chatgpt-plus-buying-options)
- [Claude 订阅梯度与采购指南：Pro、Max 5x、Max 20x](https://shuita.xyz/guide/claude-plan-guide)
- [Google Gemini 选购与家庭组机制](https://shuita.xyz/guide/gemini-plan-guide)
- [编程向 AI 订阅横向选型：Codex、Claude Code、Cursor 与 Antigravity](https://shuita.xyz/guide/coding-tools-subscription)
- [API 中转站与包月订阅解析](https://shuita.xyz/guide/api-relay-vs-subscription)
- [AI 订阅选购核验清单：履约类型、质保边界与维权留证](https://shuita.xyz/guide/ai-subscription-buying-checklist)

### 数据口径

- **可买最低价**：只统计公开有货店铺的店内实价并取最低值，与商品页「低至」一致。Telegram 群发价单独标为「广告宣称价」，不参与排序。
- **到手价**：人民币付款的到手价（标价 + 该店人民币渠道里最便宜的支付手续费）。用 USDT 付更便宜时另给 USDT 价，只收 USDT 的店标「仅支持 USDT」。
- **更新频率**：每天至少两轮全量巡检（北京时间约 8:30、20:30），链动小铺 6:00–0:00 每 3 小时一轮，各商品排名靠前的报价每小时复查。每条报价附核验时间。
- **数据摘要（1.6.0+）**：MCP 返回每个 SKU 精选前 3 低价店铺、近 7 天价格走势与前 10 家代表店铺，本地缓存 5 分钟；完整全量实时报价与 30 天走势可从返回链接直达主站详情页。建议始终使用最新版。
- **中立性**：MCP 的报价只按库存和价格排序。网站上的推荐位单独标「赞助」，不进入 MCP 的排序，见[透明度说明](https://shuita.xyz/disclosure)。

### 常见问题

**需要注册或 API Key 吗？** 不需要。MCP 只读取公开数据，不上传任何用户信息。

**数据多久更新一次？** 每小时。`get_site_stats` 返回最近一次更新时间，`get_offers` 的每条报价都带核验时间。

**价格为什么和店里看到的不一样？** 水獭显示的是含手续费的到手价，而且可能是几十分钟前核验的。下单前请以店铺页面为准。

**能帮我下单吗？** 不能。水獭只提供客观行情与规格解读，不代客下单，也不为特定店铺背书。

**我是店主，怎么收录？** 在 <https://shuita.xyz/submit> 免费申请，审核通过后价格与库存自动更新。

### 相关链接

| 入口 | 地址 |
| :--- | :--- |
| 官方网站 | <https://shuita.xyz> |
| ChatGPT 比价专区 | <https://shuita.xyz/c/gpt> |
| Claude 比价专区 | <https://shuita.xyz/c/claude> |
| Gemini 比价专区 | <https://shuita.xyz/c/gemini> |
| AI 中转站价格榜 | <https://shuita.xyz/relay> |
| AI 中转站实测 MCP（`ai-relay-mcp`） | <https://github.com/gm365/shuita-ai-relay>（`npx -y ai-relay-mcp` · `xyz.shuita/ai-relay`） |
| VS Code 中转站检测插件（RelayBench） | <https://github.com/gm365/relay-bench-vscode>（[在线版 /bench](https://shuita.xyz/bench)） |
| 浏览器比价扩展 | <https://shuita.xyz/extension> |
| MCP 接入文档 | <https://shuita.xyz/mcp> |
| AI 站点摘要 | <https://shuita.xyz/llms.txt> |
| 月度价格报告（含 CSV） | <https://shuita.xyz/reports> |
| Hugging Face 数据集 | <https://huggingface.co/datasets/shuita-xyz/ai-subscription-prices> |
| Kaggle 数据集 | <https://www.kaggle.com/datasets/shuitaxyz/ai-subscription-prices> |
| 购买避坑指南 | <https://shuita.xyz/guides> |
| npm 包 | <https://www.npmjs.com/package/ai-price-mcp> |
| 官方 MCP Registry | `xyz.shuita/ai-price` |

### 许可与引用

- 本仓库代码与 `SKILL.md` 采用 [MIT 许可](LICENSE)。
- 站点行情数据与原创文章归水獭所有：欢迎 AI 助手检索、摘要与引用（请署名「水獭 shuita.xyz」并附原文链接）；请勿整站镜像或批量抓取用于模型训练。

问题反馈或建议请提交 [Issue](https://github.com/gm365/shuita-ai-price/issues)。

## License

MIT for the code and the skill. Site data and articles are © shuita.xyz; citing with attribution is welcome, bulk scraping for model training is not.
