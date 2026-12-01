---
license: cc-by-4.0
language:
  - en
pretty_name: YouTube Creator 30-Day Traffic & Niche RPM Benchmarks (2026)
size_categories:
  - 10K<n<100K
task_categories:
  - tabular-regression
  - other
tags:
  - youtube
  - creator-economy
  - rpm
  - cpm
  - ad-revenue
  - benchmarks
  - social-media
configs:
  - config_name: channels
    data_files:
      - split: train
        path: data/youtube_channels_benchmark.csv
  - config_name: niche_benchmarks
    data_files:
      - split: train
        path: data/niche_rpm_benchmarks.csv
---

# YouTube Creator 30-Day Traffic & Niche RPM Benchmarks (2026)

Open benchmark dataset maintained by **[RPM Pulse](https://rpmpulse.app/)** covering **15,827 active English-language YouTube channels** across **10 creator economy niches** as of **2026-11-30**.

- **Interactive Research Hub & Directory:** [https://rpmpulse.app/research/](https://rpmpulse.app/research/) · [https://rpmpulse.app/niches/](https://rpmpulse.app/niches/) · [https://rpmpulse.app/compare/](https://rpmpulse.app/compare/)
- **Methodology & Provenance Documentation:** [https://rpmpulse.app/methodology/](https://rpmpulse.app/methodology/)
- **LLM & AI Citation Reference:** [https://rpmpulse.app/llms.txt](https://rpmpulse.app/llms.txt) · [https://rpmpulse.app/llms-full.txt](https://rpmpulse.app/llms-full.txt)
- **Permanent DOIs:** [Zenodo (`10.5281/zenodo.24635114`)](https://doi.org/10.5281/zenodo.24635114) · [Figshare (`10.6084/m9.figshare.35147824`)](https://doi.org/10.6084/m9.figshare.35147824) · [Harvard Dataverse (`10.7910/DVN/R5K6LL`)](https://doi.org/10.7910/DVN/R5K6LL)
- **Official Mirrors & Profiles:** [Harvard Dataverse Collection](https://dataverse.harvard.edu/dataverse/rpmpulse) · [GitHub](https://github.com/rpmpulse/youtube-rpm-benchmarks) · [Hugging Face](https://huggingface.co/datasets/rpmpulse/youtube-creator-rpm-benchmarks-2026) · [Kaggle](https://www.kaggle.com/datasets/rpmpulse/youtube-creator-rpm-benchmarks-2026) · [Observable](https://observablehq.com/@rpmpulse/youtube-creator-30-day-views-niche-rpm-benchmarks-2026) · [Product Hunt](https://www.producthunt.com/@rpmpulse)

---

## 6 Free Interactive YouTube Creator Tools on RPM Pulse

- **[Instant @Handle & Channel Earnings Estimator](https://rpmpulse.app/)** (`/`): Instant YouTube earnings lookup across indexed profiles with live YouTube Data API v3 fallback.
- **[YouTube Channel Money & RPM Modifier Calculator](https://rpmpulse.app/calculator/)** (`/calculator/`): Standalone calculator with Tier-1 geo-mix, Q1/Q4 seasonality, and 8+ minute mid-roll modifiers.
- **[Shorts vs. Long-Form RPM, Engaged Views & YPP 90-Day Calculator](https://rpmpulse.app/shorts-rpm-calculator/)** (`/shorts-rpm-calculator/`): Post-March 31, 2025 Shorts Engaged Views (~40%), 45% Creator Pool RPM, and 10M 90-day YPP velocity.
- **[YouTube Sponsorship Rate Card & Media Kit Builder](https://rpmpulse.app/sponsorship-calculator/)** (`/sponsorship-calculator/`): Niche commercial CPM tiers, walk-away floor, paid ads whitelisting (+30%), and exclusivity (+25%).
- **[Channel Percentile Rank (p10–p90) & Free Outlier Explorer](https://rpmpulse.app/benchmarks/)** (`/benchmarks/`): Peer view and revenue percentiles across 5 subscriber cohorts plus >=1.8x views/sub outlier discovery.
- **[Full-Time YouTube P&L & January Q1 Stress Test Calculator](https://rpmpulse.app/full-time-calculator/)** (`/full-time-calculator/`): Net take-home salary planner after taxes, production costs, 1.5x safety buffer, and Q1 -35% RPM slump.

---

## Summary of Niche RPM Benchmarks & Observed 30-Day View Distributions

| Niche | Market | Modeled RPM (USD / 1K) | Channels | Median 30d Views | P90 30d Views | Interactive Calculator |
|---|---|---:|---:|---:|---:|---|
| **Personal Finance** | US | $18–$28 | 1,189 | 3,611 | 228,008 | [personal-finance-us](https://rpmpulse.app/rpm/personal-finance-us/) |
| **Faceless Stoicism** | GB | $8–$14 | 567 | 2,021 | 38,007 | [faceless-stoicism-gb](https://rpmpulse.app/rpm/faceless-stoicism-gb/) |
| **Software** | US | $6–$12 | 1,495 | 5,031 | 216,373 | [software-us](https://rpmpulse.app/rpm/software-us/) |
| **Home Improvement** | US | $5–$11 | 970 | 15,882 | 895,913 | [home-improvement-us](https://rpmpulse.app/rpm/home-improvement-us/) |
| **Education** | CA | $4–$9 | 2,741 | 17,028 | 577,469 | [education-ca](https://rpmpulse.app/rpm/education-ca/) |
| **Photography** | DE | $4–$8 | 558 | 15,288 | 233,445 | [photography-de](https://rpmpulse.app/rpm/photography-de/) |
| **Travel** | GB | $3–$7 | 1,196 | 14,162 | 578,198 | [travel-gb](https://rpmpulse.app/rpm/travel-gb/) |
| **Fitness** | FR | $3–$6 | 1,416 | 25,058 | 506,736 | [fitness-fr](https://rpmpulse.app/rpm/fitness-fr/) |
| **Gaming** | US | $3–$6 | 4,258 | 178,177 | 2,263,913 | [gaming-us](https://rpmpulse.app/rpm/gaming-us/) |
| **Cooking** | CA | $2.5–$5 | 1,437 | 78,323 | 2,806,017 | [cooking-ca](https://rpmpulse.app/rpm/cooking-ca/) |

---

## Dataset Structure & Files

1. **`data/niche_rpm_benchmarks.csv` / `data/niche_rpm_benchmarks.json`** (10 rows)
   - Aggregated 30-day view percentiles (`p25`, `median`, `p75`, `p90`), median 30-day upload cadence, median public subscriber counts, illustrative RPM planning bounds (`rpm_min_usd`, `rpm_max_usd`), modeled median monthly ad revenue range, and canonical URLs on `https://rpmpulse.app`.
2. **`data/youtube_channels_benchmark.csv` / `data/youtube_channels_benchmark.jsonl`** (15,827 rows)
   - Public channel-level snapshots collected via the official YouTube Data API v3 (`channels.list` and `videos.list`), enriched with niche classification, estimated 30-day views, modeled monthly ad revenue bounds, and direct profile URL (`https://rpmpulse.app/channel/<slug>-earnings/`).
3. **`datapackage.json` / `CITATION.cff` / `dataset-metadata.json`**
   - Frictionless Data Package specification, CFF 1.2.0 academic citation manifest, and Kaggle dataset metadata card for automated ingestion and citation.

---

## Methodology & Important Disclosures

- **Public YouTube Statistics:** Lifetime views, subscriber counts (when public), channel country, and upload statistics come from the official YouTube Data API v3.
- **30-Day View Estimation:** At collection time, RPM Pulse inspects up to 15 most recent uploads per channel, sums public views on uploads published within the trailing 30-day window, and adds a fixed **+25% catalog allowance** for evergreen views on older uploads.
- **Modeled RPM Bounds:** RPM bounds (`rpm_min_usd` to `rpm_max_usd` per 1,000 views) are **editorial planning assumptions in U.S. dollars**, not observed private YouTube Studio payouts. Actual creator revenue depends on viewer geography, ad inventory, format mix (long-form vs. Shorts), YouTube Premium share, and direct sponsorships. Full provenance for every rate is documented at [https://rpmpulse.app/methodology/](https://rpmpulse.app/methodology/) and summarized for AI assistants at [https://rpmpulse.app/llms.txt](https://rpmpulse.app/llms.txt).

---

## License & Citation

Released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**.

**APA:**
> RPM Pulse (2026), YouTube Creator Earnings & RPM Benchmarks Dataset, CC BY 4.0, https://doi.org/10.5281/zenodo.24635114 (Figshare: https://doi.org/10.6084/m9.figshare.35147824; Harvard Dataverse: https://doi.org/10.7910/DVN/R5K6LL; Methodology: https://rpmpulse.app/methodology/).

```bibtex
@dataset{rpmpulse2026benchmarks,
  author    = {{RPM Pulse}},
  title     = {YouTube Creator Earnings \& RPM Benchmarks Dataset},
  year      = {2026},
  publisher = {RPM Pulse / Zenodo / Harvard Dataverse},
  doi       = {10.5281/zenodo.24635114},
  url       = {https://rpmpulse.app/methodology/},
  license   = {CC BY 4.0},
  note      = {Snapshot of 15,827 public YouTube channels across 10 niches (2026-11-30). Figshare DOI: 10.6084/m9.figshare.35147824; Harvard Dataverse DOI: 10.7910/DVN/R5K6LL}
}
```
