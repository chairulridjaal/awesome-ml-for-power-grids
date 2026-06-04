# Learning Path: Zero to Contributing in ML for Power Grids

> A 12-week curriculum for going from “I know ML but not power systems” or “I know power systems but not ML” to a first reproducible project.

This path assumes you can write basic Python. If not, do [CS50P](https://cs50.harvard.edu/python/) or [Automate the Boring Stuff](https://automatetheboringstuff.com/) first.

## Stage 0: Power systems fundamentals (2-3 weeks)

**Goal:** understand what a grid is, why it is constrained, and where ML is useful.

**Why it matters:** ML on grids without power-systems literacy often optimizes the wrong objective or ignores feasibility.

### Reading

- **Primary:** Allen J. Wood, Bruce F. Wollenberg, and Gerald B. Sheble, _Power Generation, Operation, and Control_ (3rd ed., 2013), chapters 1-7.
- **Free course:** [MIT OCW 6.061: Introduction to Electric Power Systems](https://ocw.mit.edu/courses/6-061-introduction-to-electric-power-systems-spring-2011/).
- **Reference:** Power Systems Engineering Research Center publications for applied power-system context.

### Milestone

You can explain buses, generators, loads, P/Q injections, power flow, optimal power flow, and unit commitment.

## Stage 1: Python for power systems (1 week)

**Goal:** use the tools power-system researchers and engineers use.

### Tools to install

- **Core:** `pandapower`, `pypsa`, `grid2op`
- **Optimization:** `pyomo`, a solver such as HiGHS or Ipopt
- **Data science:** `pandas`, `numpy`, `matplotlib`, `plotly`, `scikit-learn`, `torch`
- **Notebook environment:** JupyterLab or VS Code with the Jupyter extension

### Tutorials

- [pandapower getting started](https://www.pandapower.org/start/) (30 min): build a small network and run a power flow.
- [PyPSA user guide](https://docs.pypsa.org/latest/user-guide/user-guide/) (45 min): learn the network and optimization model.
- [Grid2Op documentation](https://grid2op.readthedocs.io/) (60 min): understand the RL environment abstraction.

### Milestone

You can load a standard IEEE test case, run a DC or AC power flow, identify overloaded lines, and plot voltages or flows.

## Stage 2: Time-series ML basics (1 week)

**Goal:** understand forecasting as a problem class, not just a model choice.

### Reading

- [Forecasting: Principles and Practice](https://otexts.com/fpp3/) by Hyndman and Athanasopoulos, chapters 1-6 and 11.
- [THUML Time-Series-Library](https://github.com/thuml/Time-Series-Library) for modern model references.

### Hands-on

Use the [UCI Household Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption) dataset and forecast the next 24 hours of household demand with:

1. Seasonal naive baseline
2. Linear regression with calendar features
3. LightGBM with lag features
4. Optional: a simple LSTM

Report MAE, RMSE, and MAPE or sMAPE. The point is not to win; it is to learn baseline discipline.

### Milestone

You can describe horizon, granularity, point vs. probabilistic forecasting, seasonality, exogenous covariates, backtesting, leakage, and evaluation strategy.

## Stage 3: Deep learning for time series (2-3 weeks)

**Goal:** know when deep models beat strong classical baselines, and when they do not.

### Libraries to learn

- [Darts](https://unit8co.github.io/darts/) for a unified forecasting API.
- [NeuralForecast](https://nixtlaverse.nixtla.io/neuralforecast/) for modern neural forecasting baselines.
- [PyTorch Forecasting](https://pytorch-forecasting.readthedocs.io/) for custom PyTorch forecasting models.
- [TimeGPT](https://docs.nixtla.io/) if you want an API-based foundation-model baseline.

### Models to understand

- N-BEATS and N-HiTS
- Temporal Fusion Transformer (TFT)
- PatchTST and other patch-based transformers
- TimesFM, Chronos, Moirai, and other time-series foundation models
- Gradient-boosted trees with lag, calendar, weather, and holiday features

### Tutorials

- [Darts documentation](https://unit8co.github.io/darts/)
- [NeuralForecast documentation](https://nixtlaverse.nixtla.io/neuralforecast/)
- [CCAI PiggyCast](https://github.com/climatechange-ai-tutorials/piggy-cast), useful for weather-model ensembling and renewable forecasting.

### Milestone

You can read a time-series paper and quickly judge baselines, ablations, data leakage risk, statistical significance, and whether the gain matters operationally.

## Stage 4: First domain project (2 weeks)

**Goal:** ship a small, honest, reproducible artifact.

Pick one:

1. **Renewable forecasting benchmark:** compare persistence, LightGBM, N-BEATS, and TFT on wind or solar data.
2. **OPF surrogate:** train a small GNN or MLP to predict OPF setpoints on a standard case, then report feasibility and optimality gap.
3. **Smart-meter NILM:** apply a 1D CNN or transformer to REDD or UK-DALE and report per-appliance error.
4. **ASEAN data project:** extract tables from PLN RUPTL or PLN Statistics, structure them, and build a small capacity or demand visualization.

Write a one-page README with problem, data, model, baseline, results, limitations, and what you would do next.

### Milestone

You have a public artifact that a reviewer can run or inspect without asking you for private data.

## Stage 5: Specialization tracks (ongoing)

### Track A: GNNs for power grids

- [Relational inductive biases, deep learning, and graph networks](https://arxiv.org/abs/1806.01261)
- [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/) tutorials
- Project: reproduce a GNN-OPF or topology-identification paper on a new test case.

### Track B: Reinforcement learning for grid control

- [Sutton and Barto, Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)
- [Grid2Op](https://grid2op.readthedocs.io/) and [L2RPN](https://l2rpn.chalearn.org/)
- [CCAI CommonPower Safe RL](https://github.com/climatechange-ai-tutorials/commonpower-safe-rl)
- Project: train a constrained RL agent and report violations, not just reward.

### Track C: Physics-informed ML

- [Physics-informed machine learning: a comprehensive review](https://www.nature.com/articles/s42254-021-00314-5)
- [DeepXDE](https://deepxde.readthedocs.io/) for PINNs and operator learning
- Project: add a physics loss to a forecasting or state-estimation model and show when it helps.

### Track D: Time-series foundation models

- TimesFM, Chronos, Moirai, TimeGPT
- [The Rise of Time Series Foundation Models](https://arxiv.org/abs/2410.18143)
- Project: compare zero-shot forecasting against a locally trained LightGBM/TFT baseline on grid data.

### Track E: LLMs for grid operations

- [Large Language Models for Power System Applications](https://arxiv.org/abs/2404.16064)
- [CCAI ZEVi](https://github.com/climatechange-ai-tutorials/zevi)
- Project: build a retrieval-augmented assistant over grid event logs or planning documents. Keep it read-only first.

### Track F: Edge AI and on-device inference

- [TensorFlow Lite Micro](https://www.tensorflow.org/lite/microcontrollers)
- [Edge Impulse](https://edgeimpulse.com/)
- [OpenVINO](https://docs.openvino.ai/2026/)
- Project: quantize a small forecaster and benchmark latency, memory, and accuracy drop.

## Stage 6: Contribute back (1 day)

- Open a PR adding a tutorial, paper, tool, dataset, or benchmark you verified.
- Open an issue requesting a missing tutorial from [tutorials.md](tutorials.md#wanted-tutorials).
- Improve docs or examples in a tool listed in [tools.md](tools.md).
- Add an ASEAN or Indonesia case study with direct links and enough context for a student to start.

## Expected time

| Pace                  | Time to first contribution |
| --------------------- | -------------------------- |
| Full-time, 40 hr/week | about 6 weeks              |
| Part-time, 10 hr/week | about 12 weeks             |
| Casual, 3 hr/week     | about 6 months             |

The first four stages are sequential. After that, specialize based on the grid problem you care about.
