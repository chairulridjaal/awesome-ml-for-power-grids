# Subject Areas

> Find resources by grid problem, not by ML method.

Each subject area points to the relevant tutorials, tools, datasets, papers, benchmarks, and operational traps. Use this page to choose a project direction before diving into the longer resource files.

## 1. Load forecasting

**What:** predict electricity demand from household to feeder, city, balancing authority, or national scale.  
**Why ML:** boosted trees, deep sequence models, and foundation models can improve forecasts when they use weather, calendar, customer, and topology features correctly.  
**Where it matters:** unit commitment, OPF, demand response, distribution planning, markets, and outage preparation.

**Start with:** [Smart Meter Data Analytics](https://github.com/climatechange-ai-tutorials/smart-meter-analytics), [Darts](https://unit8co.github.io/darts/), [NeuralForecast](https://nixtlaverse.nixtla.io/neuralforecast/), GEFCom, UCI Household Power, Pecan Street, and ISO/RTO load data.

**Watch out for:** daylight saving time, holidays, COVID-style structural breaks, weather leakage, MAPE near zero, and evaluation splits that let future covariates leak into training.

## 2. Renewable generation forecasting

**What:** forecast solar, wind, hydro, and hybrid-plant generation from minutes to days ahead.  
**Why ML:** NWP post-processing, satellite imagery, sky cameras, and local weather features can improve ramps and probabilistic forecasts.  
**Where it matters:** dispatch, storage sizing, curtailment, ancillary services, and market bidding.

**Start with:** [PiggyCast](https://github.com/climatechange-ai-tutorials/piggy-cast), [pvlib-python](https://pvlib-python.readthedocs.io/), [OpenSTEF](https://github.com/OpenSTEF/openstef), NSRDB, ERA5, CAMS, Global Solar Atlas, Global Wind Atlas, OPSD, and GEFCom.

**Watch out for:** ramp events, tropical cloud dynamics, haze and wildfire smoke, missing plant metadata, and confusing irradiance forecasting with PV power forecasting.

## 3. Optimal power flow

**What:** find feasible, low-cost dispatch or control setpoints subject to network constraints.  
**Why ML:** learned surrogates and warm starts can reduce solve time, but must be checked for feasibility and optimality gap.  
**Where it matters:** dispatch, planning studies, contingency analysis, market clearing, and fast approximate studies.

**Start with:** [AI for Optimal Power Flow](https://github.com/climatechange-ai-tutorials/optimal-power-flow), [Pyomo](https://www.pyomo.org/), [pandapower](https://www.pandapower.org/), [PowerModels.jl](https://lanl-ansi.github.io/PowerModels.jl/stable/), [PGLib-OPF](https://github.com/power-grid-lib/pglib-opf), IEEE test cases, and ACTIVSg systems.

**Watch out for:** infeasible predictions, slack-bus conventions, per-unit mismatches, solver tolerances, security constraints, and papers that report runtime without feasibility.

## 4. State estimation and topology

**What:** infer grid state, topology, and bad data from PMU, SCADA, AMI, and network models.  
**Why ML:** learned models can help under bad data, topology errors, partial observability, and cyber-physical attacks.  
**Where it matters:** control centers, distribution automation, topology processing, and alarm triage.

**Start with:** pandapower state estimation, [GridCal](https://github.com/SanPen/GridCal), synthetic PMU data generated from IEEE/PGLib cases, Grid2Op/L2RPN networks, and state-estimation surveys in [papers.md](papers.md).

**Watch out for:** topology errors, unobservable states, sensor placement, timestamp alignment, PMU vs. SCADA sampling rates, and synthetic data that is too clean.

## 5. Reinforcement learning for grid control

**What:** learn policies for redispatch, topology switching, voltage control, storage, microgrids, and flexible loads.  
**Why ML:** RL can handle sequential decisions, but unconstrained policies are rarely operationally acceptable.  
**Where it matters:** real-time operations, battery dispatch, inverter control, microgrid operation, and building flexibility.

**Start with:** [Grid2Op](https://grid2op.readthedocs.io/), [L2RPN](https://l2rpn.chalearn.org/), [CommonPower Safe RL](https://github.com/climatechange-ai-tutorials/commonpower-safe-rl), [CityLearn](https://www.citylearn.net/), RLlib, Stable-Baselines3, and Tianshou.

**Watch out for:** constraint violations, reward hacking, simulator shortcuts, sim-to-real gaps, N-1 safety, and policies evaluated only on training scenarios.

## 6. Demand response and flexibility

**What:** shift, curtail, or coordinate demand from buildings, EVs, thermostats, industrial loads, and aggregators.  
**Why ML:** forecasting, baseline estimation, customer segmentation, and control all benefit from data-driven models.  
**Where it matters:** peak shaving, congestion management, flexibility markets, and DER aggregation.

**Start with:** [CityLearn](https://www.citylearn.net/), [ZEVi](https://github.com/climatechange-ai-tutorials/zevi), [FlexMeasures](https://github.com/SeitaBV/flexmeasures), [BOPTEST](https://github.com/ibpsa/project1-boptest), Pecan Street, NREL End-Use Load Profiles, and ACN-Data.

**Watch out for:** counterfactual baselines, rebound effects, customer privacy, incentive design, and models that optimize comfort or cost without checking grid impact.

## 7. Fault, anomaly, and cyber-physical security

**What:** detect equipment faults, false data injection, abnormal PMU patterns, cyber attacks, and sensor drift.  
**Why ML:** signatures miss novel events; time-series anomaly detection can help with high-dimensional sensor streams.  
**Where it matters:** protection, maintenance, substations, SCADA, PMU analytics, and operational security.

**Start with:** [PyOD](https://pyod.readthedocs.io/), TimeEval-style anomaly-detection benchmarks, iTrust SWaT/WADI datasets for ICS practice, power-system false-data-injection papers, and synthetic events generated from test systems.

**Watch out for:** rare-event imbalance, false alarm cost, temporal leakage, sensor drift, attack labels imported from non-power datasets, and accuracy metrics that hide failure on minority events.

## 8. Energy storage optimization

**What:** schedule batteries, hydrogen, pumped hydro, EV fleets, and virtual power plants for grid services.  
**Why ML:** better forecasts improve dispatch, while RL and optimization can model sequential decisions and degradation costs.  
**Where it matters:** BESS revenue stacking, frequency regulation, renewable smoothing, microgrids, and resilience.

**Start with:** [PyPSA](https://docs.pypsa.org/latest/), [PyBaMM](https://pybamm.org/), [BatteryArchive](https://www.batteryarchive.org/), NASA battery data, CALCE, MIT/Stanford cell data, and BESS optimization surveys.

**Watch out for:** battery degradation, round-trip efficiency, market rules, state-of-charge constraints, revenue double counting, and price forecasts evaluated separately from dispatch value.

## 9. Power quality and stability

**What:** detect oscillations, harmonics, frequency deviations, low-inertia instability, and inverter-driven dynamics.  
**Why ML:** high-renewables and inverter-dominated systems create dynamics that classical tooling may not capture cleanly.  
**Where it matters:** system operators, islanded systems, microgrids, PMU monitoring, and grid-code compliance.

**Start with:** [ANDES](https://andes.readthedocs.io/), dynamic simulation tools, PMU datasets, IEEE test systems, and oscillation/stability papers in [papers.md](papers.md).

**Watch out for:** simulation fidelity, event labels, PMU sampling rates, transfer from synthetic to real events, and confusing power quality with long-horizon reliability.

## 10. Electricity markets, price forecasting, and unit commitment

**What:** forecast prices, congestion, reserves, commitments, and dispatch economics.  
**Why ML:** market signals are noisy, regime-changing, and strongly coupled to load, renewables, outages, and network constraints.  
**Where it matters:** bidding, dispatch, storage arbitrage, demand response, production-cost modeling, and policy studies.

**Start with:** ISO/RTO open data, GEFCom price tracks, [PyPSA](https://docs.pypsa.org/latest/), [Pyomo](https://www.pyomo.org/), [PowerModels.jl](https://lanl-ansi.github.io/PowerModels.jl/stable/), [UnitCommitment.jl](https://github.com/ANL-CEEESA/UnitCommitment.jl), and electricity price forecasting surveys.

**Watch out for:** nodal vs. zonal prices, negative prices, scarcity pricing, uplift, congestion, market-rule changes, and evaluation that ignores trading or dispatch value.

## 11. Carbon-aware scheduling

**What:** schedule flexible workloads or dispatch decisions based on marginal emissions and renewable availability.  
**Why ML:** forecasts of emissions, renewable supply, load, and workload flexibility determine whether shifting helps.  
**Where it matters:** data centers, EV charging, industrial flexibility, ML training, hydrogen production, and procurement.

**Start with:** [CodeCarbon](https://codecarbon.io/), [Eco2AI](https://github.com/sb-ai-lab/Eco2AI), [Carbon Aware SDK](https://github.com/Green-Software-Foundation/carbon-aware-sdk), [Electricity Maps](https://www.electricitymaps.com/), and [WattTime](https://www.watttime.org/).

**Watch out for:** average vs. marginal emissions, regional boundaries, time-zone handling, rebound load, and claims that reduce accounting emissions without reducing real emissions.

## 12. Edge AI for grid operations

**What:** run inference close to substations, sensors, meters, DER controllers, or remote microgrids.  
**Why ML:** edge deployment can reduce latency, bandwidth, privacy risk, and cloud dependency.  
**Where it matters:** distribution automation, protective relaying support, remote islands, and communication-limited grids.

**Start with:** [TensorFlow Lite Micro](https://www.tensorflow.org/lite/microcontrollers), [Edge Impulse](https://edgeimpulse.com/), [OpenVINO](https://docs.openvino.ai/2026/), ONNX Runtime, NVIDIA embedded computing, MLPerf Tiny, and federated learning literature.

**Watch out for:** quantization loss, memory limits, real-time deadlines, cybersecurity, model update processes, and unvalidated edge hardware assumptions.

## 13. Distribution systems, DERs, and co-simulation

**What:** model feeders, rooftop PV, EVs, batteries, inverters, communications, and multi-agent DER coordination.  
**Why ML:** distribution grids have less observability and more local variability than transmission systems.  
**Where it matters:** hosting capacity, volt/var control, DER aggregation, feeder forecasting, and active distribution networks.

**Start with:** [OpenDSS/DSS-Extensions](https://dss-extensions.org/), pandapower, GridLAB-D, HELICS, IEEE 13/34/123-node feeders, smart-meter datasets, and DER hosting-capacity studies.

**Watch out for:** missing feeder topology, phase imbalance, low-voltage constraints, customer privacy, and simulation assumptions that do not match utility operations.

See [tutorials.md](tutorials.md), [tools.md](tools.md), [datasets.md](datasets.md), [papers.md](papers.md), and [benchmarks.md](benchmarks.md) for deeper resource lists.
