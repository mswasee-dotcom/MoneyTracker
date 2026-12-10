# MoneyTracker

A privacy-first personal finance app for iPhone (and any phone or browser). It's the sequel to Tally.

Everything runs in a single `index.html` and stays on your device. There's no account, no bank login and no tracking.

## Features
- Money in and out, with a monthly balance card and a spending ring
- Itemized receipts (lines plus an optional photo)
- Recurring bills with a one-tap "Paid" button
- Monthly budgets per category
- "Where money leaks": unused subscriptions, over-budget categories, month-over-month jumps and small repeat purchases
- Wealth: net worth, allocation, stock holdings (shares × price)
- US (USD: 401(k), Roth IRA, HSA) or Canada (CAD: RRSP, TFSA, FHSA)
- Multiple households, with per-person profiles

## Run it
Open `index.html` in a browser. To put it on your iPhone, open the hosted URL in Safari, then tap Share → Add to Home Screen.

## Deploy to Cloudflare Pages
1. In Cloudflare, go to Workers & Pages → Create → Pages → Connect to Git, and pick this repo.
2. Framework preset: None. Build command: leave it empty. Output directory: `/`.
3. Deploy. Every push to `main` redeploys.

## Data
Data is saved in the browser's localStorage on each device. Use Settings → "Copy backup to clipboard" to keep a copy.
