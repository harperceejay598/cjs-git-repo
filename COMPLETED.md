# COMPLETED - Market Maker Stale Quote Causes

## Top 5 Causes Most Likely to Produce Recurring, Detectable Mispricing in 15‑min BTC Binary

1. **Quote Refresh Cadence & Timing** – Fixed or poorly tuned `order_refresh_time` (e.g., 60‑s, 1‑s) causes quotes to remain stale after price moves; sub‑100 ms cancel/replace loops are required.

2. **Latency Arbitrage / Stale Quote Picking Off** – Information delay between venue updates and quote cancellation; market makers are picked off when they cannot cancel within ~10‑50 ms.

3. **Inventory Skew & Risk Limits** – One‑sided fills create inventory imbalance; makers widen or pull quotes when the heavy side hits caps, leading to stale quotes.

4. **Volatility & Time‑to‑Expiry Input Errors** – Using stale realized vol, wrong TTL (hours vs minutes), or mis‑reading bracket boundaries inflates volatility input, mispricing near‑strike contracts.

5. **Data‑Feed Gaps & Sequence Gaps** – Missed or delayed messages, reconnect delays, and GC pauses leave the order book stale; market makers quote based on outdated data.

## Key Supporting Findings
- Hummingbot `order_refresh_time` and `max_order_age` must be tuned to <100 ms for reliable cancel‑replace; longer intervals cause stale quotes.
- Polymarket and Kalshi require sub‑100 ms cancel/replace latency; a 500 ms taker delay means makers must cancel within ~100 ms.
- Binary options suffer extreme pin risk near expiry; mis‑priced vol or TTL leads to systematic overpricing.
- Off‑peak/weekend liquidity is thin; market makers widen spreads or pull quotes, increasing stale‑quote exposure.
- Multi‑maker quote stacking and quote‑fade phenomena cause one side to be left on top of the other, creating stale quotes.

## Sources
- Cube Exchange latency arbitrage analysis (https://www.cube.exchange/what-is/latency-arbitrage)
- Hummingbot market‑making config (https://hummingbot.org/strategies/v1-strategies/pure-market-making/)
- Polymarket bot latency arbitrage case study (https://predik.io/en/blog/bot-trading-polymarket-exploit-latencia-arbitraje-en)
- Kalshi API changelog (https://docs.kalshi.com/changelog)
- Avellaneda‑Stoikov market‑making literature (https://hummingbot.org/strategies/v1-strategies/avellaneda-market-making/)
- Bitcoin market session liquidity studies (https://markitel.com/blog/bitcoin-sessions-liquidity)

## Immediate Action
- Reduce `order_refresh_time` to ≤ 100 ms and set `max_order_age` ≤ 100 ms.
- Implement sub‑100 ms cancel‑replace loops (e.g., using WebSocket + rapid REST cancel).
- Add inventory‑skew monitoring and automatic quote widening/pulling when skew exceeds thresholds.
- Validate TTL units (minutes, not hours) and volatility look‑back windows before pricing.
- Deploy feed‑gap detection and automatic resynchronization (snapshot + delta replay) for all market‑data feeds.