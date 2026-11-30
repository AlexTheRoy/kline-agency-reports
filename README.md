# The Kline Agency Reporting Site

Static client reporting site for The Kline Agency (GOAL account #899), deployed on Vercel.

## Structure

- `index.html`: hub with Campaign Reports and Website & Research sections
- Campaign Reports (11-30-26 edition, data through Nov 30, 2026; since launch Apr 21 through Nov 30):
  - `Kline-Campaign-Overview-Since-Launch-11-30-26.html`: all four campaigns, quote funnels and lead marketplace shown separately
  - `Kline-Auto-Campaign-Performance-Since-Launch-11-30-26.html`: Auto quote funnel (ran Apr 21 to Aug 25)
  - `Kline-Home-Campaign-Performance-Since-Launch-11-30-26.html`: Home quote funnel (ran Apr 21 to Aug 25)
  - `Kline-Lead-Marketplace-Performance-11-30-26.html`: Auto (LM) and Home (LM), Aug 25 through Nov 30, by month
  - `Kline-Inbound-Call-Review-11-30-26.html`
  - `Kline-Most-Valuable-Prospect-11-30-26.html`: Auto and Home shopper attributes that hold the most binds, since launch (GOAL Analytics; quote funnels only)
  - `Kline-Monthly-Sales-by-Source-11-30-26.html`
  - `Kline-Source-ZIP-Sales-11-30-26.html` and `Kline-ZIP-Sales-11-30-26.csv`
- Website & Research:
  - `Kline-ZIP-Sales-11-30-26.csv`: Michigan ZIP sales data
- `vercel.json`: clean URLs, security headers, `noindex`

No build step. Push to `main` and Vercel redeploys.
