# GPI Studio v2.0 — Live Demo

**EcoPrice & ESG Positioning Intelligence** — a single-file, fully offline web app for
environmental-performance (GPI / EPI) and ESG positioning diagnostics.

▶ **Live demo: https://herheri-eng.github.io/gpi-esg-studio-demo/**

No install, no sign-up, no server. Everything (calculation, charts, the 9-page A4 report)
runs inside the browser; data never leaves the page.

## What you can try in the demo

| Tab | What it does |
|---|---|
| 01 경영진 요약 | 9-grade spectrum, quadrant diagnosis, radar, benchmark gap, insights |
| 02 3D 포지셔닝 | EPI × ESG × price-competitiveness matrix with peers and a scenario path |
| 03 What-If | Carbon-reduction and renewable sliders with instant EPI / GPI / IES recompute |
| 04 포트폴리오 | CSV batch diagnosis for up to 200 companies, distribution, industry ranking |
| 05 연도별 추이·공시 | 2023–2026 trend plus K-ESG / GRI / ESRS disclosure mapping (25 items) |
| 06 공공 API | DART · NGMS · KCGS · KOSIS/ECOS connectors with a built-in 24-company snapshot |
| 07 A4 리포트 | 9-page consulting report, print to PDF |

## Model

- `GPI = P × (1 + α × (EPI − 50) / 100)`, `EPI = Σ wⱼ·Sⱼ`, `IES = w_GPI·EPI + w_ESG·ESG`
- Benchmarks are revenue-based intensities for 8 industries, each tagged with its source
  (GIR inventory, KEEI energy yearbook, KOSTAT, waste/water statistics, KCGS) and base year.
- Grade notation follows the 9-grade table (B+ 80–85 / B 70–80).

## Notes

- Company figures in the demo are **anonymised representative snapshots** for illustration only.
- Benchmark defaults are diagnostic estimates derived from public statistics; replace them with
  measured industry deciles for live engagements.
- Public-API connectors fall back to the built-in snapshot when no bridge or key is available;
  the screen always states which mode is in use.
