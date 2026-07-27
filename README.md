# ◈ MARKET.SYS — Live Crypto Dashboard

A single-file, self-contained **live cryptocurrency dashboard** with a futuristic black-and-silver "terminal" aesthetic. No build step, no dependencies, no API key required — just open `index.html` in a browser.

Live data comes from the free [CoinGecko API](https://www.coingecko.com/en/api). All of your settings, holdings, alerts and history are stored locally in your browser (`localStorage`) — nothing is sent anywhere.

## Features

- **Live prices** for the top 12 / 25 / 50 coins, auto-refreshing (30s – 5m, adjustable) with a scrolling ticker tape and a latency readout.
- **Market Heatmap** — a treemap where tile size = market cap and colour = 24h move.
- **Candlestick charts** (1D / 7D / 30D) in the per-coin detail panel, plus 24h high/low, all-time high and supply.
- **Portfolio tracking** with **cost-basis P&L**, an allocation donut, a value-history chart and CSV export.
- **Compare** the normalised 7-day performance of your starred coins on one chart.
- **Market Sentiment** Fear ↔ Greed gauge computed from market breadth.
- **Price alerts** with on-screen toast, sound and browser notifications.
- **Market Pulse** alerts on big single-refresh moves.
- **Command palette** (`Ctrl`/`Cmd`+`K`), full keyboard shortcuts, watchlist, multi-currency (USD/EUR/GBP/JPY).
- Three themes — **Obsidian** (pure-black OLED), **Onyx**, **Silver** — and a fullscreen focus mode.
- **Backup & restore** all your data to a JSON file, and an optional CoinGecko Demo API key to raise rate limits.

## Usage

Open `index.html` in any modern browser. That's it.

For GitHub Pages: enable Pages on this repo (Settings → Pages → deploy from `main` / root) and it will be served at `https://<user>.github.io/<repo>/`.

## Keyboard shortcuts

`Ctrl/Cmd+K` command palette · `/` search · `P` portfolio · `C` compare · `V` view · `R` refresh · `T` theme · `W` watchlist · `F` fullscreen · `S` settings · `Esc` close.

## License

MIT — do whatever you like.
