# Tools and Libraries

> Frameworks, libraries, and packages that are useful for ML on power grids.

Legend: Python, Julia, MATLAB/Octave, C/C++, platform/API, production-oriented, research-oriented.

## Power-system modeling and optimization

### [pandapower](https://www.pandapower.org/)

- **Language:** Python
- **Use for:** power flow, OPF, state estimation, short-circuit studies, plotting, and network conversion.
- **Pick when:** you want a practical Python entry point and fast prototyping on distribution or transmission examples.

### [PyPSA](https://docs.pypsa.org/latest/)

- **Language:** Python
- **Use for:** capacity expansion, dispatch, LMP studies, sector coupling, and energy-system planning.
- **Pick when:** optimization and multi-period system modeling matter more than detailed protection studies.

### [Grid2Op](https://grid2op.readthedocs.io/)

- **Language:** Python
- **Use for:** RL environments for power-network operation.
- **Pick when:** you are benchmarking control agents or reproducing L2RPN-style work.

### [PowerModels.jl](https://lanl-ansi.github.io/PowerModels.jl/)

- **Language:** Julia
- **Use for:** AC-OPF, DC-OPF, security-constrained OPF, and solver benchmarks.
- **Pick when:** you need a strong optimization reference implementation.

### [MATPOWER](https://matpower.org/)

- **Language:** MATLAB/Octave
- **Use for:** classic power-flow and OPF benchmarks.
- **Pick when:** you need reproducibility against widely used test cases and academic baselines.

### [Pyomo](https://www.pyomo.org/)

- **Language:** Python
- **Use for:** algebraic optimization models, unit commitment, dispatch, and custom constraints.
- **Pick when:** you need transparent mathematical modeling and solver flexibility.

### [OpenDSS / DSS-Extensions](https://dss-extensions.org/)

- **Language:** COM engine with Python-friendly wrappers
- **Use for:** distribution feeders, DER hosting capacity, unbalanced phases, volt/var, and quasi-static time-series simulation.
- **Pick when:** distribution-level realism matters.

### [GridLAB-D](https://www.gridlabd.org/)

- **Language:** C/C++ with model files
- **Use for:** distribution simulation, buildings, DERs, and transactive energy.
- **Pick when:** you need distribution-system and end-use simulation in one workflow.

### [HELICS](https://helics.org/)

- **Language:** C++ with Python bindings
- **Use for:** co-simulation across power flow, communications, controls, markets, and agents.
- **Pick when:** the ML system interacts with multiple simulators or cyber-physical components.

### Commercial and utility tools

- **PowerWorld, PSS/E, PSCAD, DIgSILENT PowerFactory, GAMS**
- **Use for:** utility-grade studies, production models, and industry workflows.
- **Pick when:** the project must align with a utility’s existing planning or operations tooling.

## ML and grid-specific environments

### [CityLearn](https://www.citylearn.net/)

- **Use for:** RL and control for grid-interactive efficient buildings.
- **Pick when:** the problem is building flexibility, storage, and neighborhood-level coordination.

### [CommonPower tutorial stack](https://github.com/climatechange-ai-tutorials/commonpower-safe-rl)

- **Use for:** safe RL examples for power-system control.
- **Pick when:** you want constraints and safety to be first-class from the start.

### [ANDES](https://andes.readthedocs.io/)

- **Use for:** power-system dynamic simulation and small-signal stability in Python.
- **Pick when:** stability and dynamics matter, not just steady-state power flow.

### [OpenSTEF](https://github.com/OpenSTEF/openstef)

- **Use for:** operational short-term energy forecasting.
- **Pick when:** you want a production-oriented forecasting codebase from a TSO context.

### [pymgrid](https://github.com/Total-RD/pymgrid)

- **Use for:** microgrid control environments.
- **Pick when:** teaching, prototyping, or lightweight RL experimentation is enough.

## Forecasting and time series

### [Darts](https://unit8co.github.io/darts/)

- **Use for:** statistical, ML, and deep-learning forecasters behind a unified API.
- **Pick when:** you want quick model comparison with minimal boilerplate.

### [NeuralForecast](https://nixtlaverse.nixtla.io/neuralforecast/)

- **Use for:** modern neural forecasting models such as N-BEATS, N-HiTS, TFT-style models, and PatchTST-style workflows.
- **Pick when:** you need fast neural baselines with a clean API.

### [PyTorch Forecasting](https://pytorch-forecasting.readthedocs.io/)

- **Use for:** custom deep forecasting models and richer PyTorch workflows.
- **Pick when:** you need flexibility more than speed.

### [sktime](https://www.sktime.net/)

- **Use for:** classical and ML time-series modeling with scikit-learn style APIs.
- **Pick when:** statistical baselines and composable pipelines matter.

### [StatsForecast](https://nixtlaverse.nixtla.io/statsforecast/)

- **Use for:** fast ARIMA, ETS, Theta, and other statistical baselines.
- **Pick when:** you need scalable baseline forecasts before deep learning.

### Time-series foundation models

- **Examples:** TimeGPT, TimesFM, Chronos, Moirai.
- **Use for:** zero-shot or few-shot forecasting baselines.
- **Pick when:** you need a modern baseline, but still compare against local LightGBM/statistical models.

## Graph neural networks

### [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/)

- **Use for:** GNNs on grid topology, OPF surrogates, topology identification, and graph forecasting.
- **Pick when:** you need the most common PyTorch GNN ecosystem.

### [DGL](https://www.dgl.ai/)

- **Use for:** graph learning with strong scaling options.
- **Pick when:** your graph workflows are large or you prefer DGL’s abstractions.

### [Spektral](https://graphneural.network/)

- **Use for:** Keras/TensorFlow graph neural networks.
- **Pick when:** your stack is TensorFlow-first.

## Physics-informed ML

### [DeepXDE](https://deepxde.readthedocs.io/)

- **Use for:** PINNs, DeepONets, and operator-learning demos.
- **Pick when:** you need an approachable physics-informed ML framework.

### [NVIDIA Modulus](https://developer.nvidia.com/modulus)

- **Use for:** GPU-oriented physics-informed and scientific ML workflows.
- **Pick when:** NVIDIA acceleration and large PDE-style workloads matter.

### [NeuralPDE.jl](https://docs.sciml.ai/NeuralPDE/stable/)

- **Language:** Julia
- **Use for:** physics-informed neural differential equations in the SciML ecosystem.
- **Pick when:** you already use Julia/SciML.

## Reinforcement learning

### [RLlib](https://docs.ray.io/en/latest/rllib/)

- **Use for:** scalable and distributed RL.
- **Pick when:** experiments are larger than single-machine toy runs.

### [Stable-Baselines3](https://stable-baselines3.readthedocs.io/)

- **Use for:** clean PyTorch implementations of PPO, SAC, DQN, and related algorithms.
- **Pick when:** you need a reliable research baseline.

### [Tianshou](https://tianshou.org/)

- **Use for:** modular RL algorithms in PyTorch.
- **Pick when:** you want more control over training loops.

### [CleanRL](https://docs.cleanrl.dev/)

- **Use for:** readable single-file RL implementations.
- **Pick when:** you are learning or auditing algorithm details.

## Deployment, edge AI, and MLOps

### [ONNX Runtime](https://onnxruntime.ai/)

- **Use for:** cross-framework inference and model deployment.
- **Pick when:** a PyTorch model needs to run outside Python training code.

### [TensorFlow Lite Micro](https://www.tensorflow.org/lite/microcontrollers)

- **Use for:** microcontroller inference.
- **Pick when:** memory and latency budgets are tiny.

### [OpenVINO](https://docs.openvino.ai/2026/)

- **Use for:** Intel CPU/GPU/NPU inference optimization.
- **Pick when:** edge hardware is Intel-based.

### [Edge Impulse](https://edgeimpulse.com/)

- **Use for:** low-code embedded ML workflows.
- **Pick when:** the goal is a fast hardware prototype.

### [NVIDIA embedded computing](https://developer.nvidia.com/embedded-computing)

- **Use for:** Jetson-class edge GPU deployment.
- **Pick when:** vision or deep sequence models require GPU acceleration at the edge.

### MLflow, Weights & Biases, Optuna

- **Use for:** experiment tracking and hyperparameter search.
- **Pick when:** results must be reproducible and comparable across datasets or test systems.

## Visualization and dashboards

### Plotly, Bokeh, Streamlit

- **Use for:** interactive dashboards, power-flow plots, and demos.
- **Pick when:** stakeholders need to inspect forecasts, grid states, or dispatch results.

### NetworkX

- **Use for:** graph manipulation and static topology plots.
- **Pick when:** the grid graph is small enough and you need simple graph utilities.

## Carbon and emissions

### [CodeCarbon](https://codecarbon.io/)

- **Use for:** measuring ML training emissions.

### [Carbon Aware SDK](https://github.com/Green-Software-Foundation/carbon-aware-sdk)

- **Use for:** scheduling workloads during lower-carbon windows.

### [Electricity Maps](https://www.electricitymaps.com/) and [WattTime](https://www.watttime.org/)

- **Use for:** electricity carbon-intensity data and marginal-emissions-aware workflows.

Missing a tool? Add name, link, use case, when to pick it, and any license caveat. See [CONTRIBUTING.md](../.github/CONTRIBUTING.md).
