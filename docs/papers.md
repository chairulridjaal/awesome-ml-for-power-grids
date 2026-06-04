# Papers and Surveys

> Curated reading list for machine learning on power grids. The goal is not exhaustiveness; it is to point to papers worth knowing.

Format: title, authors or lead author, venue/year when known, and why it matters.

## Start here

- **[Tackling Climate Change with Machine Learning](https://arxiv.org/abs/1906.05433)** · Rolnick et al., 2019  
  The Climate Change AI framing paper; the power and energy sections are short but useful.

- **[Machine Learning for Power Systems: A Review](https://arxiv.org/abs/2011.06325)** · Ibrahim et al., 2020  
  Broad entry point for ML applications in power systems.

- **[When Physics Meets Machine Learning: A Survey of Physics-Informed Machine Learning for Power Systems](https://arxiv.org/abs/2310.06303)** · Misyris et al., 2023  
  Best starting point for physics-informed grid ML.

- **[Relational inductive biases, deep learning, and graph networks](https://arxiv.org/abs/1806.01261)** · Battaglia et al., 2018  
  Not grid-specific, but essential for understanding GNNs on physical networks.

## Load and demand forecasting

- **[Density forecasting for long-term peak electricity demand](https://ieeexplore.ieee.org/document/5491339)** · Hyndman and Fan, IEEE TPWRS, 2010  
  Classic probabilistic peak-demand forecasting reference.

- **[Probabilistic load forecasting: A review and outlook](https://arxiv.org/abs/2009.00658)** · Hong and Fan, 2020  
  Standard reference for probabilistic load forecasting.

- **[Forecasting: Principles and Practice](https://otexts.com/fpp3/)** · Hyndman and Athanasopoulos  
  Free textbook for forecasting fundamentals.

- **[Deep learning for time series forecasting: a survey](https://arxiv.org/abs/2004.10408)** · Torres et al., 2020  
  General deep time-series survey; useful for load and renewable forecasting.

## Renewable generation forecasting

- **A review of solar power forecasting methods** · Yang et al., Renewable and Sustainable Energy Reviews, 2022  
  Broad solar forecasting survey; useful for selecting horizons, inputs, and baselines.

- **[An Introduction to Probabilistic Solar Radiation Forecasting](https://ieeexplore.ieee.org/document/9142051)** · Hong et al., IEEE PESGM, 2020  
  Good starting point for probabilistic solar forecasting.

- **A review of wind power and wind speed forecasting with deep learning** · Wang et al., Renewable and Sustainable Energy Reviews, 2020  
  Useful deep-learning wind forecasting survey.

- **[Sub-seasonal forecasting with more than a week lead time](https://arxiv.org/abs/2405.17565)** · Mouatadid et al., 2024  
  Relevant for longer-horizon planning features.

## Optimal power flow and learning-augmented optimization

- **[Learning to Solve AC Optimal Power Flow](https://arxiv.org/abs/1910.06143)** · Baker et al., 2020  
  Core ML-for-AC-OPF reference.

- **[DeepOPF: Deep Neural Network for DC Optimal Power Flow](https://arxiv.org/abs/1810.03261)** · Pan et al., 2019  
  Widely cited early neural OPF surrogate work.

- **[OPF-Learn: An Open-Source Framework for Creating Representative AC Optimal Power Flow Datasets](https://arxiv.org/abs/2111.01228)** · Chehreghani et al., 2022  
  Useful for dataset generation and benchmark discipline.

- **[Topology-aware Graph Neural Networks for Learning the AC-OPF](https://arxiv.org/abs/2103.10955)** · Xiong et al., 2021  
  Representative GNN approach to OPF.

- **[Self-Attending Reinforcement Learning for Optimal Power Flow](https://arxiv.org/abs/2303.03017)** · Park and Van Hentenryck, 2023  
  RL framing for OPF-style control.

- **Learning-enhanced optimization checklist**  
  Treat any OPF surrogate as incomplete unless it reports feasibility rate, optimality gap, runtime vs. solver, solver tolerance, and out-of-distribution tests.

## State estimation, topology, and bad data

- **State Estimation in Power Systems: A Review** · Zhao et al., IEEE TPWRS, 2020  
  Good entry point for classical and modern state-estimation framing.

- **[Topology Identification using Graph Neural Networks](https://arxiv.org/abs/2107.01675)** · Giannopoulos and Kon, 2021  
  GNN-based topology identification.

- **[Data-Driven Power Flow Linearization via Graph Neural Networks](https://arxiv.org/abs/2003.04734)** · Giannopoulos et al., 2020  
  Useful connection between grid structure and learned approximations.

- **[Cavraro et al. topology/state-estimation work](https://arxiv.org/abs/2110.02114)**  
  Relevant to distribution-grid topology and state estimation from data.

## Reinforcement learning for grid control

- **[Reinforcement learning for electric power system decision-making: a comprehensive review](https://arxiv.org/abs/2210.07935)** · Zhang et al., 2023  
  Broad survey for RL in power systems.

- **[CommonPower: A framework for safe RL benchmark on power systems](https://arxiv.org/abs/2208.02730)** · Markgraf et al., 2022  
  Safe RL benchmark framing.

- **[Multi-Agent Reinforcement Learning for Volt/Var Control in Distribution Systems](https://arxiv.org/abs/2110.02592)** · Subramanian et al., 2022  
  Multi-agent distribution-control reference.

- **[VolVar: RL for Volt-VAR Control](https://arxiv.org/abs/2204.04215)** · Wang et al., 2022  
  Representative RL voltage-control work.

## Demand response, buildings, and EVs

- **A review of demand response for building energy management** · Chen et al., Applied Energy, 2021  
  Good building demand-response survey.

- **CityLearn: A Tutorial on Reinforcement Learning Control for Grid-Interactive Efficient Buildings** · Nweye et al., Energy and Buildings, 2023  
  Benchmark/tutorial paper for building flexibility.

- **[Real-time bidding in continuous-time for power markets](https://arxiv.org/abs/1902.06749)** · Jiang and Powell, 2019  
  Useful for EVs, storage, and market participation.

## Fault, anomaly, and cyber-physical security

- **[A Survey of Anomaly Detection in Power Systems](https://ieeexplore.ieee.org/document/9234013)** · Ibrahim et al., IEEE TPWRS, 2020  
  Good starting survey for anomaly detection in power systems.

- **[Detection of False Data Injection Attacks in Smart Grids](https://arxiv.org/abs/2004.06728)** · Koppel et al., 2020  
  Representative false-data-injection detection paper.

## Storage and batteries

- **[Data-driven prediction of battery cycle life before capacity degradation](https://doi.org/10.1038/s41560-019-0356-8)** · Severson et al., Nature Energy, 2019  
  Foundational battery lifetime prediction paper.

- **[BESS optimization survey](https://arxiv.org/abs/2310.01344)** · Pereira et al., 2023  
  Entry point for battery energy storage optimization.

## Power quality and stability

- **[Machine Learning for Power System Oscillations](https://arxiv.org/abs/1806.07363)** · Markovic et al., 2018  
  Representative ML-for-oscillation-detection work.

- **Power system inertia and low-inertia grids**  
  Add papers here only when they include PMU/event data, dynamics simulation, or clear stability metrics.

## Carbon-aware scheduling

- **Carbon-Aware Computing for Datacenters** · Radovanovic et al., 2021  
  Important framing for shifting flexible compute based on grid carbon intensity.

- **[The Carbon Footprint of Machine Learning Training Will Plateau, Then Shrink](https://ieeexplore.ieee.org/document/9635587)** · Patterson et al., IEEE Computer, 2022  
  Useful counterpoint for ML-training emissions discussions.

## Time-series foundation models

- **[TimeGPT-1](https://arxiv.org/abs/2310.03589)** · Garza and Mergenthaler-Canseco, 2023  
  API-based time-series foundation model.

- **[TimesFM](https://arxiv.org/abs/2310.10688)** · Das et al., Google, 2024  
  Decoder-only time-series foundation model.

- **[Chronos](https://arxiv.org/abs/2403.07815)** · Ansari et al., Amazon, 2024  
  Tokenization-based time-series foundation model.

- **[Moirai](https://arxiv.org/abs/2402.02575)** · Woo et al., Salesforce, 2024  
  Universal forecasting foundation model.

- **[Time-LLM](https://arxiv.org/abs/2310.01728)** · Jin et al., ICLR 2024  
  Reprogramming LLMs for time-series forecasting.

## LLMs for grid operations

- **[Large Language Models for Power System Applications](https://arxiv.org/abs/2404.16064)** · Wang et al., 2024  
  Survey-style entry point for LLMs in power systems.

- **[LLM-Personalize](https://arxiv.org/abs/2404.06944)** · 2024  
  Example of LLM-driven customization for power-system workflows.

## Edge AI and tiny ML

- **[MCUNet: Tiny Deep Learning on IoT Devices](https://arxiv.org/abs/2007.10319)** · Lin et al., NeurIPS 2020  
  Foundational tiny deep-learning system paper.

- **TinyML: Progress and Frontiers** · Banbury et al., IEEE Micro, 2021  
  Good overview for edge inference constraints.

## Track the latest

- arXiv search with categories `eess.SY`, `cs.LG`, `cs.AI`, and `stat.ML`.
- [Climate Change AI papers](https://www.climatechange.ai/papers).
- [IEEE PES](https://www.ieee-pes.org/) conferences and journals.
- L2RPN and Grid2Op workshop materials.

When adding papers, prefer works with code, data, clear benchmarks, or strong survey value. See [CONTRIBUTING.md](../.github/CONTRIBUTING.md).
