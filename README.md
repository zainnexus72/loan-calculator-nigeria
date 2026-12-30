# Loan Calculator Nigeria — Flat vs Reducing Balance

Single-file static site (`index.html`, inline CSS/JS) plus `404.html`, `sitemap.xml`, `robots.txt`, `og.svg`.
Placeholder live URL: https://loan-calculator-nigeria.pages.dev/ — replace canonical/OG/sitemap/robots/cross-links if Cloudflare assigns a suffixed subdomain.

## Inputs
- Loan amount (₦), interest method (forced choice: reducing balance / flat), rate % with basis (per year / per month; switching basis converts the number), term in whole months.
- Optional fees: management/processing % of loan, insurance % of loan, other flat ₦; fee timing (deducted upfront / paid separately / financed); optional 7.5% VAT on fees (default off); optional stamp duty 0.125% (default off, never silent).
- Defaults reproduce research Test T1. Financial inputs are never stored; only theme choice is in localStorage.

## Outputs
Monthly payment (headline), total amount repaid, cash actually received, total cost of credit (interest + fees), total interest, total fees, total instalments, flat-vs-reducing interest-difference warning at the same nominal rate, first/last month interest-principal split, formula line. No output is labelled APR; the research APR caveat wording is shown verbatim in the APR section.

## Formulas
- Reducing: `r = annual nominal / 12` (or monthly rate as entered); `M = P × r / (1 − (1+r)^−n)`; `interest = M×n − P`; `r = 0 ⇒ M = P / n`.
- Flat: `interest = P × r_per_month × n`; `M = (P + interest) / n`.
- Fees: `% fees + flat fees`, plus optional VAT 7.5% on those fees, plus optional stamp duty 0.125% of principal.
- Financed fees are added to the amount financed before interest; upfront fees reduce cash received (`P − fees`); separately paid fees are added to total amount repaid. Total cost of credit = interest + all fees in every timing mode.

## Sources (checked 30 Dec 2026, per research.md)
- CBN Guide to Charges April 2026: https://www.cbn.gov.ng/Out/2026/CCD/Signed%20Guide%20to%20Charges%20April%202026.pdf
- CBN press release, bank charges & consumer protection (2019): https://www.cbn.gov.ng/out/2019/CCD/CBN%20Press%20Release%20Bank%20Charges%20Consumer%20Protection.pdf
- Fee-cap status (2020 vs April 2026 Guide) is ambiguous in Dec 2026 sources, so no fee cap is stated as law on the page; typical fee ranges are labelled examples only. Re-verify CBN Guide status before launch copy is finalised.

## Known-value tests (scripted against the page's own computeLoan)
- T1 reducing: ₦1,000,000, 24% p.a., 12 mo, 1% management + 1% insurance upfront → ₦94,559.60/mo; instalments ₦1,134,715.16; interest ₦134,715.16; fees ₦20,000; cash ₦980,000; total cost ₦154,715.16. Flat comparison interest ₦240,000, difference ₦105,284.84. **PASS**
- T2 flat: ₦200,000, 5%/month flat, 6 mo, 3% processing upfront → interest ₦60,000; ₦43,333.33/mo; repayment ₦260,000; fee ₦6,000; cash ₦194,000; total cost ₦66,000. Reducing comparison ₦39,403.49/mo, interest ₦36,420.96, difference ₦23,579.04. **PASS**
- Edges: 0% interest, 1-month flat = reducing, financed-fee and separate-fee cash/repayment. **PASS**
- JS syntax OK (both script blocks), JSON-LD parses, no duplicate IDs, exactly 13 ad placeholder slots, sitemap/OG XML parse.

## Ads
13 placeholder banner containers with `data-ad-size` (728x90 with 320x50 mobile fallback, 300x250, 320x50, 160x600 side rails, sticky bottom with close button). No Adsterra keys or scripts yet — add real units from Zain's own Adsterra dashboard via same-origin ad-frame iframes (method section 9), clean banners only.

## TODOs before launch
- [ ] Replace placeholder URL everywhere if Cloudflare assigns a different subdomain.
- [ ] Add the single Google Search Console verification meta tag (HTML comment marks the spot; do not invent a tag).
- [ ] Google Stitch design project + Google AI Studio app for this site; save and share both links (method sections 2–3).
- [ ] Re-verify CBN Guide to Charges status and fee-cap wording.
- [ ] Live mobile check at 390px: layout, toggle, calculator, ad slots, cross-links.

- Ads implemented locally 2026-12-30: real Adsterra clean banner units (728x90/300x250/320x50/160x600) in all 13 slots via same-origin `ad-frame.html` (key/size whitelist validation). Pending: push, deploy, live verification. Note: Adsterra has no finance category (Other used) and no gambling blocklist control was found; adult ads OFF. Gambling is not claimed blocked.

- Mobile ad-placement polish 2026-12-30: result amounts nowrap (no mid-number splits), tables fit 390px, sticky-ad footer padding + safe-area, exact-size centred ad slots, 44px tap targets. Pending: push, deploy, live mobile check.
