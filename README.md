# Awesome ML for Power Grids [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated learning hub for **machine learning for power grids**: forecasting, state estimation, optimal power flow, reinforcement learning control, datasets, tools, papers, benchmarks, and ASEAN case studies.

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](.github/CONTRIBUTING.md)

## Contents

- [Why this exists](#why-this-exists)
- [What belongs here](#what-belongs-here)
- [Start here](#start-here)
- [Repository map](#repository-map)
- [Subject areas](#subject-areas)
- [Quality bar](#quality-bar)
- [Flagship examples](#flagship-examples)
- [Contributing](#contributing)
- [License](#license)

## Why this exists

Machine learning on power systems is moving fast: graph neural networks for optimal power flow, reinforcement learning for grid control, physics-informed forecasting, foundation models for time series, and LLM-assisted grid operations. The hard part is not finding one paper; it is finding the right tutorial, dataset, tool, benchmark, and deployment caveat for the problem in front of you.

This repo is inspired by the [Climate Change AI](https://www.climatechange.ai/) wiki/tutorial model: a practitioner-first learning hub, narrowed to ML for electric grids. It is built for ML researchers and engineers working on grid problems, with an ASEAN and Indonesia anchor for regional data, use cases, and students.

## What belongs here

This is not a generic energy-AI bookmark dump. Resources should help someone working on electric grids choose a tool, dataset, paper, benchmark, tutorial, or project direction faster.

- In scope: load and renewable forecasting, OPF, state estimation, RL control, demand flexibility, distribution systems, markets, storage, stability, edge AI, and carbon-aware grid scheduling.
- Out of scope: generic AI listicles, vendor marketing pages, private-data-only demos, and papers with no clear grid relevance or reproducibility value.
- Regional scope: global resources first, with extra care for Indonesia and ASEAN because those entry points are harder to find.

## Start here

1. Browse the [docs index](docs/README.md) for the full structure.
2. Read the [learning path](docs/learning-path.md) if you are new to power systems or new to ML.
3. Pick a problem from [subject areas](docs/subject-areas.md): load forecasting, OPF, state estimation, RL control, demand response, storage, stability, markets, edge AI, and more.
4. Use [tutorials](docs/tutorials.md), [tools](docs/tools.md), [datasets](docs/datasets.md), [papers](docs/papers.md), and [benchmarks](docs/benchmarks.md) to build a reproducible project.
5. If you work in Southeast Asia, start with the [ASEAN Spotlight](docs/asean-spotlight.md) and the [ASEAN / Indonesia datasets](docs/datasets.md#asean--indonesia-specific).

## Repository map

| File                                               | Use it for                                                                 |
| -------------------------------------------------- | -------------------------------------------------------------------------- |
| [docs/README.md](docs/README.md)                   | Documentation index and common navigation paths                            |
| [docs/learning-path.md](docs/learning-path.md)     | 12-week curriculum from fundamentals to first contribution                 |
| [docs/subject-areas.md](docs/subject-areas.md)     | Problem-first taxonomy and entry points                                    |
| [docs/tutorials.md](docs/tutorials.md)             | CCAI-style tutorials, framework tutorials, wanted tutorials                |
| [docs/tools.md](docs/tools.md)                     | Power-system, ML, forecasting, RL, GNN, and deployment libraries           |
| [docs/datasets.md](docs/datasets.md)               | Open datasets with license and geography notes                             |
| [docs/papers.md](docs/papers.md)                   | Foundational surveys and curated papers by topic                           |
| [docs/benchmarks.md](docs/benchmarks.md)           | L2RPN, CityLearn, GEFCom, PGLib-OPF, MLPerf Tiny, and more                 |
| [docs/asean-spotlight.md](docs/asean-spotlight.md) | Indonesia and ASEAN-specific data sources, institutions, and project ideas |
| [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) | Contribution style guide                                                   |

## Subject areas

| Area                                        | What it covers                                                   |
| ------------------------------------------- | ---------------------------------------------------------------- |
| Load forecasting                            | Short-term, long-term, probabilistic, residential, industrial    |
| Renewable generation forecasting            | Solar PV, wind, hydro, NWP post-processing, tropical weather     |
| Optimal power flow                          | AC-OPF, DC-OPF, security constraints, ML surrogates, warm starts |
| State estimation and topology               | PMU/SCADA state estimation, topology identification, bad data    |
| Reinforcement learning for grid control     | Voltage, frequency, battery dispatch, microgrid operation        |
| Demand response and flexibility             | EV charging, smart thermostats, V2G, flexibility markets         |
| Fault, anomaly, and cyber-physical security | PMU analytics, equipment failure, false data injection           |
| Energy storage optimization                 | Batteries, degradation, hydrogen, pumped hydro, VPP dispatch     |
| Power quality and stability                 | Oscillations, harmonics, low-inertia grids, PMU monitoring       |
| Electricity markets and unit commitment     | Price forecasting, reserves, congestion, dispatch economics      |
| Carbon-aware scheduling                     | Emissions-aware workloads, marginal emissions, green dispatch    |
| Edge AI for grid operations                 | Embedded inference, substation devices, federated learning       |

## Quality bar

Good entries tell readers what the resource is for, when to use it, and what can go wrong. Datasets need license/access and geography notes. Benchmarks need operational metrics, not only ML metrics. OPF, RL, and control entries should mention feasibility, constraints, or safety when relevant.

## Flagship examples

These examples show the kind of applied, reproducible work this list aims to surface. Maintainer-authored projects are labeled explicitly; community flagship examples are welcome via PR.

- **[Grid2Op / L2RPN](https://github.com/rte-france/grid2op)** — reference open environment for learning-to-operate power networks and reproducing competition agents.
- **[PI-GAT-TCN](https://github.com/chairulridjaal/PI-GAT-TCN)** _(maintainer)_ — physics-informed graph attention network with temporal convolutional encoder for multi-node distribution-grid state forecasting under solar PV uncertainty.
- **[AO-PSO-TFT](https://github.com/chairulridjaal/AO-PSO-TFT)** _(maintainer)_ — hybrid AO-PSO optimized Temporal Fusion Transformer for multi-horizon energy forecasting, with repeated evaluation and baseline comparison.

## Contributing

Useful contributions are link fixes, new tutorials, datasets with license information, tool entries with a clear “when to use this,” benchmark notes, and ASEAN/regional case studies. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

Maintainer: [Mochamad Chairulridjal](https://github.com/chairulridjaal). Community standards are in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

[CC-BY-SA-4.0](LICENSE). Forked, modified, or extended lists are welcome under the same license.

## Acknowledgments

- [Climate Change AI](https://www.climatechange.ai/) for the wiki, tutorial, and subject-area model this list is inspired by.
- [cuge1995/awesome-energy-forecasting](https://github.com/cuge1995/awesome-energy-forecasting), [rebase-energy/awesome-energy-models](https://github.com/rebase-energy/awesome-energy-models), and [open-energy-transition](https://github.com/open-energy-transition) for adjacent cataloging work.
- The L2RPN and Grid2Op communities for a sustained benchmark culture around AI for grid operation.
