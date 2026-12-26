# ai-price-mcp

水獭 AI 订阅比价 MCP Server —— 让 AI 助手直接查询 ChatGPT、Claude、Gemini、Grok、Cursor 等主流 AI 订阅的渠道实盘行情。

数据源自[水獭比价站（shuita.xyz）](https://shuita.xyz)，覆盖 160+ 家核验店铺与 80+ 种细分规格。

## 快速接入

### Claude Desktop

在 `claude_desktop_config.json` 中加入：

```json
{
  "mcpServers": {
    "ai-price": {
      "command": "npx",
      "args": ["-y", "ai-price-mcp"]
    }
  }
}
```

### Cursor / Windsurf / 其他 MCP 客户端

```bash
npx -y ai-price-mcp
```

## 工具列表

| 工具名 | 作用 | 提问示例 |
| :--- | :--- | :--- |
| `search_products` | 按关键词检索产品与价格区间（支持中英文与俗称） | 「Claude Pro 现在最低多少钱」 |
| `get_lowest_price` | 查询单品可买最低价、来自哪家店与规格说明 | 查询 `gpt_plus_short` 的实盘底价 |
| `get_offers` | 列出精选前 3 低价店铺：到手价、手续费 / USDT 付款提示、库存状态与店铺链接 | 「Plus 直充哪家最便宜」 |
| `get_price_trend` | 近 7 天可买最低价走势与涨跌幅（完整 30 天走势见详情页） | 「Claude Pro 最近涨了还是跌了」 |
| `list_shops` | 查看在售商品数前 10 家代表收录店铺，可按平台筛选 | 「列出在售商品最多的 10 家发卡店」 |
| `list_all_products` | 浏览全站收录品类与行情 | 「目前覆盖了哪些 AI 订阅产品」 |
| `get_site_stats` | 查看全站收录规模与更新时间 | 「一共收录了多少家店和商品」 |

## 数据口径

- **现货实价**：所有对外报价均为巡检所得的**店内核验价**，剔除群聊引流虚标；「可买最低价」优先取公开有货店铺的最低实价，与站点商品页口径一致。MCP 返回每个产品的精选前 3 低价店铺、近 7 天走势与前 10 家代表店铺，完整全量实时报价请访问主站对应详情页。
- **到手价**：价格为最优到手价（人民币标价 + 支付手续费，或更便宜时的 USDT 到手价，并附人民币对照价）。
- **结构化输出**：每个工具同时返回文本与 `structuredContent`（带 outputSchema），方便程序化处理。
- **零配置运行**：1.6.0 起按需拉取 `shuita.xyz` 公开行情摘要，本地缓存 5 分钟，无需申请任何 API Key；建议始终使用最新版。
- **接入指南**：完整说明参见 [shuita.xyz/mcp](https://shuita.xyz/mcp)。

## 许可

MIT
