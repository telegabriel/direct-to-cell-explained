# Direct-to-cell, explained

**When the cell tower is in space:** how satellites now connect to ordinary phones, who the market
is, how fast it's growing, and where mobile operators make money from it. Status as of November 2026.

- **Live page:** https://gabrielalcedo.com/projects/direct-to-cell
- **Write-up:** https://gabrielalcedo.com/library/direct-to-cell-explained
- **This repo's page (GitHub Pages):** `index.html` at the repository root

![Direct-to-cell: how a satellite reaches an ordinary phone](images/cover.png)

## Problem
Every carrier is being asked "what's our satellite strategy?" Three competing direct-to-cell models
make different deals on spectrum, phones and the customer relationship, and public forecasts disagree
by orders of magnitude. Operators need one clear picture to decide whether, and how, to partner.

## Reasoning
Explain the technology in one diagram, compare the three models side by side, then size the market
from measured usage (not just forecasts) and translate it into revenue, retention, cost and
resilience outcomes for a single operator.

## Proof
| Finding | Evidence |
|---|---|
| Three distinct models | Carrier spectrum (Starlink + T-Mobile and others), big-antenna broadband (AST SpaceMobile), satellite spectrum (Skylo, Apple + Globalstar) |
| Usage is concentrated | US **45.9%**, Australia 18.1%, Chile 10.0%, Canada 9.8% of global D2D connections (Ookla, Mar 2026) |
| Wide reach, thin usage | **+24.5%** D2D connections Jul 2025 – Mar 2026; ~7.4M monthly devices on Starlink; **<1.5%** of subscribers even in leading markets |
| Steep forecasts | Satellite operators' wholesale D2D revenue **$0.91B (2025) → $3.79B (2030)**, 33% annual growth |

## Business outcome (for a mobile operator)
- **Revenue:** paid add-ons or premium bundles, enterprise and IoT tiers, maritime and travel packs,
  wholesale to MVNOs and public safety.
- **Retention:** "works almost everywhere" as a switching reason; free inclusion as churn defense.
- **Cost avoidance:** cover the last ~2% of land and traffic without new towers; meet coverage
  obligations faster.
- **Better decisions:** satellite traffic becomes a demand map for the next terrestrial sites.

The page includes a calculator: with 10M subscribers, 5% paying $5/month, $20 ARPU and a 0.1 pp churn
reduction for the 30% who have it, the illustrative annual value is about **$34.3M**.

## What's in this repo
```
index.html              the full interactive page (tabs, diagram, charts, calculator)
embed/framer-embed.html light-mode copy for HTML embeds (Framer, Webflow, Notion, etc.)
data/                   figures behind the charts, model comparison and calculator defaults
images/                 cover images (light and dark) for posts and slides
scripts/build.py        syncs data/*.csv into index.html and rebuilds the embed
scripts/render_images.py re-renders section images (needs Playwright)
```

| Data file | Used by | What it holds |
|---|---|---|
| `data/d2d_share_by_country.csv` | page (synced) | Share of global D2D connections by country, Mar 2026 (Ookla) |
| `data/revenue_forecast.csv` | page (synced) | Satellite operators' D2D revenue, base case; `is_reported_figure` = 1 for report years |
| `data/models.csv` | reference | The three models: players, orbit, spectrum, phones, status |
| `data/calculator_defaults.csv` | reference | Default inputs of the operator value calculator |

## Update the data
1. Edit `data/d2d_share_by_country.csv` or `data/revenue_forecast.csv`.
2. Run `python3 scripts/build.py` to update `index.html` and `embed/framer-embed.html`.
3. Text, the model table, milestones and calculator defaults live in `index.html`; keep the
   reference CSVs in step when you change them.
4. Update the status date and the Sources section.

To use the page in Framer: add an **Embed** component, set **Type: HTML**, paste the contents of
`embed/framer-embed.html`, and set the embed height (about 5,600 px desktop, 7,580 px tablet,
11,000 px phone).

## Method and caveats
- "Live" means commercially available somewhere, not everywhere; features vary by carrier, country
  and phone.
- Forecasts differ by scope (wholesale vs retail, consumer vs IoT), so compare growth rates, not totals.
- Revenue years between 2025 and 2030 are interpolated at the report's 33% annual growth rate.
- The calculator is illustrative: add-on revenue = subscribers × attach rate × price × 12;
  retained revenue = subscribers × share with access × churn reduction × 12 × ARPU × 6.

## Sources
FCC Supplemental Coverage from Space Report and Order (Mar 2024); Ookla D2D marketplace analyses
(2026); SpaceX S-1 (Mar 2026); Analysys Mason, Research and Markets and ABI Research forecasts;
GSMA Mobile Economy Latin America 2026; carrier and press sources for T-Mobile, AT&T, One NZ, AST
SpaceMobile, Skylo, Apple/Globalstar. Full links are in the page's Sources section.

## License
Code: [MIT](LICENSE). Analysis, diagrams and images: [CC BY 4.0](LICENSE-CONTENT.md), credit
"Gabriel Alcedo Ascencios, gabrielalcedo.com". Third-party figures belong to their sources.

## Contributing
Status changes fast. If a service launches, a figure updates or something is wrong, open an issue
with the **Data update** template or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

---
Built by **Gabriel Alcedo Ascencios**: network strategy, data science and telecom partnerships.
[gabrielalcedo.com](https://gabrielalcedo.com) · [LinkedIn](https://www.linkedin.com/in/gabriel-alcedo)
