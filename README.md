# EcoPrice Labs — GPI Studio v2.0

Official site and live demo for **EcoPrice Labs** (에코프라이스 랩스).
`GPI Studio` turns a handful of company numbers into a green (EPI) / price-competitiveness (GPI)
diagnosis, an industry position, and a 9-page A4 consulting report — inside the browser.

▶ **Live site**: https://herheri-eng.github.io/gpi-esg-studio-demo/
▶ **Live studio**: https://herheri-eng.github.io/gpi-esg-studio-demo/studio.html

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The EcoPrice Labs brand site — light, responsive, KR/EN, with a live two-slider "change simulator" in the hero |
| `studio.html` | GPI Studio v2.0 — single-file app (light theme by default), no install, no sign-up, no server |
| `assets/shot-*.webp` | Real screens captured from `studio.html` (overview · positioning · what-if · report · mobile) |
| `assets/GPI_Studio_v2_sample_report.pdf` | Sample 9-page A4 report |
| `assets/favicon.svg` | Brand symbol (leaf + ascending line) used as favicon site-wide |
| `assets/shot-mobile.webp` | The studio on a phone (390pt) |
| `assets/og.jpg` | Social preview image |

## The studio in one minute

| Tab | What it does |
|---|---|
| 01 경영진 요약 | Grade spectrum, quadrant diagnosis, radar, benchmark gaps |
| 02 3D 포지셔닝 | EPI × ESG matrix with peers and a scenario path |
| 03 What-If | Carbon-reduction / renewable sliders, instant EPI · GPI · IES recompute |
| 04 포트폴리오 | CSV batch diagnosis up to 200 companies |
| 05 연도별 추이·공시 | 2023–2026 trend, K-ESG / GRI / ESRS disclosure mapping |
| 06 공공 API | DART · NGMS · KCGS · KOSIS/ECOS connectors with a 24-company snapshot |
| 07 A4 리포트 | 9-page consulting report, print to PDF |

**Model** — `GPI = P × (1 + α × (EPI − 50) / 100)`, `EPI = Σ wⱼ·Sⱼ`, `IES = w_GPI·EPI + w_ESG·ESG`

Benchmarks are revenue-based intensities for 8 industries, each tagged with its source
(GIR inventory, KEEI energy yearbook, KOSTAT, waste/water statistics, KCGS) and base year.

## Sandbox (free) vs. PRO

| | Free sandbox | PRO · B2B / B2G |
|---|---|---|
| GPI score, grade (C–A+), industry quadrant | ✅ | ✅ |
| Two-slider what-if simulation | ✅ | ✅ |
| A4 report | Page-1 summary only | Full 9-page PDF |
| Multi-company CSV comparison | — | Up to 200 companies |
| K-ESG · GRI · EU CSRD (ESRS) mapping | Readiness teaser | Full item-level map |
| Licensing | No sign-up, no install | Per company or public programme |

The three PRO items are badged `PRO` in the studio; clicking one opens an upgrade modal with
① a prefilled enquiry mail and ② a one-off free tailored diagnosis request.

## Run locally

```bash
python3 -m http.server 8080
# → http://localhost:8080/            (brand site)
# → http://localhost:8080/studio.html (studio)
```

Everything is static. No build step, no dependencies, no tracking.

## Notes

- Results are a **diagnostic model built on public statistics and public K-ESG / GRI / ESRS
  frameworks**. They are for reference and are not an audit, investment or legal opinion.
- The hero simulator runs on a sample company (₩300B revenue, 45,000 tCO₂e, ₩120,000/t carbon
  cost) to show how the numbers move; real values come from your own inputs.
- Contact: herheri09@gmail.com

© 2026 EcoPrice Labs. All rights reserved. · GPI Studio v2.0
