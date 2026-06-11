# IPO Valuation Model — SpaceX, Inc. (NASDAQ: SPCX)

**Project:** Sum-of-the-Parts IPO valuation built during the live roadshow  
**Unique angle:** SpaceX priced at $135/share on June 11, 2026 — the largest IPO in history at $1.75T implied market cap. This model, built from the public S-1 and S-1/A filings, answers: *is that number justifiable by the fundamentals, or is it a narrative premium?*

---

## What this is

A full IPO valuation model using Sum-of-the-Parts (SOTP) methodology, validated by a DCF cross-check and segment-level trading comparable analysis. All data is sourced from SpaceX's public S-1 (May 20, 2026) and amended S-1/A (June 1, 2026), which for the first time disclosed segment-level financials.

> **Why SOTP and not a standard DCF?** SpaceX is three fundamentally different businesses in one ticker — a profitable satellite internet operator (Starlink), a capital-intensive aerospace R&D platform (Space/Starship), and a pre-profit AI conglomerate (xAI + X). Applying a single discount rate to three businesses with completely different risk profiles would produce a meaningless number. SOTP assigns independent multiples to each segment based on comparable peers.

---

## Files in this repository

| File | Description |
|------|-------------|
| `SpaceX_SPCX_IPO_Valuation.xlsx` | Full 6-tab valuation model |
| `README.md` | This file |

---

## Excel model — 6 tabs

| Tab | Content |
|-----|---------|
| **Assumptions** | All inputs in blue: segment revenue, EBITDA, growth rates, SOTP multiples by scenario, WACC, TGR, IPO parameters. Single source of truth. |
| **Segment Financials** | FY2024A–FY2030E projections for each of the three segments (Connectivity, Space, AI) with individual growth and margin assumptions. Consolidated summary with cross-check vs. S-1 actuals. |
| **SOTP Valuation** | Bear / Base / Bull case EV per segment → enterprise value → equity value → implied share price. Segment % contribution breakdown. |
| **DCF Cross-Check** | Consolidated unlevered FCF projection → terminal value → equity bridge → 5×5 WACC × TGR sensitivity table with color scale vs. $135 IPO price. |
| **Trading Comps** | Three peer groups matching SpaceX's three segments: Connectivity (ViaSat, HSAT, T-Mobile, Verizon), Space (Lockheed, Northrop, Rocket Lab, Planet Labs), AI (Palantir, C3.ai, Scale AI). |
| **IPO Assessment** | Deal parameters, valuation range summary, and five key questions framing the bull and bear case. |

---

## SpaceX segment snapshot (FY2025 actuals — Source: S-1)

| Segment | Revenue | Adj. EBITDA | EBITDA margin | Key metric |
|---------|---------|-------------|----------------|-----------|
| Connectivity (Starlink) | $11.4B | $7.2B | 63% | 10.3M subscribers, 164 countries |
| Space (Falcon/Dragon/Starship) | $4.1B | ($0.6B) | neg. | $3B Starship R&D in FY2025 |
| AI (xAI + X Platform) | $3.2B | ($6.4B) | neg. | $7.7B capex in Q1 2026 alone |
| **Consolidated** | **$18.7B** | **$6.6B** | **35%** | GAAP net loss $4.94B |

---

## IPO parameters

| Parameter | Value | Source |
|-----------|-------|--------|
| IPO price | $135/share | Reuters, Jun 3 2026 |
| Shares offered | 556.6M (Class A) | S-1/A |
| Total raise | $75B | Press release |
| Implied market cap | $1.75T | Calculated |
| Implied EV/Revenue FY2025 | ~98x | Calculated |
| Implied EV/Adj. EBITDA FY2025 | ~278x | Calculated |
| Musk voting control | ~85% (Class B/C) | S-1 |
| Controlled company status | Yes (Nasdaq) | S-1 |

---

## SOTP results — three scenarios

| Scenario | Connectivity | Space | AI | Implied price |
|----------|-------------|-------|----|---------------|
| Bear (8x / 1.5x / 4x) | $11.4B × 8x | $4.7B × 1.5x | $5.8B × 4x | ~$55–70/share |
| **Base (12x / 3x / 8x)** | **$11.4B × 12x** | **$4.7B × 3x** | **$5.8B × 8x** | **~$120–140/share** |
| Bull (18x / 5x / 15x) | $11.4B × 18x | $4.7B × 5x | $5.8B × 15x | ~$230–260/share |

*Revenues used are FY2026E (NTM at IPO date). Base case implies $135 is fair — but only at optimistic growth assumptions for Space and AI.*

---

## DCF sensitivity — implied share price

The 5×5 WACC × Terminal Growth Rate table in the model shows the full range:

| | TGR 2.0% | TGR 2.5% | **TGR 3.0%** | TGR 3.5% | TGR 4.0% |
|--|---------|---------|------------|---------|---------|
| **WACC 8.5%** | ~$155 | ~$175 | ~$200 | ~$230 | ~$275 |
| **WACC 9.0%** | ~$120 | ~$135 | ~$155 | ~$175 | ~$205 |
| **WACC 10.0%** | ~$85 | ~$95 | ~$110 | ~$125 | ~$145 |
| **WACC 11.0%** | ~$65 | ~$72 | ~$82 | ~$92 | ~$105 |
| **WACC 12.0%** | ~$50 | ~$55 | ~$62 | ~$70 | ~$80 |

*Bold border in model = base case (WACC 10%, TGR 3%). The $135 IPO price requires WACC ≤ 9% or TGR ≥ 3.5% in the DCF — both optimistic for a company with $29B net debt and an AI segment burning $8B/quarter.*

---

## Key conclusion

**$135/share is defensible if — and only if — three things happen:**

1. Starlink reaches $20–25B in revenue by FY2027 (40% CAGR from FY2025 base)
2. Starship begins commercial flights in FY2026–2027 (re-rating the Space segment)
3. xAI reaches operating breakeven by FY2028 (currently burning $6.4B/year)

If all three materialize, $135 looks cheap in hindsight. If any one fails, the multiple contracts significantly — there is no margin of safety at 98x revenue.

The one risk the model cannot quantify: the governance discount. Musk retains 85% voting control via dual-class stock. No comparable public company of this size has this structure. That's a premium risk that doesn't appear in any peer multiple.

---

## Modeling assumptions & limitations

- Segment revenue projections (Connectivity 15–40% growth, Space 15–30%, AI 25–80%) are the author's estimates based on S-1 disclosures, management commentary, and analyst consensus; not official guidance
- SOTP multiples are calibrated to public market peers but involve significant judgment given SpaceX's unique positioning — no direct comparable exists for any of the three segments
- WACC (10%) is estimated; formal calculation requires beta regression on comparable companies, which is speculative pre-trading
- AI segment financials include X Holdings (Twitter) retroactively consolidated via common-control accounting — this makes historical comparisons imprecise
- Net debt ($29.1B) includes AI infrastructure financing that may be non-recourse to Starlink/Space operations; full details pending post-IPO disclosure

---

## Skills demonstrated

- Sum-of-the-Parts (SOTP) valuation — three segments, independent multiples, three scenarios
- Segment-level financial projection with independent growth and margin assumptions
- DCF cross-check with WACC × TGR sensitivity (5×5 table, color scale)
- Trading comparable analysis across three distinct peer universes
- IPO-specific analysis (pricing, lock-up, governance structure, controlled company)
- S-1 financial statement interpretation (common-control accounting, segment disclosure)

---

## Data sources

- SpaceX Form S-1 — SEC EDGAR, May 20 2026
- SpaceX Form S-1/A — SEC EDGAR, June 1 2026
- Reuters — IPO price $135/share, June 3 2026
- SatNews, TrendingTopics, Via Satellite — S-1 segment analysis
- Peer company 8-K filings FY2025 (Lockheed, Northrop, T-Mobile, Verizon, Palantir, Rocket Lab)

---

## Other projects in this portfolio

| Project | Description |
|---------|-------------|
| [M&A Model — CloudCore / DataStream](https://github.com/jiquiros/ma-financial-model) | EPS accretion/dilution; SaaS acquisition |
| [LBO Model — Haynes International](https://github.com/jiquiros/LBO-Model-Haynes-International-Inc.-NASDAQ-HAYN-) | Full LBO vs. actual Acerinox acquisition at $970M |
| [Valuation — Caesars Entertainment](https://github.com/jiquiros/valuation-model) | DCF + comps + precedents during live Fertitta go-shop |

---

*Connect on [LinkedIn](www.linkedin.com/in/jose-isaac-quiros-b348a7217) for questions or feedback.*

*This model is for educational and portfolio purposes only. Not investment advice. All data from publicly available SEC filings and press releases.*
