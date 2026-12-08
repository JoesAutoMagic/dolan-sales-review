# Dolan sales review

Static site prepared by AutoMagic Labs. Open `index.html` for the all-store total. Five store pages follow descending January–November 2026 retail volume: Toyota, Mazda Kia, Lexus, Dodge Ram Fiat, Fernley CDJR.

## Publish with GitHub Pages

1. Place this folder’s contents at the root of the chosen GitHub repository.
2. In repository Settings → Pages, select “Deploy from a branch,” then the intended branch and `/ (root)` folder.
3. Save and use the Pages URL GitHub provides.

No build step, server, credentials or external assets are required. All links are relative and work under a repository subpath. Review whether client sales totals may be public before enabling a public site. This package contains only monthly aggregates, no VINs, names or customer records.

## Chart definitions

Each page shows combined new-plus-used cumulative YoY difference in blue, used/new cumulative differences in green/red, then separate monthly bars. Each running total starts at zero before January. Every series covers complete January–November months in 2025 and 2026. Used means Used + Certified, excluding wholesale. Counts are sold inventory records, not reconciled customer deliveries. Some same-VIN/date stock repeats may remain.

## Sources

- December 7 inventory exports: used at all five stores and new at Dodge Ram Fiat / Fernley.
- November 20 inventory export: January–October new at Toyota / Lexus / Mazda Kia, plus November 2025 baseline.
- INVI Vehicle Inventory 2026-12-08.xlsx: replaces November 2026 new counts for all five stores. Source contains 674 New/Sold rows, November 1–December 7, with 538 in November and 136 in partial December. December is excluded.
- November 2026 new: Toyota 274; Mazda Kia 107; Lexus 91; Dodge Ram Fiat 42; Fernley CDJR 24. Total 538 versus 496 in November 2025.

`monthly-sales.csv` and `sales-data.json` contain the chart data. Source inventory workbooks are intentionally excluded from this publishable folder.
