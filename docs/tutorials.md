# Tutorials

> Runnable, end-to-end tutorials for ML on power grids and adjacent climate/energy problems.

The preferred tutorial format is the Climate Change AI model: a self-contained repository, runnable notebook, dependencies, slides or talk when available, and citation metadata. This page links out instead of duplicating tutorial code.

Use Cmd-F / Ctrl-F tags: `[foundational]`, `[intermediate]`, `[advanced]`, `[python]`, `[colab]`, `[no-gpu]`, `[forecasting]`, `[opf]`, `[rl]`, `[buildings]`.

## CCAI power and energy tutorials

### Foundational

- **[AI for Optimal Power Flow](https://github.com/climatechange-ai-tutorials/optimal-power-flow)** · CCAI Summer School 2024 · `[python]` `[opf]` `[foundational]`  
  Train a neural network to approximate AC-OPF solutions on a power-network test case.

- **[Smart Meter Data Analytics](https://github.com/climatechange-ai-tutorials/smart-meter-analytics)** · ICLR 2023 · `[python]` `[forecasting]` `[foundational]`  
  Practical ML workflows for residential smart-meter data.

- **[CityLearn: RL for Grid-Interactive Efficient Buildings](https://github.com/climatechange-ai-tutorials/citylearn)** · ICLR 2023 · `[python]` `[rl]` `[buildings]`  
  Control building energy flexibility with simple to advanced agents.

- **[Estimating Coal Power Plant Operation from Satellite Images](https://github.com/climatechange-ai-tutorials/coal-power-mrv)** · CCAI Summer School 2024 · `[python]` `[remote-sensing]`  
  Computer vision for power-plant activity monitoring and emissions MRV.

- **[Reducing Your Climate Impact When Training ML Models](https://github.com/climatechange-ai-tutorials/tracking-ml-emissions)** · CCAI Summer School 2023 · `[python]` `[carbon]`  
  Measure and reduce ML training emissions with CodeCarbon-style tooling.

### Intermediate

- **[Empowering Safe Reinforcement Learning for Power System Control with CommonPower](https://github.com/climatechange-ai-tutorials/commonpower-safe-rl)** · ICLR 2024 · `[python]` `[rl]` `[safety]`  
  Benchmark safe RL algorithms for power-system control.

- **[ZEVi: Zero-Emission Vehicle Intelligence](https://github.com/climatechange-ai-tutorials/zevi)** · NeurIPS 2023 · `[python]` `[ev]` `[optimization]`  
  Model EV charging and dispatch with optimization, MDPs, and RL.

- **[AI-Powered Measurement and Verification](https://github.com/climatechange-ai-tutorials/counterfactual-models-energy-saving)** · NeurIPS 2025 · `[python]` `[buildings]` `[causal]`  
  Build counterfactual baselines for building energy savings with uncertainty.

### Adjacent climate tutorials useful for grid ML

- **[ClimateLearn](https://github.com/climatechange-ai-tutorials/climatelearn)** · NeurIPS 2022 · `[python]` `[weather]`  
  Weather and climate prediction workflows relevant to renewable forecasting.

- **[FourCastNet](https://github.com/climatechange-ai-tutorials/fourcastnet)** · NeurIPS 2022 · `[python]` `[weather]`  
  AI weather emulation for short- to medium-range forecasts.

- **[PiggyCast](https://github.com/climatechange-ai-tutorials/piggy-cast)** · NeurIPS 2025 · `[python]` `[forecasting]`  
  Stack numerical and AI weather forecasts with tree-based models.

## Framework tutorials

### Power-system modeling

- [pandapower getting started](https://www.pandapower.org/start/) · `[foundational]`
- [PyPSA documentation](https://docs.pypsa.org/latest/) · `[foundational]`
- [PyPSA-Eur documentation](https://pypsa-eur.readthedocs.io/) · `[advanced]`
- [Grid2Op documentation](https://grid2op.readthedocs.io/) · `[intermediate]`

### ML libraries

- [Darts documentation](https://unit8co.github.io/darts/) · forecasting
- [NeuralForecast documentation](https://nixtlaverse.nixtla.io/neuralforecast/) · neural forecasting
- [PyTorch Geometric tutorials](https://pytorch-geometric.readthedocs.io/en/latest/get_started/introduction.html) · graph ML
- [Stanford CS224W](http://web.stanford.edu/class/cs224w/) · graph ML fundamentals
- [DeepXDE documentation](https://deepxde.readthedocs.io/) · physics-informed ML

## ASEAN and Indonesia tutorial backlog

These are good first community contributions because they produce regional value quickly.

- [ ] **PLN RUPTL 2025-2034 data extraction:** parse generation-addition tables from the PDF, clean province/system names, and publish a reproducible CSV.
- [ ] **Tropical PV forecasting:** combine ERA5 or CAMS irradiance, BMKG weather data, and PV output where available; compare persistence, LightGBM, and TFT.
- [ ] **Indonesia electricity dashboard:** use PLN Statistics, ESDM open data, and ACE data to visualize generation mix, peak demand, losses, and regional growth.
- [ ] **Islanded microgrid control:** build a small diesel-solar-battery simulator for NTT, Maluku, or Papua-like load profiles; benchmark rule-based dispatch vs. RL.
- [ ] **Bahasa Indonesia starter notebook:** explain buses, loads, generators, power flow, and load forecasting with a toy `pandapower` network.

## Wanted tutorials

Tier 1: high impact and scoped to 1-2 weeks.

- [ ] **GNN for AC-OPF on an IEEE 118-bus system:** extend the CCAI OPF tutorial, compare against a solver baseline, and report feasibility rate and optimality gap.
- [ ] **Probabilistic solar forecasting:** train LightGBM/TFT/NGBoost, report CRPS and prediction interval coverage.
- [ ] **L2RPN entry guide:** install Grid2Op, run a baseline agent, train a simple PPO agent, and explain submission mechanics.
- [ ] **PMU-based fault detection:** generate synthetic PMU events from a test system, train a 1D CNN, and compare against threshold rules.

Tier 2: research-grade or infrastructure-heavy.

- [ ] **Federated load forecasting:** simulate substations or feeders as clients, compare local-only vs. federated training.
- [ ] **Topology identification:** infer topology or admittance structure from voltage/current time series.
- [ ] **TinyML load forecaster:** quantize a small model and report latency, memory, and accuracy on an edge device.

See [.github/CONTRIBUTING.md](../.github/CONTRIBUTING.md) before adding a tutorial.
