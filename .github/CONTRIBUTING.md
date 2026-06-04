# Contributing

Thanks for helping make this a useful, practitioner-first resource for ML on power grids.

## What fits

High-value contributions:

- tutorials with runnable code or notebooks
- datasets with license/access and geography notes
- tools with a clear “use for” and “pick when”
- benchmark notes with metrics and operational caveats
- ASEAN and Indonesia resources with direct source links or exact search terms
- dead-link fixes and factual corrections

Usually not a fit:

- generic “AI in energy” listicles
- vendor posts without durable technical value
- papers with no code, no data, no benchmark, and no survey value
- resources that are not meaningfully about electric grids, power systems, or grid-adjacent flexibility

## File organization

| File                         | What belongs there                                        |
| ---------------------------- | --------------------------------------------------------- |
| `README.md`                  | Landing page, quick start, repo map, subject overview     |
| `docs/README.md`             | Documentation index and maintenance map                   |
| `docs/learning-path.md`      | Curriculum and project sequencing                         |
| `docs/subject-areas.md`      | Problem-first taxonomy and caveats                        |
| `docs/tutorials.md`          | Runnable tutorials and wanted tutorials                   |
| `docs/tools.md`              | Libraries, frameworks, simulators, and deployment tools   |
| `docs/datasets.md`           | Datasets with license/access and geography                |
| `docs/papers.md`             | Surveys and curated papers                                |
| `docs/benchmarks.md`         | Competitions, benchmarks, metrics, and reporting guidance |
| `docs/asean-spotlight.md`    | Indonesia and ASEAN resources and project ideas           |
| `.github/CONTRIBUTING.md`    | Contribution guide                                        |
| `.github/CODE_OF_CONDUCT.md` | Community standards                                       |
| `LICENSE`                    | CC-BY-SA-4.0                                              |

Canonical entries belong in one file. Subject-area pages may reference them briefly, but should link to the canonical Tools, Datasets, Papers, Tutorials, or Benchmarks page for detail.

## Entry style

Each resource should answer:

- **Name:** exact resource name
- **Link:** stable URL
- **What it is:** one sentence
- **Why it matters here:** one sentence tied to ML for power grids
- **Caveat:** license, access, geography, data quality, benchmark risk, or deployment limitation when relevant

Example:

> **[pandapower](https://www.pandapower.org/)**  
> Python library for power flow, OPF, state estimation, short-circuit studies, and network conversion. Pick it when you need a practical Python entry point for power-system simulation; verify solver settings and units before benchmarking.

## Tutorials

Prefer the CCAI-style format:

- `README.md` with title and one-paragraph description
- runnable notebook or script
- dependency file (`requirements.txt`, `environment.yml`, or `pyproject.toml`)
- data download or generation instructions
- baseline model
- evaluation metrics
- license
- citation metadata if applicable

Do not submit notebooks that require private data unless the tutorial also includes a public fallback dataset.

## Datasets

Required metadata:

- source link
- license or access restriction
- geography
- time span and resolution when known
- task fit
- caveats

Be precise. “Open” is not the same as “downloadable,” and “public PDF” is not the same as “machine-readable dataset.”

## Papers

Add a paper only if it is one of:

- foundational or survey-level
- widely used in this niche
- has code, data, or a reproducible benchmark
- fills a clear topic gap

Include title, authors, venue/year when known, link, and one sentence explaining the contribution.

## Pull request checklist

- [ ] Link works in a normal browser session.
- [ ] Internal Markdown links still work after any file move or rename.
- [ ] Entry follows the format of the target file.
- [ ] License/access is stated for datasets.
- [ ] Geography is stated for datasets and regional resources.
- [ ] The resource is not already listed elsewhere.
- [ ] The PR is one logical change.
- [ ] If adding your own repo or paper, disclose that in the PR description.

## Review standard

The bar is: would this help a power-systems-ML practitioner or student in 2026 choose a tool, dataset, paper, benchmark, or project direction faster?

By contributing, you agree to license your contribution under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/), the same license as this repository.
