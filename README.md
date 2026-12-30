<!-- STRATA-LIVE-DEMO -->
## 🚀 Live Browser Blind-Screener (Zero-Upload Demo)

[![Open Live Screener](https://img.shields.io/badge/%F0%9F%9A%80_Live_Screener-Open_in_Browser-2563eb?style=for-the-badge)](https://huggingface.co/spaces/shjkv/b2b-procurement-debarment-cohort-screener)

**Try it in 5 seconds — no signup, no install, no upload.** The page runs a 635,413-key public-record index (FNV-1a Bloom filter, m=8,388,608 bits, k=7) entirely in your browser and shows a real `POSSIBLE_MATCH`.

➡️ **Primary demo for this repo: [B2B Procurement & Debarment Screener](https://huggingface.co/spaces/shjkv/b2b-procurement-debarment-cohort-screener)**

<sub>More live demos: [Risk Desk Screener](https://huggingface.co/spaces/shjkv/statutory-risk-blind-screener) &middot; [ERISA 5500 Audit-Cliff](https://huggingface.co/spaces/shjkv/erisa-5500-audit-cliff-screener) &middot; [OSHA/EPA Enforcement](https://huggingface.co/spaces/shjkv/osha-epa-enforcement-screener) &middot; [UK EPR / Waste Insolvency](https://huggingface.co/spaces/shjkv/uk-epr-waste-insolvency-screener) &middot; [GLEIF LEI Parent-Liability](https://huggingface.co/spaces/shjkv/gleif-lei-parent-liability-tracer)</sub>

---

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kolwqaj9-cpu/gasket-compat/blob/main/colab.ipynb)
[![Dataset Page](https://img.shields.io/badge/dataset-page-1f4e79)](https://kolwqaj9-cpu.github.io/gasket-compat/)
[![Schema.org Dataset](https://img.shields.io/badge/schema.org-Dataset-0f7a3d)](https://raw.githubusercontent.com/kolwqaj9-cpu/gasket-compat/main/dataset.jsonld)

# gasket-compat

<!-- WHOP_INSTANT_CARD_START -->
> **⚡ Instant Card Checkout (Stripe / Apple Pay via Whop)** — self-serve, no sales call:
> - **$29 DD-SINGLE-EVIDENCE-29 — Statutory Risk Single Evidence Record:** https://whop.com/determinationdata-com/dd-single-evidence-29-statutory-risk-single-evidence-record
> - **$149 DD-PROP-TAX-COHORT-COMPS-149 — Commercial Property Tax Cohort Comps:** https://whop.com/determinationdata-com/dd-prop-tax-cohort-comps-149-commercial-property-tax-cohort-comps
>
> Non-FCRA public-registry data product; objective factual reconciliation only, not legal, tax, or licensed appraisal advice. Determination Data is a data product of Strata Data LLC.
<!-- WHOP_INSTANT_CARD_END -->


Gasket and seal material chemical compatibility lookup — 8 elastomers against 12 industrial fluids.

Full interactive table, with the reasoning behind each rating: **[bentleymfg.com/gasket-material-compatibility.html](https://bentleymfg.com/gasket-material-compatibility.html)**

```
npm install gasket-compat
```

## What it covers

| Materials | Fluids |
|---|---|
| PTFE (Teflon), FKM (Viton), NBR (Buna-N), HNBR, EPDM, Silicone, Neoprene, TPE | mineral oil, gasoline, aromatics, ketones, esters, alcohols, dilute acid, strong acid, alkali, water/steam, refrigerants (R-134a, R-410A), ozone |

Ratings: **4 Excellent · 3 Good · 2 Fair (limited) · 1 Not recommended**

## API

```js
const g = require('gasket-compat');

// one pairing
g.lookup('acetone', 'fkm');
// { fluid: 'Ketones (acetone, MEK)', material: 'FKM (Viton)', score: 1, rating: 'Not recommended' }

// which materials suit a fluid
g.recommend('mineral oil');
// { fluid: 'Mineral oil / lubricant', recommended: [...], avoid: [...] }

// which fluids suit a material
g.suits('epdm');
// { material: 'EPDM', suitableFor: [...], avoid: [...] }
```

## CLI

```bash
npx gasket-compat --list
npx gasket-compat --fluid "mineral oil"
npx gasket-compat --fluid "ketones" --material fkm
npx gasket-compat --material epdm
```

## Where the numbers come from

The four-level rating follows the public elastomer-compatibility consensus, consolidated from:

- **Parker O-Ring Handbook (ORD 5700)**
- **RMA Rubber Handbook — IP-3 Rubber Product Selector**

Cross-checked against published supplier chemical-resistance charts (DuPont, Dow, ExxonMobil). Where the literature disagrees, the more conservative rating is used.

## Disclaimer

Preliminary screening only. Compatibility depends on fluid concentration, temperature, pressure and exposure time. Confirm a specific grade with the material supplier and run an immersion or coupon test before production. This package is reference data, not a design calculation or a qualified procedure.

## License

MIT. The rating table is compiled from public engineering references; the compilation and code are released under MIT.
