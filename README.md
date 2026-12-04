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
  - `Kline-Most-Valuable-Prospect-11-30-26.html`: shopper attributes that hold the most binds for Auto (LM) and Home (LM), plus the Dec 4 lead source changes
  - `Kline-Monthly-Sales-by-Source-11-30-26.html`
  - `Kline-Source-ZIP-Sales-11-30-26.html` and `Kline-ZIP-Sales-11-30-26.csv`
- Website & Research:
  - `Kline-ZIP-Sales-11-30-26.csv`: Michigan ZIP sales data
- `vercel.json`: clean URLs, security headers, `noindex`

## Reporting windows

The hub and five reports (Campaign Overview, Lead Marketplace, Most Valuable Prospect, Monthly Sales by Source, Source & ZIP Sales) carry a reporting window toggle: 60 days, 90 days, 180 days and All time. All windows end Nov 30, 2026, the date of the newest status file:

- 60 days: Oct 2 through Nov 30, 2026
- 90 days: Sep 2 through Nov 30, 2026
- 180 days: Jun 4 through Nov 30, 2026
- All time: since launch, Apr 21 through Nov 30, 2026

Every number in a window is counted on leads that arrived inside it. The choice is remembered across the site (localStorage key `goal-window`); `?w=60`, `?w=90`, `?w=180` or `?w=all` on any of these pages sets it. Auto (LM) and Home (LM) began Aug 25, so their 180 day and All time numbers match. The Auto, Home and Inbound Call Review reports cover the quote funnel run (Apr 21 to Aug 25) and have no toggle.

Most Valuable Prospect covers Auto (LM) and Home (LM) only, built from lead records and the status files. Each campaign section opens with "What we changed on Dec 4, 2026": the lead sources given more or less focus that day, with the metric behind each and the next review date (Dec 18, 2026). The quote funnel sections were removed from this page on Dec 4; the Auto and Home reports still cover the quote funnels.

No build step. Push to `main` and Vercel redeploys.
