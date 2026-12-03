![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Credit or Price Verdict

**Live:** https://thebullbrew.github.io/credit-or-price/
**Repo:** https://github.com/thebullbrew/credit-or-price

## What it does
Prices a seller credit against an equal price cut for a homebuyer in negotiation. The credit cuts cash needed at closing today; the price cut shrinks the loan, property tax and insurance for as long as you own the house. The tool computes both paths with real amortization, shows the monthly saving from a cut, the break-even hold, interest saved, cash needed on each path, a 1–15 year sensitivity table, and a wax-seal verdict: TAKE THE CREDIT / CUT THE PRICE / CLOSE CALL / CASH CRUNCH. Excess credit above closing costs is flagged as wasted, because lenders will not pay it out as cash. Includes 3 presets, saveable scenarios (localStorage), and a copy summary.

## The method
Both paths spend from the same cash pile. Credit path: full price, closing costs reduced by the credit actually usable (capped at closing costs). Cut path: price reduced by the full amount, loan and down payment shrink proportionally, tax and insurance scale with price. Net cost over the hold = payments + tax + insurance − equity built − leftover cash grown at your opportunity rate. Break-even is scanned month by month. CASH CRUNCH overrides the math when the cut path needs more cash than you have.

## How to run
Open `docs/index.html` in any browser, or visit the live link. No backend, no build step. Works offline as a PWA after first load.

Dark aesthetic variation 8 (Gilded Age).
