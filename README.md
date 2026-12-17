# Stark Capital V1.0

Personal investment tracking web app. No personal data or API keys are bundled. To deploy, place all four app files (`index.html`, `manifest.json`, `sw.js`, `icon.png`) at the root of a dedicated GitHub repository, enable GitHub Pages from main / root, then open the published HTTPS link in iPhone Safari and choose Share > Add to Home Screen.

- Local ledger, valuation history, watchlist, daily-on-open research checklist, contribution and value goals, backups.
- TradingView embeds need internet access and are subject to data permissions and delay. They are separate from the ledger.
- Optional Twelve Data test connection: only supported USD quotes from selected US exchanges, converted using USD/GBP, six symbols per cycle, 20-minute foreground polling. API key stays in page memory and must be re-entered after reload. Check plan coverage and terms; no key included. Manual prices are supported for other holdings. No background or brokerage connection.
- Net gain = fund value minus net contributions; percentage is simple, not annualized/time-weighted. Unpriced holdings use cost basis; this is an estimate. Ledger is not tax advice or tax reporting software. Record GBP transaction totals, buy including fees and sell net of fees; avoid duplicate fee entries.
- Local storage is device/origin-specific; clearing browser data or changing deployment domain can lose records. Export backups before updates. Never upload private backups to GitHub.
- No order execution or automatic investment recommendations. Broker resources are educational and subject to eligibility.

Validation: JavaScript syntax and ledger arithmetic (deposit, buy, sale, overselling prevention) passed isolated Node checks. Browser integration, TradingView, API and iPhone installation are not verified; browser navigation was blocked in the development environment.
