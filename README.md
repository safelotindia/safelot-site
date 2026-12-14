# SafeLot: how many lots fit your money

Type the money in your trading account. SafeLot shows, in rupees and points:

- how many lots you can trade so one bad trade stays small
- how many bad trades in a row your money survives
- your daily stop, the charges on every trade, and what it takes to win back a loss
- your growth ladder: when to add the next lot, and when to step back down

**Two tools:** Index options (NIFTY, BANKNIFTY, SENSEX) on the main page, and Shares / Stocks (`stocks.html`): type your money and the share price to see how many shares are safe, where to exit, and what leverage does to your account.

Works in English, हिंदी and ગુજરાતી. One page, free, no sign-up. Nothing you type leaves your phone.

Guides for new traders: `en/`, `hi/`, `gu/` folders.

**Not advice.** SafeLot never recommends any stock, option or trade. Derivatives trading carries high risk.

Licence: PolyForm Noncommercial 1.0.0 (free for personal use; commercial use needs a licence). See LICENSE.

## Pages (13 Dec 2026)
- `global.html` — position size calculator for any market (futures, forex, options, stocks), English.
- `en|hi|gu/lots-for-<amount>.html` — "how many lots with ₹X" answers for 8 amounts.
- `en|hi|gu/how-safelot-calculates.html` — every formula, its limits and sources.
- Calculators accept `?cap=50000&lot=30&lang=hi` to open with numbers filled in.
- Generators: `tools/gen_guides.py`, `tools/gen_money.py` (run gen_money.py; it regenerates everything + sitemap). Check: `tools/check_site.py`.
