# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-12-23

### Changed
- Extended the index from 2026-09 to 2026-11: updated `data/raw/num_hits.csv`,
  `data/processed/index.csv`, `data/processed/index.xlsx`, and the coverage end
  dates in `config/sources.csv`. The search query is unchanged.
- Financial Times: both the matching-article and the total counts are now taken from
  the Factiva source "Financial Times (Available to Academic Subscribers Only)" for
  the whole period, in place of "Financial Times". This revises past values: up to
  2026-09 the standardized series has a correlation of 0.998 with version 2.0.1, and
  the largest change in a month is 88 points.

## [2.0.1] - 2026-10-31

### Changed
- Financial Times: total article counts for 2008-01 to 2024-12 are now taken from the
  ETU index, which counts the same newspaper under its Factiva name "Financial Times
  (Available to Academic Subscribers Only)". The REU search returned no total for these
  months; its matching-article counts for them are zero. Updated `data/raw/num_hits.csv`,
  `data/processed/index.csv` and `data/processed/index.xlsx`.

## [2.0.0] - 2026-10-31

### Changed
- Renamed the index to the Rare-Earth Uncertainty (REU) index.
- Citation updated to the published paper (Resources Policy, 2026).
- New search query: the rare-earth and shortage terms are matched in the full
  text rather than the headline and lead paragraph, and articles must be 100 to
  1,999 words long (previously more than 150).
- New source importance weights in `config/sources.csv`.
- Extended the index to 2026-09. It still starts in 2008-01.
- `data/processed/index.csv` and `index.xlsx` hold the two standardized series
  only; the unstandardized series are no longer published.

## [1.1.0] - 2026-10-26

### Added
- `data/processed/index.xlsx` with the computed index in spreadsheet form.

### Changed
- Extended the index from 2026-06 to 2026-07: updated `data/raw/num_hits.csv`,
  `data/processed/index.csv`, `data/processed/index.xlsx`, and the coverage
  end dates in `config/sources.csv`. The search query is unchanged.

## [1.0.0] - 2026-07-31

### Added
- Initial repository for the Rare-Earth Supply Uncertainty (REU) index.
- `config/config.json` documenting the exact boolean search query, language, and
  reporting interval used to build the index.
- `config/sources.csv` listing the media sources with coverage windows and
  importance weights.
- `data/raw/num_hits.csv` with the raw monthly article counts (matching articles
  and total articles) per source.
- `data/processed/index.csv` with the computed index (four series), covering
  2008-01 through 2026-06.
- `README.md` with the methodology, a reproducible `config/` → `data/raw/` →
  `data/processed/` pipeline, and a per-file data dictionary.
- `CITATION.cff` with machine-readable citation metadata (to be updated with the
  journal and DOI upon publication).
- `LICENSE` — Creative Commons Attribution 4.0 International (CC BY 4.0).
- `.gitattributes` for cross-platform LF normalization.
