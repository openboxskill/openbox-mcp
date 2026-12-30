# OpenBox MCP: China Futures, Options & A-Share Data

[中文说明](#中文说明)

A hosted MCP server for **China futures and exchange-listed options** (SHFE, INE, DCE, CZCE, GFEX, CFFEX) and **A-share stocks, broad indices and ETFs**. Connect it to Claude, Cursor, Cherry Studio or any MCP client and ask in plain language: how rich is silver implied volatility right now, where are the gamma walls on soybean meal, what is the IF futures basis versus CSI 300, which stocks hit limit-up today.

- **Endpoint:** `https://api.openboxskill.cn/mcp` (Streamable HTTP)
- **Auth:** `Authorization: Bearer obk_...` personal token
- **Quota:** free accounts 1,000 points per day; members at most 100,000 points in any 30 consecutive days (at most 20,000 per day; rolling window, renewals do not reset it); the 7-day trial at most 20,000 points in any 7 days. Shared by all tokens of an account. When the quota runs out, points packs (¥10 per 10,000 points, never expire) are used next
- **Membership tools:** 41 of the 79 tools require an active membership: `openbox_rt_etf_option_chain`, `openbox_option_analytics`, `openbox_option_history`, `openbox_option_gex`, `openbox_option_gex_image`, `openbox_seat_rankings`, `openbox_option_flow`, `openbox_atm_vol_window`, `openbox_skew_divergence`, `openbox_option_oi_change`, `openbox_rt_vol`, `openbox_rt_vol_intraday`, `openbox_rt_gex_history`, `openbox_rt_mtf`, `openbox_rt_strategy_replay`, `openbox_rt_flow`, `openbox_rt_alerts`, `openbox_rt_strategy`, `openbox_rt_risk`, `openbox_rt_protect`, `openbox_rt_pitfalls`, `openbox_rt_screen`, `openbox_rt_recap`, `openbox_rt_chain`, `openbox_rt_margin`, `openbox_rt_spread`, `openbox_rt_relations`, `openbox_rt_factors`, `openbox_rt_connectedness`, `openbox_rt_datahealth`, `openbox_rt_weekly_fundamentals`, `openbox_stock_institution`, `openbox_stock_limit_observer`, `openbox_stock_hot_tags`, `openbox_stock_sector_observer`, `openbox_stock_capital_board`, `openbox_stock_screen`, `openbox_stock_peers`, `openbox_stock_risk`, `openbox_stock_signal_stats`, `openbox_macro_event`. A free token gets HTTP 403 `member_required` for these; `openbox_brief` is free for `kind=today`, `stock_market`, `stock`, `sector` and `index`, and membership for the other kinds. Every tool carries `_meta.requiredTier` in `tools/list`. Plans: https://www.openboxskill.com/pricing
- **Billing:** most successful tool calls cost 1 point; heavy tools cost 2/3/5 points as shown in each tool's `_meta.cost` (5: `openbox_rt_etf_option_chain`, `openbox_option_chain`, `openbox_rt_option_chain`, `openbox_rt_klines`, `openbox_rt_vol_intraday`; 3: `openbox_rt_screen`; 2: `openbox_option_gex`, `openbox_rt_gex_history`, `openbox_rt_vol`, `openbox_rt_warehouse`). Failed calls are refunded. Handshakes, `tools/list`, prompts, the field guide (`openbox_agent_guide`), `openbox_account_status` and member-only `openbox_rt_datahealth` are not billed. `openbox_account_status` returns today's usage and remaining quota; per-tool usage is also shown under Profile → API & MCP. The website's Ask feature draws on the same points (20 per answered question)
- **Rate protection:** 120 requests per minute per account and at most 20 tool calls per JSON-RPC batch (HTTP 429 with `Retry-After`; this does not consume daily quota)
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

## Tools (79)

| Area | Tools |
| --- | --- |
| One call per question | `openbox_brief`: pick a `kind` by what the user asks — `today` (what to watch today), `product` (how is silver doing / can I go long), `why` (why did it move), `contract` (is this option expensive), `idea` (a view plus budget and max loss → sized strategies), `position` (risk of my holdings), `postmarket` (recap and how today's signals played out), `stock_market` (A-share breadth, indices, industry ranking, index-futures basis; members also get the limit-up ladder, active boards, the day's dragon-tiger list, market-wide margin financing and industry/concept money flow), `stock` (one stock by code or name: quote and valuation, trend, intraday, fundamentals, industry and concept membership, ETFs holding it, recent announcement titles, lock-up expiries, major-shareholder and executive trades; members also get limit history, institutional holdings, money flow and dragon-tiger seats), `sector` (an A-share board such as 白酒 or 半导体: change today / 5d / 20d, rank among peers and how the rank moved, breadth, amount vs the prior 5 days, heavyweights, board money flow for members; without a name, industry rotation across the market), `index` (a broad index itself — 上证指数/深证成指/创业板指/科创50 etc.: spot quote, daily trend and range position, market breadth and industry strength), `index_link` (index spot, index-futures basis and index-option IV side by side). Returns computed facts, the evidence in reading order, and the caveats that must be passed on |
| Field guide, account and lookup | `openbox_agent_guide` (units, definitions, common pitfalls, error codes; call it first), `openbox_account_status` (tier, quota window, usage), `openbox_resolve_subject` (futures/options in `data`, A-share matches in `stock_matches`), `openbox_market_catalog` |
| Real-time quotes and candles | `openbox_rt_quotes` (one contract, a batch of up to 300, or an underlying), `openbox_rt_klines` (1m/5m/15m/1h/daily), `openbox_rt_option_chain` (futures and index options, IV and Black-76 greeks), `openbox_rt_etf_option_chain` (Shanghai and Shenzhen ETF options, membership), `openbox_option_chain`, `openbox_rt_foreign_quotes` (delayed LME/COMEX/CME references) |
| Volatility | `openbox_rt_vol` (ATM IV, 25-delta skew, IV percentile and rank, term slope, realized vol), `openbox_rt_vol_intraday`, `openbox_rt_screen` (screen option underlyings by vol conditions; `scope=futures` screens all futures products by daily RSI/MACD/KDJ/MA/Bollinger on each main contract), `openbox_option_analytics`, `openbox_option_history`, `openbox_atm_vol_window`, `openbox_skew_divergence` |
| Gamma exposure, flow and positioning | `openbox_option_gex`, `openbox_option_gex_image` (SVG), `openbox_rt_gex_history` (daily or 30-minute GEX regime history since 2018; descriptive, not a timing signal), `openbox_option_oi_change`, `openbox_seat_rankings` (exchange member position rankings), `openbox_rt_flow`, `openbox_option_flow`, `openbox_rt_alerts` |
| Fundamentals, news and calendar | `openbox_rt_warehouse` (warehouse receipts), `openbox_rt_weekly_fundamentals` (membership: weekly inventory/supply/profit/trade/demand changes per commodity with cross-product rankings and a transparent supply-demand marginal score; without an underlying, the market-wide weekly recap; report-date industry data published 1-3 days later, not point-in-time for backtests; the score describes the week, it does not predict prices), `openbox_rt_news` (7x24 news flash), `openbox_rt_event_stats` (historical base rates after daily events), `openbox_rt_calendar` (option expiries, futures last trading days), `openbox_macro_calendar` (global macro release calendar in Beijing time: central banks, CPI, payrolls, EIA/USDA, China NBS; actual/forecast/previous are null when not published), `openbox_macro_event` (membership: structured reading of one released event, with per-underlying direction and confidence; informational, not advice) |
| Industry chain and spreads | `openbox_rt_chain` (upstream/downstream/substitutes and on-chain margins for a product; `covered=false` when not curated), `openbox_rt_margin` (on-screen industry margins and ratios: same-month value, historical percentile, regression-calibrated coefficients), `openbox_rt_spread` (calendar spreads, inter-commodity spreads and ratios with historical percentile), `openbox_rt_relations` (residual correlation after removing the commodity index, stability, lead-lag), `openbox_rt_factors` (cross-sectional carry, basis-momentum, momentum and spot basis with long-short backtest evidence), `openbox_rt_connectedness` (Diebold-Yilmaz sector spillover index), `openbox_rt_balance` (USDA PSD supply/demand balance sheets: China, world and main producers; free) |
| Signals and recap | `openbox_rt_setup` (cross-market radar), `openbox_rt_mtf` (multi-timeframe state), `openbox_rt_recap` (one-call market recap) |
| Strategy and risk | `openbox_rt_strategy` (multi-leg cost, greeks, payoff, scenarios, margin, fees, limit-move stress), `openbox_rt_risk` (portfolio risk across underlyings), `openbox_rt_protect` (membership: pick a protective option structure for a futures position — ATM / 25-delta / collar with premium, limit-move stress before vs after, worst case at expiry), `openbox_rt_pitfalls` (membership: pre-trade factual risk checks — one-sided quotes, spread cost, month mismatch, roll distortion, expiry and holiday gaps), `openbox_rt_strategy_replay` (replay on daily closes) |
| Data status | `openbox_rt_datahealth` (freshness of each data feed; membership) |
| A-share stocks | `openbox_stock_search` (code/name/industry lookup), `openbox_stock_quotes` (latest quotes, up to 200 codes), `openbox_stock_bars` (daily qfq/hfq/none), `openbox_stock_adjustments` (corporate-action adjustment events and geometric qfq/hfq factors derived from the exchange previous close; gfq anchors the latest bar at 1, ghfq the first), `openbox_stock_intraday` (minute path), `openbox_stock_fundamentals` (quarterly + earnings forecast), `openbox_stock_sectors` (industry/concept membership), `openbox_stock_institution` (membership: institutional holdings by type and change, top-10 float holders, shareholder counts, fund holders, margin financing, main-force money flow estimate, dragon-tiger list incl. institutional seats, block trades, institutional surveys; without a code, the latest-day market rankings), `openbox_stock_technicals` (daily MA/MACD/KDJ/RSI/Bollinger/bias/range/volume state for one stock), `openbox_stock_screen` (membership: screen all A-shares by valuation, financials and daily technicals, filter by industry/concept/board), `openbox_stock_peers` (membership: valuation, profitability, growth and size rank within the industry), `openbox_stock_valuation` (PE TTM / PB percentile in the stock's own history; financials from 2024Q1, so only one to two years), `openbox_stock_risk` (membership: beta and correlation to CSI 300/SSE 50/CSI 500/CSI 1000, volatility split, max drawdown, index-futures hedge lots for a position value), `openbox_stock_signal_stats` (membership: what happened 5/10/20 days after each technical signal on this stock since 2019-11, vs its own baseline, CSI 300 and the whole market), `openbox_stock_events` (upcoming lock-up expiries, statutory report deadlines, recent key announcements and earnings forecasts; without a code, the market-wide lock-up ranking) |
| A-share market picture | `openbox_stock_breadth` (advance/decline), `openbox_stock_limit_pool` (limit-up/down pools with streak counts), `openbox_stock_limit_observer` (membership: limit-up history and next-day outcomes), `openbox_stock_hot_tags` (membership: limit-up, streak, volume-surge tags), `openbox_stock_sector_observer` (membership: industry/concept boards: list, detail, events), `openbox_stock_capital_board` (membership: core broad-ETF capital flow), `openbox_stock_boards` (board performance, ranking and rotation computed from member stocks) |
| Indices and ETFs | `openbox_index_catalog`, `openbox_index_quotes` (verified CSI/CNI realtime), `openbox_index_daily`, `openbox_index_basis` (IF/IH/IC/IM basis vs spot, annualized, calendar spreads), `openbox_etf_catalog`, `openbox_etf_snapshot`, `openbox_etf_daily`, `openbox_etf_relations` |


The service also exposes machine-readable catalog metadata on every tool: `_meta.category` is the stable English group key and `_meta.categoryLabel` is the Chinese group name shown on the websites. The canonical groups are `base`, `futures_options`, `stocks`, `indices_etfs`, `volatility`, `positioning_flow`, `fundamentals_calendar`, `industry_spreads`, `signals_recap`, `strategy_risk` and `data_health`; `_meta.cost` is the per-call point cost.

All tools are read-only: they query and calculate, and none can place orders.

Ratios such as IV and skew are returned as decimals (`0.372` = 37.2%), while `chg_pct`/`basis_pct` on stocks and indices are percents (`1.5` = +1.5%). Stock quote `volume` is in shares and `amount` in yuan; daily-bar `volume` is in lots (100 shares). Check freshness before relying on a value outside trading hours; field names differ by tool family: real-time tools carry `market_state`, `pricing_mode` (`live` / `session_close_snapshot` / `eod_snapshot`), `realtime` and `realtime_age_s`; option analytics carry `asof`, `stale`, `quality`, `model_version`; stocks, indices and ETFs carry `quote_time`, `source` and `status`.

Errors inside tool results use one shape: `{"error": {"code", "message", "status", "retryable", "retry_after", "details"}}` with codes `invalid_params`, `not_found`, `member_required`, `rate_limited`, `upstream_unavailable`. Missing data (null fields with a reason) and stale data are not errors.

**Prompts:** `today`, `product`, `why`, `contract`, `idea`, `position`, `postmarket`, `stock_market`, `stock`, `sector`, `index`, `index_link` — the same workflows as `openbox_brief`, for clients that support MCP prompts.

Members can call `openbox_rt_etf_option_chain` for nine Shanghai and Shenzhen ETFs. For the January 2027 chain on 510050, pass `{"underlying":"510050","expiry":"2701"}`. Omit `day` and `slot` for the latest published sample. To reproduce the 11:29 Beijing-time sample on 30 December 2026, add `"day":"2026-12-30","slot":"1129"`. Adjusted contracts carry their own strike and contract unit. Each row includes best bid and ask prices and sizes, IV and Greeks. Check `asof`, `market_state` and `stale` before using it. A successful lookup costs 5 points. Denied, empty and failed queries cost 0.

For a commodity option buyer's review, call `openbox_brief` with `{"kind":"buyers","question":"Which commodity options should buyers review this session?"}`. Members pay 1 point for a successful brief. Follow its `buyer_workflow` to check the trading session, the same-expiry future and the individual option's spread and cost per contract. Follow-up tool calls are billed at their own rates.

## Example prompts

- "What is the silver (AG) near-month ATM IV and its one-year percentile?"
- "Show the soybean meal (M) option chain for the 2701 expiry with greeks."
- "Which underlyings have the largest option block trades today?" *(membership)*
- "Replay a short strangle on methanol 2701 over the last month." *(membership)*
- "Buy one ag2701 10000 call and sell one 11000 call: cost, greeks and max loss?" *(membership)*
- "Which underlyings have IV percentile above 80 and positive carry?" *(membership)*
- "What is the IF main-contract basis versus CSI 300, annualized?"
- "Which stocks are in today's limit-up pool, and how many consecutive boards?"
- "Get Kweichow Moutai's latest quote, daily bars and fundamentals."

## Notes

- Data is provided for research and reference only. It is not investment advice and makes no promise of returns. Signals and statistics describe what happened in the past and do not predict future prices.
- This is a hosted, commercial service. The server source code is not open source; this repository contains only documentation and registry metadata, and the MIT license applies to those files only. There is nothing to install.
- Issues and feature requests: open a GitHub issue.

---

## 中文说明

开合（OpenBox）提供的托管 MCP 服务，覆盖**国内期货和期货期权、股指期权**（上期所、能源中心、大商所、郑商所、广期所、中金所）以及 **A 股股票、宽基指数和 ETF**。接入 Claude、Cursor、Cherry Studio 等客户端后，可以直接用中文问：白银隐波现在什么分位、豆粕期权的 Gamma 墙在哪、IF 对沪深300 的基差多少、今天涨停池里哪些票连板最多。

- 地址：`https://api.openboxskill.cn/mcp`（Streamable HTTP）
- 鉴权：请求头 `Authorization: Bearer obk_...`
- 额度：免费账号每天 1000 积分；会员任意连续 30 天最多 10 万积分（单日最多 2 万，滚动计算，续费不清零）；7 天试用任意 7 天最多 2 万积分；多个 token 共用；额度用完后扣积分包（¥10 = 1 万积分，不过期）
- 会员工具：79 个工具里有 41 个需要会员（名单见上方 Membership tools），免费 token 调用会返回 403 `member_required`；`openbox_brief` 的今日概览、A 股盘面、个股研判、A 股板块免费，其余问题需要会员；开通见 https://www.openboxskill.com/pricing
- 计费：多数工具每次成功调用计 1 积分，重工具按 tools/list 的 `_meta.cost` 计 2/3/5 积分（5：ETF 期权链/期权链/rt期权链/rt K线/rt分钟隐波；3：rt筛选；2：GEX/GEX 历史/rt波动率/rt仓单），失败调用退回；连接握手、获取工具列表、读口径手册、查账户状态（`openbox_account_status`）和会员专用的 `openbox_rt_datahealth` 不计。个人中心 → API 与 MCP 可看今日按工具的积分和调用次数；网站「问一问」用同一份积分（给出回答每次 20 积分）
- 频率保护：每个账号每分钟 120 次请求、每批最多 20 个工具调用，超了返回 429，不扣每日额度
- 申请 token：登录 https://www.openboxskill.com（邮箱验证码），在「我的 → API 密钥」里签发，明文只显示一次
- 详细教程：https://www.openboxskill.com/guide/mcp/

沪深九只 ETF 的期权链使用 `openbox_rt_etf_option_chain`。查 510050 的 2701 到期月，传 `{"underlying":"510050","expiry":"2701"}` 即取最新采样。复查北京时间 2026 年 12 月 30 日 11:29 的同一帧，可再传 `"day":"2026-12-30","slot":"1129"`。调整合约按逐行的实际行权价和合约单位读取。每份合约带买卖一档价量、IV 和希腊值，使用时核对 `asof`、`market_state` 和 `stale`。会员成功查询每次 5 积分，权限拒绝、空链或失败计 0 积分。

商品期权买方可调用 `openbox_brief`，参数示例为 `{"kind":"buyers","question":"本时段哪些商品期权值得买方复核？"}`。会员成功查询整包计 1 积分。按返回的 `buyer_workflow` 核对交易时段、同月期货走势，再看具体合约的买卖价差和一手成本。后续调用按各工具单价计量。

工具共 79 个，全部只读。`openbox_brief` 是问答整包，一个问题一次调用：今天看什么、某品种怎么样、为什么涨跌、某张期权贵不贵、有看法要组合（可带预算和最多亏多少）、持仓风险、盘后复盘、A 股盘面（会员另有涨停连板梯队、活跃板块、当天龙虎榜、全市场融资融券、行业和概念资金流）、个股研判（含近期公告标题、限售解禁、大股东和董监高增减持，会员另有涨跌停记录、机构持仓、资金流、龙虎榜营业部席位）、A 股板块涨跌和轮动（会员另有板块资金流）、指数与股指期货期权联动；返回已算好的事实、依据和必须转述的提醒。其余细粒度工具：实时报价和 K 线、外盘参考价、期权链与希腊值、平值隐波与分位、25Delta 偏度、期限结构、实际波动率、按条件筛品种（期权按隐波、期货按日线 RSI/MACD/KDJ/均线/布林）、GEX 和 GEX 历史（2018 年起按天或每 30 分钟，描述指标、不作择时）、期权大单和异动、会员持仓排名、仓单、周度基本面盘点（会员：各品种库存/产量开工/利润/进出口/需求的周变化和跨品种排名，周报口径、非时点数据）、产业链与盘面利润分位、跨期和跨品种价差、品种关联度、截面因子板、板块联动、USDA 供需平衡表、财经快讯、事件统计、到期日历、全球宏观数据发布日历和已公布事件的解读（解读需会员）、多周期状态、机会雷达、盘面复盘、多腿组合测算、持仓风险、期货持仓配期权保护、记前避坑体检和策略回放；A 股部分有股票搜索、行情、日 K、复权因子与分红送转事件（按交易所昨收推几何因子，gfq 最新根锚定 1、ghfq 首根锚定 1）、日线技术指标、条件选股和同业对比（会员）、估值历史分位、beta 与股指期货对冲手数和回撤（会员）、技术信号事后胜率（会员）、解禁和财报截止日等事件日历、分时、财报和业绩预告、行业概念、机构持仓与资金（会员：机构持仓变化、十大流通股东、股东户数、融资融券、主力资金流估算、龙虎榜机构席位、大宗交易、机构调研）、涨跌家数、涨停池、热门标记（会员）、涨停观察和板块观察（会员）、核心宽基 ETF 资金看板（会员）、板块涨跌排名和轮动、宽基指数行情和日 K、股指期货基差、ETF 目录/快照/日 K/关联。期货期权的比率字段是小数（0.372 = 37.2%），股票指数的 chg_pct、basis_pct 是百分数（1.5 = +1.5%）；股票行情 volume 是股、日 K volume 是手，金额都是元。

本服务为托管的商业服务，服务端代码不开源；本仓库只有说明文档和登记信息，MIT 许可只适用于这些文件。

数据仅供研究参考，不构成投资建议，不承诺任何收益。信号和统计描述的是过去发生的情况，不预示未来价格。
