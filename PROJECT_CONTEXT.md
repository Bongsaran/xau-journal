# Project Context: XAUUSD H1 Forward Test Journal

## 1. Purpose
Single-file Mobile-First web app (`index.html`) hosted on GitHub Pages for logging and evaluating live Forward Test trades on iPhone (Safari -> Add to Home Screen).

## 2. Trading Strategy & Constraints (DO NOT ALTER LOGIC)
- Instrument & Timeframe: XAUUSD (Cent account), H1 Breakout
- Core Rules: 10-bar breakout, EMA 200 trend filter, SL = max($4.00, 2.25 × ATR14), TP = 2.50 R:R
- Forward Test Capital: $30 USD (3,000 USC), 1% risk/trade, max 1 open position at a time
- Pip Convention (XAUUSD): 1 pip = $0.10 (so `price_diff * 10` = pips)
- Backtest Benchmarks (Reference):
  - 3-Year Cent Adjusted (-4.0 pips/trade): Adj PF 1.35 | Adj WR 36.8% | Max Equity DD 16.20%
  - Stress Test (-8.0 pips/trade on 2026 OOS): Adj PF 1.32 (alert threshold for average slippage = 8.0 pips)

## 3. Technical Guardrails
- Single self-contained `index.html` (HTML + CSS + Vanilla JS). No build tools, no npm, no bundlers — must deploy directly on GitHub Pages.
- Dark stealth mode, one-handed mobile usability on iPhone Safari (touch targets >= 44px, input `font-size >= 16px` to prevent iOS auto-zoom).
- `localStorage` only. CRITICAL: Never rename existing `localStorage` keys or break compatibility with previously saved trade objects. Always handle missing fields gracefully for older records.
