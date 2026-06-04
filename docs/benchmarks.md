# Benchmarks and Competitions

> Reproducible benchmarks, leaderboards, and competition environments for ML on power grids.

## L2RPN: Learning to Run a Power Network

[L2RPN](https://l2rpn.chalearn.org/) is the most sustained competition series focused on real-time AI for power-network operation. It is organized around [Grid2Op](https://github.com/rte-france/grid2op), with scenarios inspired by transmission operations.

### Why it matters

- Real-time grid-operation framing, not only offline forecasting.
- Sequential decisions under constraints.
- Topology actions, redispatch, overloads, and cascading-failure risk.
- Public environment and reusable agent interface through Grid2Op.

### Starter resources

- [Grid2Op documentation](https://grid2op.readthedocs.io/)
- [Grid2Op GitHub](https://github.com/rte-france/grid2op)
- [L2RPN hub](https://l2rpn.chalearn.org/)

### Report when benchmarking

- episode survival and operational score
- constraint violations and overload counts
- compute time per action
- scenario split and random seed
- whether the agent uses privileged simulator information

## CityLearn Challenge

[CityLearn](https://www.citylearn.net/) benchmarks RL and control for grid-interactive efficient buildings.

### Why it matters

- Lower barrier to entry than transmission-grid control.
- Good bridge between building energy, storage, demand response, and grid flexibility.
- Realistic enough for useful control experiments, but still approachable.

### Starter resources

- [CityLearn documentation](https://www.citylearn.net/)
- [CityLearn GitHub](https://github.com/intelligent-environments-lab/CityLearn)
- CCAI [CityLearn tutorial](https://github.com/climatechange-ai-tutorials/citylearn)

## GEFCom

The Global Energy Forecasting Competitions remain common benchmarks for load, price, solar, and wind forecasting, even when individual competition pages move or archive.

### Use for

- load forecasting
- probabilistic load forecasting
- solar and wind forecasting
- electricity price forecasting

### Report when benchmarking

- forecast horizon and granularity
- train/validation/test split
- point and probabilistic metrics
- naive, seasonal naive, and gradient-boosted baselines
- weather and calendar features

## PGLib-OPF

[PGLib-OPF](https://github.com/power-grid-lib/pglib-opf) is a standard benchmark library for optimal power flow.

### Use for

- AC-OPF and DC-OPF studies
- ML surrogate generation
- solver comparison
- feasibility and optimality-gap reporting

### Report when benchmarking

- case name and version
- solver and tolerances
- feasibility rate
- optimality gap
- runtime including data preprocessing
- out-of-distribution tests where possible

## RTS-GMLC and ACTIVSg

[RTS-GMLC](https://github.com/GridMod/RTS-GMLC) and ACTIVSg-style synthetic grids are useful when toy IEEE cases are too small but real utility networks are unavailable.

### Use for

- reliability and production-cost studies
- renewable integration
- unit commitment
- synthetic large-grid experiments

### Watch out for

- synthetic geography and assumptions
- licensing and attribution
- whether time-series data matches the network case

## IEEE common test cases

IEEE 14, 30, 57, 118, and 300-bus cases are still useful for comparability.

### Use for

- first OPF experiments
- state-estimation demos
- topology-aware ML sanity checks

### Watch out for

- overfitting to tiny systems
- old assumptions
- missing modern renewable and inverter dynamics

## Distribution feeder benchmarks

Use IEEE 13-node, 34-node, 37-node, 123-node, and 8500-node feeders through OpenDSS, GridLAB-D, or compatible Python wrappers.

### Use for

- unbalanced distribution studies
- volt/var control
- DER hosting capacity
- feeder forecasting
- edge and federated learning simulations

### Watch out for

- phase imbalance
- voltage regulator settings
- missing AMI/SCADA measurements
- synthetic load shapes

## MLPerf Tiny and edge benchmarks

[MLCommons benchmarks](https://mlcommons.org/benchmarks/) are not grid-specific, but they are useful for edge inference methodology.

### Use for

- embedded latency and memory reporting
- quantization comparisons
- hardware-aware model selection

### Report when benchmarking

- device
- runtime backend
- model size
- precision
- latency distribution
- memory footprint
- accuracy drop after quantization

## Specialized historical datasets and demonstrations

These are useful background references rather than plug-and-play leaderboards:

- Smart Grid Smart City (Australia)
- GridWise Olympic Peninsula Demonstration
- NIST Smart Grid test beds
- AEMO/AEMC public trials where data is released

## Add-a-benchmark checklist

Open a PR with:

- benchmark name and stable link
- problem type
- data size and time span
- ML framing
- baseline methods
- active or archived status
- metrics that matter operationally

See [CONTRIBUTING.md](../.github/CONTRIBUTING.md).
