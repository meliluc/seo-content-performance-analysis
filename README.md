# SEO Content Performance & Long-Term Organic Visibility

![Case study cover](assets/seo_cover.webp)

**Case Study 04 | Google Search Console · Python · SEO Analytics**

## Business context & data scope
SacarCiudadaniaItaliana.com was an Italian citizenship consultancy offering advisory and administrative assistance, accommodation services and support related to judicial proceedings. My professional engagement ran from March 2022 to March 2025. According to my firsthand account, the business ceased operations in March 2025 following regulatory restrictions that substantially narrowed its addressable market. The paid WordPress subscription was subsequently discontinued and the site moved to a free plan; the transition date and subsequent publishing or SEO maintenance activity are unverified.

The available Google Search Console performance window is August 2, 2025 to December 1, 2026, entirely after my engagement. No active-period or peak-period baseline, conversion data or verified estimate of market contraction is available. This is a retrospective analysis of residual organic visibility, not a causal evaluation of SEO, regulation or platform changes. Keep the data and outputs private pending authorization.

## Key findings

| Metric | Result |
|---|---:|
| Property clicks | 138,052 |
| Property impressions | 9,434,770 |
| Property CTR | 1.46% |
| Authored URLs identified | 68 |
| Clicks on authored URLs | 55,986 |
| Impressions on authored URLs | 3,657,435 |
| Authored URL CTR | 1.53% |
| Share of exported URL clicks | 40.13% |
| Authored URLs with average position ≤ 10 | 60 |

Property and URL aggregations differ; the URL share uses exported URL clicks as denominator. Authorship is manually labeled; 791 of 1,000 exported URLs remain unidentified. Comparisons are descriptive, not adjusted for age, topic or demand.

## Analysis workflow

| Notebook | Scope |
|---|---|
| [01 SEO Overview](01_SEO_Overview.ipynb) | Global trends, markets and devices |
| [02 Content Performance](02_Content_Performance.ipynb) | Exact URL join, authorship and visibility |
| [03 Keyword Analysis](03_Keyword_Analysis.ipynb) | 11 selected articles; exploratory CTR screening |
| [04 Technical SEO](04_Technical_SEO.ipynb) | Index coverage and sampled link reports |

## Visual findings

![Analysis chart](visualizations/01_01.webp)

![Analysis chart](visualizations/01_02.webp)

![Analysis chart](visualizations/01_03.webp)

![Analysis chart](visualizations/02_01.webp)

![Analysis chart](visualizations/03_01.webp)

![Analysis chart](visualizations/04_01.webp)

## Recommendations

Prioritize verification of high-impression, low-CTR queries; review content accuracy after regulatory changes; inspect index exclusions and broken URLs before remediation. These are exploratory opportunities, not measured improvements or a proposal to restart the business.

## Reproducibility and confidentiality

Install `requirements.txt` and place the original Search Console Excel exports in `data/`. Raw data are intentionally excluded. Notebook outputs and derived metrics are also confidential pending permission. Query exports may omit anonymized queries and truncate rows; average position is not a fixed ranking. No conversion or revenue attribution is possible.

[Executive summary](reports/seo_executive_summary.pdf)
