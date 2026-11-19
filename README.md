# Prosus 减持腾讯 / 回购节奏跟踪

Interactive dashboard tracking Prosus' disposal of Tencent, Prosus' own share buyback pace, and Tencent's HKEX-disclosed buybacks.

**Live site (GitHub Pages):** https://cc22ai.github.io/prosus-tencent-tracker/

## Contents

| File | Description |
|---|---|
| `index.html` | Self-contained interactive dashboard (5 charts, KPI cards, quarterly comparison table). No external dependencies. |
| `Prosus减持腾讯跟踪.xlsx` | 7-sheet tracking workbook: dashboard, 21-quarter disposal detail, Prosus quarterly/monthly buybacks, Tencent buybacks, comparison, sources. |
| `数据说明.md` | Data sources, methodology, caveats, and reproduction notes. |

## Headline findings (as of 2026-11-19)

- Prosus' Tencent stake fell from **2,769.3m shares (2021Q3)** to **2,045.4m (2026Q3)** — 723.9m shares sold (~26%); 2,040.9m as of 2026-11-13. Quarterly disposals slowed from 90–97m shares in 2022 to 9.8m in 2026Q3.
- Prosus has repurchased **737,490,663 shares / US$35.94bn** of its own stock since June 2022 (recomputed from daily rows only).
- Tencent's buybacks peaked at **HK$112bn in 2024**, fell to **HK$80bn in 2025**, and were **HK$31.4bn in 2026 9M**.
- Coverage (Tencent buyback shares ÷ Prosus disposal shares): 1.2–3.0x across 2024–25, except **2025H1 at 0.83x / 0.77x** — the only window where Prosus disposal outpaced Tencent buybacks.

## Data sources

- [Prosus NAV page](https://www.prosus.com/investors/investing-in-prosus/net-asset-value) — quarterly NAV Excel with 21 embedded quarterly sheets (2021Q3–2026Q3).
- [Prosus share buyback programmes](https://www.prosus.com/investors/share-information/share-buyback-programmes) — daily buyback ledger.
- Tencent annual/quarterly results disclosures on HKEXnews.

## Caveats

- Disposal proceeds are estimated as share-count change × quarter-end price; exact quarterly cash proceeds are not publicly disclosed.
- Prosus' official spreadsheet TOTAL row has a SUMIF range misalignment (understates by ~US$448m); figures here are recomputed from daily rows, excluding `Week ending` subtotals.
- Buyback amounts in 2026 are approximate from quarterly results announcements.
- Research summary only — not investment advice.
