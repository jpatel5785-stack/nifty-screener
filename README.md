# Nifty Screener — Jigar Intraday Magic Stock Scanner

4 NSE stock screeners over the Nifty 500 universe (Nifty 50 / Next 50 / Midcap 150 / Smallcap 250), with an Index-wise filter on every page:

- **screener-1 (JIGAR INTRADAY MAGIC STOCK SCANNER)** — MF/UTI QoQ up, Close > Upper Bollinger (20,2), Close > 20, Volume > 2.5L, Day gain > 3%
- **screener-2 (FII AND DII INVESTMENT STOCK)** — FII% > 2 and rising QoQ, MF/UTI% > 1.5 and rising QoQ
- **screener-3 (Near All Time High Breakout)** — Close within 25% of 10Y high, ROCE > 10%, Mkt cap 500–50,000 Cr, Monthly RSI(14) >= 65
- **screener-4 (Intraday Sell)** — Below EMA 5/10/20/50, High < Prev Close, Volume > 10L, Close > 50

Live site: https://jpatel5785-stack.github.io/nifty-screener/

Note: this GitHub Pages copy is a static snapshot. For always-fresh live data and working chart candles, run `server.py` locally (see fetch_live.py).
