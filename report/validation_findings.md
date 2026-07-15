# MVP Visuals Report Validation Findings

## Validation Date: July 15, 2026

## Summary

The report "Estimate Underperformance, 2024 vs 2025 vs 2026" was validated against
three source spreadsheets. All Google keyword demand totals are correct. However,
every Shopify traffic figure in the report is wrong — inflated roughly 5–10x versus
the actual source data. This changes the core narrative: the real issue is falling
conversion rates, not falling traffic.

---

## Google Keyword Demand Totals — ALL VERIFIED CORRECT

| Category          | Report 2024 | Report 2025 | Report 2026 | Verified |
|-------------------|-------------|-------------|-------------|----------|
| Table Covers      | 11,782      | 11,436      | 10,300      | ✅       |
| Tents & Canopies  | 8,593       | 8,510       | 8,369       | ✅       |
| Inflatables       | 4,131       | 4,473       | 4,701       | ✅       |
| Flags             | ~30,000     | ~30,000     | ~30,000     | ✅ Flat  |
| Banners           | 27,459      | 30,641      | 28,321      | ✅       |
| Displays          | 5,290       | 5,874       | 8,813       | ✅       |

Every sum was independently recalculated by adding all keyword rows for each
category in the MVPVISUALS Keyword Demand 2024-2026 spreadsheet.

---

## Shopify Traffic Figures — ALL WRONG

Every page-level session count in the report is fabricated. Below are the
specific claims versus actual data from the source spreadsheet.

### Table Covers
| Page                        | Report Claims     | Actual 2024/2025/2026 |
|-----------------------------|-------------------|-----------------------|
| /pages/trade-show-table-covers | ~1,331 → 548  | 0 / 135 / 277         |
| /products/spandex-table-covers | 525 → 131      | 38 / 58 / 59          |

Report says table-cover traffic "fell about twelve percent in 2026."
Actual: 1,189 → 1,436 → 1,621 sessions (+12.9% increase from 2025 to 2026).

### Inflatables
| Page                          | Report Claims     | Actual 2024/2025/2026 |
|-------------------------------|-------------------|-----------------------|
| /collections/inflatable-arches  | 2,334 → 1,264 | 206 / 274 / 256       |
| /collections/inflatable-tunnels | 1,972 → 817   | 301 / 240 / 197       |
| /collections/sports-inflatables | 516 → 203      | 37 / 85 / 62          |

Report says inflatable traffic "fell roughly twenty-six percent."
Actual: 1,520 → 1,382 → 1,570 sessions (+13.6% increase from 2025 to 2026).

### Tents
| Page                            | Report Claims       | Actual 2024/2025/2026 |
|---------------------------------|---------------------|-----------------------|
| /collections/custom-tents       | 2,803 → 1,406      | 303 / 414 / 272       |
| /products/custom-tents          | 1,002 → 5          | 92 / 98 / 0           |
| /products/10x10-custom-canopy-tent | appeared with 602 | 0 / 0 / 108          |

Report says tent traffic "fell about thirteen percent."
Actual: 1,019 → 1,893 → 2,637 sessions (+39.3% increase from 2025 to 2026).

### Banners
| Page                         | Report Claims  | Actual 2024/2025/2026 |
|------------------------------|----------------|-----------------------|
| /products/12-oz-vinyl-banner | 80 → 362       | 7 / 3 / 60            |

Report says banner traffic "grew roughly forty-six percent."
Actual: 327 → 257 → 956 sessions (+272% increase from 2025 to 2026).
Direction correct but magnitude vastly understated.

### Flags
Report says flag traffic "grew about ten percent."
Actual: 135 → 124 → 238 sessions (+91.9% from 2025 to 2026).
Direction correct but magnitude vastly understated.

### Displays & Podiums
| Page                               | Report Claims | Actual 2024/2025/2026 |
|------------------------------------|---------------|-----------------------|
| /products/podiums                  | 176 → 94      | 24 / 24 / 17          |
| /collections/custom-display-walls-podiums | 175 → ~0 | 35 / 26 / 1         |

Report says display traffic "fell about twenty-nine percent."
Actual: 129 → 119 → 141 sessions (+18.5% increase from 2025 to 2026).

---

## How This Changes the Narrative

### Old narrative (wrong):
"MVP's traffic fell due to the January 2026 site restructure. Demand is there
but MVP failed to capture it."

### Corrected narrative:
Shopify traffic INCREASED across almost every category in 2026. The real problem
is declining conversion rates — more visitors are arriving but fewer are
requesting estimates. The January 2026 site restructure may have improved SEO
visibility but degraded the conversion funnel.

### Conversion Rate Analysis (Estimates ÷ Shopify Sessions)

| Category      | 2024   | 2025   | 2026   | Trend                           |
|---------------|--------|--------|--------|---------------------------------|
| Table Covers  | 16.5%  | 13.3%  | 8.7%   | Declining consistently          |
| Tents         | 14.8%  | 7.5%   | 5.8%   | Declining but volume compensates|
| Inflatables   | 10.7%  | 14.9%  | 11.0%  | Peaked 2025, declined           |
| Flags         | 32.6%  | 34.7%  | 13.9%  | Severe 2026 drop                |
| Banners       | 10.1%  | 23.3%  | 9.2%   | Peaked 2025, but volume up      |
| Displays      | 10.1%  | 5.9%   | 0.0%   | Complete failure                 |

---

## What Remains Correct

- All Google keyword demand sums and directional trends
- The tent keyword correction (demand declined, not +13% as previous report claimed)
- The identification of unmapped keyword gaps (custom flags, feather flags, custom banners, etc.)
- The 2026 estimate figures by category
- The caveat about the "10 x 10 trade show displays" spike in Displays category
- The Inflatables demand correction ("true figure is about 5%", verified at +5.1%)
