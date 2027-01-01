# Parrott Market & Policy Terminal

An adviser & client presentation tool — a Bloomberg-style market terminal for the browser — black, amber, monospace, dense panels, ticker tape and a command line. Built as a single static `index.html` (no build step), published with GitHub Pages.

**Live:** https://joshparrott.github.io/market-intelligence-terminal/

## Features

- **Command line** — type a ticker + Enter to chart it (`CBA`, `BHP`, `SPX`, `GOLD`, `BTC`, `HELP` for commands). Press `/` to jump to it.
- **Panels** — world clocks with exchange open/closed status (ASX, TSE, HKEX, LSE, NYSE), major indices (ASX 200, All Ords, S&P 500, Nasdaq, Dow, FTSE 100, Nikkei, Hang Seng, Euro Stoxx 50), ASX big names, TradingView-style stock heatmap (own treemap, ASX/US toggle, tile size = 31 Dec 2026 market-cap snapshot, colour = delayed day % change, grouped by sector, tap to chart), FX (AUD crosses, EUR/USD, USD/JPY, USD index), commodities (gold, silver, WTI, Brent, iron ore 62% Fe, copper, nat gas), crypto (BTC, ETH, SOL, XRP, ADA, DOGE in USD + AUD), AU/US bond yields, top movers, ASX heatmap, currency converter, and business news headlines.
- **Chart** — canvas line/area chart with volume bars, crosshair, 1D–5Y ranges, period high/low, 52-week range, and P/E, dividend yield, market cap and beta where the feed provides them.
- **Refresh** — every 60 seconds while the tab is visible; last-known values are cached and shown dimmed if a feed fails, never replaced with invented numbers.

## Data sources and limits

- **Quotes and charts: CNBC** quote/bars endpoints (free, no API key, CORS-enabled). Data is **delayed** — ASX quotes are not real-time, and outside ASX hours the last close is shown (day change may be unavailable until the next session). Yahoo Finance is used only as a chart fallback via a CORS proxy.
- **Crypto: CoinGecko** public API.
- **News: ABC Business / BBC Business** RSS via rss2json (rate-limited; headlines are cached between fetches).
- Iron ore is the 62% Fe CFR China futures reference and only updates on trading days.
- Exchange open/closed badges use regular session hours only — public holidays are not shown.
- Prices are indicative only and **not financial advice**. Verify before acting.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server. Note some feeds check the browser user-agent/origin, so a local `file://` open may behave differently from the hosted page.

## Legislation view

Persistent left sidebar (Watchlist tab and Markets watchlist panel removed 1 Jan 2027 at Josh's request). Legislation is a static snapshot last checked 1 Jan 2027 (Centrelink, property, super, tax, advice), featuring post-Budget CGT/negative-gearing reforms with amendment history. Verify stages at aph.gov.au before advising; refresh monthly or after each sitting week.

## Macro, Financial Markets and Client mode

Sidebar grouped Meeting / Advice areas / Markets & policy, plus a Client mode toggle. Non-Markets tabs show only their own content (no chart/indices/ticker/command line).

- **Macro** (`#macro`) — expandable submenu: Overview (Australia financial-health dial, illustrative 48/100 Mixed at 1 Jan 2027, cash rates, AU indicators, upcoming), World Economies (`#macro/world-economies`, like-for-like dashboard: IMF WEO Oct 2026 GDP/debt/current account/population in US$, OECD growth/CPI/jobless; Retail Sales dropped as not comparable), Currencies (live delayed CNBC), Global Yields (live delayed CNBC 2Y/10Y/30Y + AU vs US curve), Recession (`#macro/last-recession`, AU/US traffic-light dashboard + last-recession-by-country table). Snapshot checked 1 Jan 2027; refresh weekly.
- **Chart event annotations** (Markets) — Events toggle beside chart ranges (off by default, remembered) overlays dashed markers for 24 curated major market events (2008 Lehman to Nov 2026 AI selloff; dates checked 1 Jan 2027); tap/hover a marker for name, date and why it mattered. Weekly refresh checks for new major events to add.
- **World Map** (Markets) — 40 countries coloured by main-index return, period toggle 1D/5D/1M/1Y/5Y/10Y (1D live delayed CNBC; longer from CNBC bars, 5Y/10Y annualised), day/night terminator shading computed in-browser. Flights layer removed 1 Jan 2027 at Josh's request — do not re-add.
- **Financial Markets** — one card per country (S&P 500 for the US; Nasdaq-100/QQQ card removed 1 Jan 2027 at Josh's request — do not re-add).
- **Financial Markets** (`#financial-markets`) — good/neutral/bad verdict for each major share market's last 12 months using **total return (dividends reinvested)** via index-ETF proxies (IOZ for the S&P/ASX 200, SPY, QQQ, EWU, EWJ, EWH, FEZ, INDA, MCHI, EWC, ENZL) from Yahoo Finance dividend-adjusted history, with a dated 1 Jan 2027 seed shown if the feed is unavailable. Thresholds: good > +10%, neutral −5% to +10%, bad < −5%. Overseas returns are in USD terms.
- **Client mode** — tap "Client mode" in the sidebar or open `?client=1` (persists in localStorage). Clean light adviser-software styling with large plain-English type for screen-sharing; same data, general-information-only wording shown.

## PDF report

Header **⬇ PDF REPORT** button generates a print-ready A4 report (choose “Save as PDF” in the print dialog) in an **Adviser** or **Client** version, defaulting to the current mode. It summarises all tabs — markets snapshot, legislation, macro (all sub-pages), financial markets and news — from the data currently loaded, keeping every source/date LIVE/SNAPSHOT/ILLUSTRATIVE label, with cover, contents, page numbers and general-information disclaimers. Suggested filename: `Parrott-Market-Policy-Report-<Adviser|Client>-<date>.pdf`.

## Meeting & advice tabs (added 1 Jan 2027)

Sidebar is grouped (Meeting / Advice areas / Markets & policy) and scrolls. All tabs have the Adviser|Client switch, source/date labels, general-information disclaimers, reset, and PDF tick-box sections. Client inputs are **never persisted** to localStorage.

- **Risk Profile** (`#risk-profile`) — tolerance/capacity/knowledge questionnaire + preferences, scored to Defensive–High Growth bands with indicative allocation ranges; capacity-vs-tolerance mismatch flag. Tool only, not a licensee risk profiler substitute.
- **Centrelink** (`#centrelink`) — Age Pension estimator (assets + income tests, deeming, Rent Assistance). Services Australia rates 20 Sep 2026–19 Mar 2027, checked 1 Jan 2027; estimate only.
- **Super & Tax** (`#super-tax`) — FY2026–27 ATO reference (concessional cap $32,500, non-concessional $130,000, transfer balance cap $2.1m, SG 12%, Division 293/296, preservation age, tax rates) + headroom/bring-forward calculators.
- **Next Steps** (`#next-steps`) — action list (owner/due/status), PDFs with Agenda, share/email.
- **Strategy Paper** (`#strategy-paper`) — select strategies by scope-of-advice area, per-strategy notes, generate paper, copy plain text for Xplan, PDF/share. **Titles + original generic descriptions only** — no licensee/IWF library text is stored in this public repo.

Weekly Monday refresh also checks Centrelink indexation (20 Mar/20 Sep rates, 1 Jul free areas/deeming thresholds) and ATO super/tax thresholds.
