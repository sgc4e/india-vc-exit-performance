# India VC Exit Performance

A public, editorial-style dashboard tracking the realized exit performance of India's
top venture funds — built to answer one question: **who actually returned capital to LPs,
and who is still holding paper marks?**

Inspired by the FT/Economist "small-multiples" data-feature format.

## Structure

```
VCTable/
├── index.html        # the dashboard (self-contained: HTML + CSS + vanilla JS, hand-rolled SVG charts)
├── data/
│   └── funds.json    # the dataset — single source of truth (the "data pipeline" output)
└── README.md
```

The dashboard reads `data/funds.json` at runtime, so updating the data never requires
touching the HTML. Edit the JSON, reload.

## Run locally

It must be served over HTTP (the page `fetch()`es the JSON; `file://` is blocked by CORS):

```bash
cd VCTable
python3 -m http.server 8000
# open http://localhost:8000
```

## Data & method

- **Sources:** Bain–IVCA India Private Equity reports, company IPO filings (DRHP/RHP +
  offer-for-sale amounts), fund press releases, SEBI AIF disclosures, founder/investor interviews.
- **Confidence flags:** every fund and exit carries `reported` (named public statement/filing)
  or `estimate` (our triangulation — directional, not audited).
- **Honest limitation:** Indian VC funds rarely disclose fund-level DPI/IRR. Fund marks here
  are best-effort estimates. Crossover investors (e.g. Tiger Global) are shown for deal context,
  not as India-dedicated VC.

## Roadmap

- [ ] Expand from 16 funds to the full top-50
- [ ] Add per-fund vintage breakdown (fund I / II / III)
- [ ] Automated source-scraping pipeline (Entrackr, VCCircle, IPO filings) to refresh `funds.json`
- [ ] Time-series view of realized vs paper as marks get written up/down
- [ ] Shareable per-fund deep-link pages
