# Stonks Releases

Public binary releases and Sparkle auto-update feed for **Stonks**, a macOS menu bar app for tracking stocks, ETFs, and crypto with real-time quotes, trailing returns, moving-average crossover streaks, and daily market-stat trends.

[Download the latest release](https://github.com/alanmarcero/StockTicker-releases/releases/latest)

![Stonks macOS menu bar app](docs/screenshots/preview.png)

## Features

- Rotating macOS menu bar ticker for major index ETFs, volatility, and sector funds, with pre-market and after-hours price moves.
- Three popover views (`Performance`, `Moving Averages`, and `Stat Trends`) with a frozen `SPY` benchmark row, clickable bidirectional column sorting, and a **Pop Out** button for keeping a resizable standalone table window open.
- Market cap, `AUM`, forward P/E, trailing returns from `2W` out to `10Y`, `52W Low`, `52W High`, and `High-D` (days since 52-week high), alongside simple (`200D`, `20W`, `200W`) and exponential (`5D`, `5W`, `5M`, `5Q`) moving averages and crossover streaks.
- 30 bundled watchlist sources across ETFs, S&P 500 GICS sectors, and themes, with single-click toggle and double-click solo.
- Tri-state moving-average and `vs SPY` filters, market cap floors, forward P/E bands, and instant symbol or company-name search.
- Daily market-stat trends logged after the close with sparklines and inline descriptions.
- Built-in Sparkle updates via **Check for Updates** in the footer.

## Install

Requires macOS 13.0 (Ventura) or later on Apple Silicon (`arm64`).

1. Download `Stonks-<version>.zip` from the [latest release](https://github.com/alanmarcero/StockTicker-releases/releases/latest).
2. Unzip the archive and drag **Stonks.app** into `/Applications`.
3. Open **Stonks** from Applications. It runs in the macOS menu bar with no Dock icon.

If macOS flags the app on first launch, open **System Settings -> Privacy & Security**, scroll down, and click **Open Anyway**.

## Auto-updates

Stonks checks [appcast.xml](appcast.xml) in this repository for signed EdDSA Sparkle updates. You can also trigger an update check manually from the popover footer using **Check for Updates**. Source code is available at [alanmarcero/StockTicker-macOS](https://github.com/alanmarcero/StockTicker-macOS).

## License

MIT
