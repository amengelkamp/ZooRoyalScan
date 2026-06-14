# ZooRoyalScan

A UX/UI audit and redesign showcase for the ZooRoyal start page — built as a PM portfolio piece for thisisalicia.de.

## What This Is

ZooRoyal's start page has a number of UX/UI friction points. This project:

1. **Audit:** Side-by-side comparison of the current start page vs. proposed improvements
2. **Output:** A single HTML page hosted under `thisisalicia.de/work/` — same structure and format as the YNAB Amazon Enrichment feature page

## Goal

Surface concrete UX/UI improvements for the ZooRoyal start page with annotated before/after visuals, framed as a PO portfolio piece.

## Source Material

Original screenshots are in `ZooRoyaalScan_SnapshotsOriginal/`:

| File | Content |
|---|---|
| `Startpage_Zooroyal_Pt_1.png` | Top of start page |
| `Startpage_Zooroyal_Pt_2_Discount.png` | Discount/promotion section |
| `Startpage_Zooroyal_Pt_3_Discoun2t.png.png` | Second discount/promotion section |

## Findings — Comparison vs. Best Practice (Zalando, AboutYou, IKEA, Decathlon)

**1. Hero = brand, not value**
ZooRoyal hero = "ZooRoyal ist tierisch bunt" rainbow banner. Zero product, zero offer, zero CTA.
Best practice (Zalando, AboutYou, Decathlon): hero = immediate offer or product. Conversion signal above the fold.

**2. Login gate kills offer intent (biggest gap)**
ZooRoyal: 12% discount → "Registrieren oder anmelden, um Coupon zu erhalten." Wall before value. User goes desire → blocked → gone.
Zalando: shows discount code GER15 directly on hero, copy button, no login required.

**3. Category navigation hidden in hamburger**
ZooRoyal: hamburger only. User has no signal what categories exist until they tap — extra cognitive step, extra click.
Zalando: "Bekleidung · Schuhe · Accessoires" chips visible inline below hero, zero clicks. New visitors instantly oriented.

**4. Carousel buries conversion-critical offers**
ZooRoyal: 3 active discounts hidden in carousel. Slides 2+3 invisible to non-swiper. Carousel fine for brand/editorial — wrong pattern for offers.
Fix: keep carousel for brand content, surface active deals as stacked cards below — all visible, no swipe needed.

**5. No product imagery**
ZooRoyal start page: illustrated badges and brand rainbow only. No actual products visible.
Best practice: actual products on models / in context immediately visible (AboutYou, IKEA, Decathlon).

**Priority fix order:** Login gate → Category nav → Hero conversion → Stack offers → Add product imagery

## Reference

Mirror the structure and style of the YNAB feature page:
- Project: `/home/alicia/ProductProjects/ynabAmazonFeature/index.html`
- Same plain HTML + CSS approach, no framework, no build step
- Parallel layout: current state (left) vs. improved (right) with annotations

## Tech Stack

- Plain HTML + CSS, no framework
- Single file: `index.html`
- Open directly in browser — no build step needed

## Development

```bash
xdg-open index.html
```
