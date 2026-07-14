# Soarse Design — Portfolio

Client-facing portfolio montage: six website projects with live screenshots, clickable through to each live site or hosted design preview.

- **Live:** https://soarse-portfolio.vercel.app
- **Artifact copy (private, shareable):** https://claude.ai/code/artifact/0e48aa4e-18b3-4d38-a218-7a49d38e5e44

## Structure

- `index.html` — the portfolio page (screenshots embedded as data URIs, no external assets)
- `demos/` — self-contained design previews linked from the page:
  - `academy-home.html`, `academy-genesis.html` — Innovant Academy v2 redesign
  - `arise.html` — Arise nonprofit concept

## Projects featured

| # | Project | Status | Links to |
|---|---------|--------|----------|
| 01 | Soarse Lab | Live | soarselab.com |
| 02 | SoarseIT | Live | soarseit.com |
| 03 | Innovant Grants | Redesign · in build | redesign-mocha.vercel.app |
| 04 | Innovant Academy | Redesign · client-approved | `demos/` |
| 05 | Arise | Concept | `demos/` |
| 06 | Expedition: Humanitarian | Live | expeditionhumanitarian.org |

## Updating

Screenshots are captured with Playwright (1440×900 @2x), compressed via `sips`, and injected as base64 data URIs. Redeploy with:

```sh
vercel deploy --prod --yes
```
