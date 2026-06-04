# Datasets

> Open or publicly accessible data for ML on power grids. This repo links out; it does not mirror data.

License guide: **open** means clearly reusable; **restricted** means research-only, account-gated, non-commercial, or unclear; **commercial** means paid or trial-limited. Always verify the upstream license before publishing derived datasets.

Geography guide: global, US, EU, UK, ASEAN, Indonesia, or country-specific.

## Test systems and synthetic grid networks

### [PGLib-OPF](https://github.com/power-grid-lib/pglib-opf)

- **License/access:** open
- **Geography:** synthetic/global
- **Use for:** OPF benchmarking from small cases to very large systems.
- **Notes:** report feasibility rate, optimality gap, solver, and tolerance when using ML surrogates.

### IEEE common test cases

- **License/access:** bundled through tools such as MATPOWER, pandapower, and PowerModels.jl
- **Geography:** synthetic/global
- **Use for:** 14, 30, 57, 118, and 300-bus comparability studies.
- **Notes:** old but still useful; do not overclaim real-world validity.

### [RTS-GMLC](https://github.com/GridMod/RTS-GMLC)

- **License/access:** open
- **Geography:** US-style synthetic
- **Use for:** reliability, renewables integration, unit commitment, and production-cost studies.

### [ACTIVSg synthetic grids](https://electricgrids.engr.tamu.edu/electric-grid-test-cases/)

- **License/access:** open/research
- **Geography:** US-style synthetic
- **Use for:** larger transmission-style cases such as Texas-sized synthetic networks.
- **Notes:** use the official Texas A&M synthetic grid pages or tool bundles when possible.

### [Grid2Op environments](https://github.com/rte-france/grid2op)

- **License/access:** open
- **Geography:** France-inspired synthetic/competition systems
- **Use for:** RL and sequential grid-operation benchmarking.

## Solar, irradiance, and weather

### NSRDB

- **License/access:** account-gated/restricted
- **Geography:** primarily US, with some international products
- **Use for:** solar irradiance and PV forecasting.
- **Search terms:** `NREL NSRDB`, `National Solar Radiation Database`.

### [ERA5](https://cds.climate.copernicus.eu/)

- **License/access:** open with Copernicus terms
- **Geography:** global
- **Use for:** weather covariates, reanalysis, wind and solar forecasting features.

### [CAMS solar radiation](https://ads.atmosphere.copernicus.eu/)

- **License/access:** open with Copernicus terms
- **Geography:** global
- **Use for:** GHI/DNI and atmospheric features, useful outside the US.

### [Global Solar Atlas](https://globalsolaratlas.info/)

- **License/access:** open with attribution terms
- **Geography:** global
- **Use for:** solar resource assessment and PV siting features.

### [Global Wind Atlas](https://www.globalwindatlas.info/)

- **License/access:** open with attribution terms
- **Geography:** global
- **Use for:** wind resource assessment and wind forecasting features.

### [Open Power System Data](https://open-power-system-data.org/)

- **License/access:** open
- **Geography:** EU
- **Use for:** load, wind, solar, generation, and power-system time series.

### [SolarAnywhere](https://www.solaranywhere.com/) and [Solargis](https://solargis.com/)

- **License/access:** commercial/trial
- **Geography:** global
- **Use for:** high-quality commercial solar resource and irradiance data.

## Load, demand, and buildings

### [UCI Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

- **License/access:** open
- **Geography:** France
- **Use for:** beginner load forecasting and NILM-style exploration.

### [Pecan Street Dataport](https://dataport.pecanstreet.org/)

- **License/access:** restricted/commercial
- **Geography:** US
- **Use for:** residential load, PV, EV, and appliance-level studies.

### [UK-DALE](https://jack-kelly.com/data/)

- **License/access:** open/research
- **Geography:** UK
- **Use for:** NILM and appliance disaggregation.

### [REDD](https://web.archive.org/web/20220812015008/http://redd.csail.mit.edu/)

- **License/access:** research; original MIT host is archived
- **Geography:** US
- **Use for:** older but common NILM benchmark.
- **Notes:** prefer newer NILM datasets for fresh work; cite the archived source if you use REDD for comparability.

### [REFIT](https://pureportal.strath.ac.uk/en/datasets/refit-electrical-load-measurements-cleaned)

- **License/access:** research
- **Geography:** UK
- **Use for:** household load and appliance-level studies.

### EIA Open Data

- **License/access:** open
- **Geography:** US
- **Use for:** balancing-authority load, generation, fuel, and market-adjacent data.
- **Search terms:** `EIA Open Data API`, `EIA API v2 electricity`.

### ISO/RTO open data

- **License/access:** open, terms vary
- **Geography:** US
- **Use for:** load, generation mix, LMPs, outages, reserves, congestion, and ancillary-service data.
- **Start with:** PJM, CAISO, ERCOT, NYISO, MISO, ISO-NE, and SPP portals.

### [NREL End-Use Load Profiles](https://data.openei.org/submissions/4520)

- **License/access:** open/research
- **Geography:** US
- **Use for:** building load profiles, ResStock/ComStock workflows, and demand flexibility.
- **Search terms:** `NREL End-Use Load Profiles`, `ResStock ComStock load profiles`.

### [Ausgrid Solar Home Electricity Data](https://web.archive.org/web/20240416141136/https://www.ausgrid.com.au/Industry/Our-Research/Data-to-share/Solar-home-electricity-data)

- **License/access:** open/research
- **Geography:** Australia
- **Use for:** residential rooftop PV and load forecasting.
- **Notes:** the original Ausgrid page has moved or disappeared; the archived page preserves the dataset context.

## EV charging

### [ACN-Data](https://ev.caltech.edu/dataset)

- **License/access:** open API with account/terms
- **Geography:** US
- **Use for:** EV charging sessions, scheduling, and congestion studies.

### ElaadNL Open Data

- **License/access:** open
- **Geography:** Netherlands
- **Use for:** EV charging transaction analysis.
- **Search terms:** `ElaadNL Open Data`, `ElaadNL EV charging transactions`.

## Battery and storage

### [BatteryArchive](https://www.batteryarchive.org/)

- **License/access:** open/research aggregator
- **Geography:** global
- **Use for:** battery aging, capacity fade, and state-of-health modeling.

### [NASA Prognostics Data Repository](https://ti.arc.nasa.gov/tech/dash/groups/pcoe/prognostic-data-repository/)

- **License/access:** open/research
- **Geography:** US
- **Use for:** battery degradation and prognostics examples.

### [MIT/Stanford cell dataset](https://data.matr.io/1/projects/5d1bafc1f24275000888e9b4)

- **License/access:** open/research
- **Geography:** US
- **Use for:** early-cycle battery lifetime prediction.

### [CALCE battery datasets](https://calce.umd.edu/battery-data)

- **License/access:** research
- **Geography:** US
- **Use for:** battery aging and state-of-health modeling.

## PMU, events, and cyber-physical security

### Synthetic PMU datasets from IEEE/PGLib cases

- **License/access:** generated
- **Geography:** synthetic/global
- **Use for:** state estimation, topology identification, and fault detection.
- **Notes:** publish your generation script and noise/event assumptions.

### [iTrust SWaT and WADI](https://itrust.sutd.edu.sg/itrust-labs_datasets/)

- **License/access:** research request
- **Geography:** Singapore
- **Use for:** industrial-control anomaly detection practice.
- **Notes:** water-treatment datasets, not power grids; label them honestly.

### [BATADAL](https://www.batadal.net/)

- **License/access:** open/research
- **Geography:** synthetic water network
- **Use for:** cyber-physical anomaly detection baselines.

### General intrusion datasets

- **Examples:** NSL-KDD, CICIDS, UNSW-NB15
- **Use for:** generic network-intrusion baselines only.
- **Notes:** do not present them as power-system datasets.

## Geospatial and remote sensing

### [OpenStreetMap](https://www.openstreetmap.org/)

- **License/access:** ODbL
- **Geography:** global
- **Use for:** power lines, substations, plants, roads, buildings, and context features.

### [Global Power Plant Database](https://datasets.wri.org/dataset/globalpowerplantdatabase)

- **License/access:** open
- **Geography:** global
- **Use for:** plant capacity, fuel, ownership, and approximate locations.

### [Microsoft GlobalML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints)

- **License/access:** open with terms
- **Geography:** global
- **Use for:** building counts, rooftop PV potential, and demand proxies.

### [Sentinel-2](https://dataspace.copernicus.eu/)

- **License/access:** open
- **Geography:** global
- **Use for:** rooftop PV detection, land use, and grid-context remote sensing.

### [Landsat](https://earthexplorer.usgs.gov/)

- **License/access:** open
- **Geography:** global
- **Use for:** long-horizon land-use and infrastructure-change studies.

### Global Renewables Watch

- **License/access:** public viewer; data access varies
- **Geography:** global
- **Use for:** utility-scale solar and wind asset mapping.
- **Search terms:** `Global Renewables Watch`.

## ASEAN / Indonesia-specific

See [asean-spotlight.md](asean-spotlight.md) for context and project ideas.

### PLN RUPTL

- **License/access:** public PDF, Indonesian language
- **Geography:** Indonesia
- **Use for:** capacity expansion, generation mix, grid plans, renewable additions, and scenario extraction.
- **Search terms:** `RUPTL 2025 2034 PLN PDF`, `Rencana Usaha Penyediaan Tenaga Listrik`.

### PLN Statistics

- **License/access:** public annual reports
- **Geography:** Indonesia
- **Use for:** generation mix, installed capacity, customers, sales, losses, SAIDI/SAIFI, and peak load.
- **Search terms:** `Statistik PLN`, `PLN Statistics PDF`.

### DJK ESDM and ESDM Open Data

- **License/access:** public portals; availability varies
- **Geography:** Indonesia
- **Use for:** electricity statistics, regulations, permits, and energy-sector datasets.

### [BMKG Open Data](https://data.bmkg.go.id/)

- **License/access:** public API/portal
- **Geography:** Indonesia
- **Use for:** weather and climate covariates for load, solar, wind, and resilience studies.

### [Satu Data Indonesia](https://data.go.id/)

- **License/access:** public portal
- **Geography:** Indonesia
- **Use for:** energy, demographics, regional indicators, and public-sector datasets.

### [ASEAN Centre for Energy](https://aseanenergy.org/)

- **License/access:** public reports and data products
- **Geography:** ASEAN
- **Use for:** regional statistics, ASEAN Power Grid context, policy reports, and cross-border project framing.

### ASEAN Energy Database

- **License/access:** public portal; availability can vary
- **Geography:** ASEAN
- **Use for:** standardized ASEAN energy statistics.

### Practical Indonesian search terms

Use local-language terms when searching official portals:

- `beban puncak sistem`
- `bauran energi pembangkit`
- `kapasitas terpasang`
- `penjualan tenaga listrik`
- `susut jaringan`
- `SAIDI SAIFI`
- `PLTS`, `PLTB`, `PLTMH`, `PLTP`
- `RUPTL`, `Statistik PLN`, `DJK ESDM`, `BMKG`

## Dataset contribution checklist

When adding a dataset, include:

- direct source link
- license or access restriction
- geography
- time span, resolution, and size when known
- ML task fit
- caveats such as missing metadata, paywalls, synthetic labels, or non-power-system domain transfer

See [CONTRIBUTING.md](../.github/CONTRIBUTING.md).
