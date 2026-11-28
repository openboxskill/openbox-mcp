# OpenBox MCP: China Futures & Options Data

[中文说明](#中文说明)

A hosted MCP server for **China futures and exchange-listed options** (SHFE, INE, DCE, CZCE, GFEX, CFFEX). Connect it to Claude, Cursor, Cherry Studio or any MCP client and ask in plain language: how rich is silver implied volatility right now, where are the gamma walls on soybean meal, which options saw unusual flow today.

- **Endpoint:** `https://api.openboxskill.cn/mcp` (Streamable HTTP)
- **Auth:** `Authorization: Bearer obk_...` personal token
- **Free quota:** 1,000 calls per day per token
- **Website / docs:** https://www.openboxskill.com/guide/mcp/

## Get a token

1. Sign in at https://www.openboxskill.com (email verification code, no password).
2. Open **我的 (Profile) → API 密钥 (API keys)** and create a token. It starts with `obk_` and is shown once.

## Connect

**Claude Desktop** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "openbox": {
      "type": "http",
      "url": "https://api.openboxskill.cn/mcp",
      "headers": {
        "Authorization": "Bearer obk_your_token"
      }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http openbox https://api.openboxskill.cn/mcp \
  --header "Authorization: Bearer obk_your_token"
```

**Cursor / Cherry Studio / others:** add a Streamable HTTP server with the same URL and `Authorization` header.

## Tools (27)

| Area | Tools |
| --- | --- |
| Field guide | `openbox_agent_guide` (units, definitions, common pitfalls; call it first) |
| Lookup | `openbox_resolve_subject`, `openbox_market_catalog` |
| Real-time quotes and candles | `openbox_rt_quotes`, `openbox_rt_klines` (1m/5m/15m/1h/daily), `openbox_rt_foreign_quotes` (delayed LME/COMEX/CME references) |
| Option chains and volatility | `openbox_rt_option_chain` (IV and Black-76 greeks), `openbox_rt_vol` (ATM IV, 25-delta skew, IV percentile and rank, term slope, realized vol), `openbox_rt_vol_intraday`, `openbox_option_chain`, `openbox_option_analytics`, `openbox_option_history`, `openbox_atm_vol_window`, `openbox_skew_divergence` |
| Gamma exposure | `openbox_option_gex`, `openbox_option_gex_image` (SVG) |
| Flow and positioning | `openbox_rt_flow`, `openbox_rt_alerts`, `openbox_option_flow`, `openbox_option_oi_change`, `openbox_seat_rankings` (exchange member position rankings) |
| Fundamentals and news | `openbox_rt_warehouse` (warehouse receipts), `openbox_rt_news` (7x24 news flash), `openbox_rt_event_stats` (historical base rates after daily events) |
| Analysis | `openbox_rt_setup` (cross-market radar), `openbox_rt_mtf` (multi-timeframe state), `openbox_rt_strategy_replay` (replay multi-leg option strategies on daily closes) |

Ratios such as IV and skew are returned as decimals (`0.372` = 37.2%). Each response carries freshness fields (`stale`, `asof`); check them before relying on a value outside trading hours.

## Example prompts

- "What is the silver (AG) near-month ATM IV and its one-year percentile?"
- "Show the soybean meal (M) option chain for the 2701 expiry with greeks."
- "Which underlyings have the largest option block trades today?"
- "Replay a short strangle on methanol 2701 over the last month."

## Notes

- Data is for research and reference only and is not investment advice.
- This repository contains documentation and registry metadata only. The server is hosted; there is nothing to install.
- Issues and feature requests: open a GitHub issue.

---

## 中文说明

开合（OpenBox）提供的托管 MCP 服务，覆盖**国内期货和期货期权、股指期权**（上期所、能源中心、大商所、郑商所、广期所、中金所）。接入 Claude、Cursor、Cherry Studio 等客户端后，可以直接用中文问：白银隐波现在什么分位、豆粕期权的 Gamma 墙在哪、今天哪些期权出了大单。

- 地址：`https://api.openboxskill.cn/mcp`（Streamable HTTP）
- 鉴权：请求头 `Authorization: Bearer obk_...`
- 免费额度：每个 token 每天 1000 次
- 申请 token：登录 https://www.openboxskill.com（邮箱验证码），在「我的 → API 密钥」里签发，明文只显示一次
- 详细教程：https://www.openboxskill.com/guide/mcp/

工具共 27 个：实时报价和 K 线、期权链与希腊值、平值隐波与分位、25Delta 偏度、期限结构、实际波动率、GEX、期权大单和异动、会员持仓排名、仓单、财经快讯、事件统计、多周期状态、机会雷达和多腿策略回放。比率字段一律是小数（0.372 = 37.2%）。

数据仅供研究参考，不构成投资建议。
