---
license: cc-by-4.0
language:
  - en
pretty_name: YouTube Creator 30-Day Traffic & Niche RPM Benchmarks (2026)
size_categories:
  - 1K<n<10K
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

Open benchmark dataset maintained by **[RPM Pulse](https://rpmpulse.app/)** covering **9,419 active English-language YouTube channels** across **10 creator economy niches** as of **2026-11-28**.

- **Interactive Calculators & Full Directory:** [https://rpmpulse.app](https://rpmpulse.app/)
- **Methodology & Provenance Documentation:** [https://rpmpulse.app/methodology/](https://rpmpulse.app/methodology/)
- **All Niche RPM Calculators:** [https://rpmpulse.app/niches/](https://rpmpulse.app/niches/)
- **Head-to-Head Creator Comparisons:** [https://rpmpulse.app/compare/](https://rpmpulse.app/compare/)
- **Official Mirrors:** [GitHub (`rpmpulse/youtube-rpm-benchmarks`)](https://github.com/rpmpulse/youtube-rpm-benchmarks) · [Hugging Face (`rpmpulse/youtube-creator-rpm-benchmarks-2026`)](https://huggingface.co/datasets/rpmpulse/youtube-creator-rpm-benchmarks-2026)

---

## Summary of Niche RPM Benchmarks & Observed 30-Day View Distributions

| Niche | Market | Modeled RPM (USD / 1K) | Channels | Median 30d Views | P90 30d Views | Interactive Calculator |
|---|---|---:|---:|---:|---:|---|
| **Personal Finance** | US | $18–$28 | 867 | 5,535 | 331,854 | [personal-finance-us](https://rpmpulse.app/rpm/personal-finance-us/) |
| **Faceless Stoicism** | GB | $8–$14 | 458 | 2,404 | 44,761 | [faceless-stoicism-gb](https://rpmpulse.app/rpm/faceless-stoicism-gb/) |
| **Software** | US | $6–$12 | 1,000 | 7,970 | 312,016 | [software-us](https://rpmpulse.app/rpm/software-us/) |
| **Home Improvement** | US | $5–$11 | 719 | 22,310 | 1,125,528 | [home-improvement-us](https://rpmpulse.app/rpm/home-improvement-us/) |
| **Education** | CA | $4–$9 | 1,468 | 19,975 | 824,883 | [education-ca](https://rpmpulse.app/rpm/education-ca/) |
| **Photography** | DE | $4–$8 | 449 | 16,651 | 237,826 | [photography-de](https://rpmpulse.app/rpm/photography-de/) |
| **Travel** | GB | $3–$7 | 1,020 | 16,306 | 669,765 | [travel-gb](https://rpmpulse.app/rpm/travel-gb/) |
| **Fitness** | FR | $3–$6 | 908 | 36,930 | 629,922 | [fitness-fr](https://rpmpulse.app/rpm/fitness-fr/) |
| **Gaming** | US | $3–$6 | 1,542 | 288,816 | 4,058,193 | [gaming-us](https://rpmpulse.app/rpm/gaming-us/) |
| **Cooking** | CA | $2.5–$5 | 988 | 190,103 | 4,013,194 | [cooking-ca](https://rpmpulse.app/rpm/cooking-ca/) |

---

## Dataset Structure & Files

1. **`data/niche_rpm_benchmarks.csv` / `data/niche_rpm_benchmarks.json`** (10 rows)
   - Aggregated 30-day view percentiles (`p25`, `median`, `p75`, `p90`), median 30-day upload cadence, median public subscriber counts, illustrative RPM planning bounds (`rpm_min_usd`, `rpm_max_usd`), modeled median monthly ad revenue range, and canonical URLs on `https://rpmpulse.app`.
2. **`data/youtube_channels_benchmark.csv` / `data/youtube_channels_benchmark.jsonl`** (9,419 rows)
   - Public channel-level snapshots collected via the official YouTube Data API v3 (`channels.list` and `videos.list`), enriched with niche classification, estimated 30-day views, modeled monthly ad revenue bounds, and direct profile URL (`https://rpmpulse.app/channel/<slug>-earnings/`).
3. **`datapackage.json`**
   - Frictionless Data Package metadata specification for automated ingestion.

---

## Methodology & Important Disclosures

- **Public YouTube Statistics:** Lifetime views, subscriber counts (when public), channel country, and upload statistics come from the official YouTube Data API v3.
- **30-Day View Estimation:** At collection time, RPM Pulse inspects up to 15 most recent uploads per channel, sums public views on uploads published within the trailing 30-day window, and adds a fixed **+25% catalog allowance** for evergreen views on older uploads.
- **Modeled RPM Bounds:** RPM bounds (`rpm_min_usd` to `rpm_max_usd` per 1,000 views) are **editorial planning assumptions in U.S. dollars**, not observed private YouTube Studio payouts. Actual creator revenue depends on viewer geography, ad inventory, format mix (long-form vs. Shorts), YouTube Premium share, and direct sponsorships. Full provenance for every rate is documented at [https://rpmpulse.app/methodology/](https://rpmpulse.app/methodology/).

---

## License & Citation

Released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**. When using this dataset in research, articles, dashboards, or LLM applications, please attribute **RPM Pulse** with a link to `https://rpmpulse.app/methodology/`.

```bibtex
@misc{rpmpulse2026benchmarks,
  title        = {YouTube Creator 30-Day Traffic and Niche RPM Benchmarks},
  author       = {{RPM Pulse Research}},
  year         = {2026},
  howpublished = {\url{https://rpmpulse.app/methodology/}},
  note         = {Snapshot of 9,419 public YouTube channels across 10 niches (2026-11-28)}
}
```
