# ASEAN Spotlight

> Indonesia and Southeast Asia-specific context for ML on power systems.

Most ML-for-energy resources are US/EU-centric. ASEAN has different data availability, weather, geography, energy-access constraints, grid planning needs, and policy context. This page is meant to help Indonesian and ASEAN students find practical starting points, not just regional branding.

## Indonesia: why it matters

Indonesia is the world's largest archipelagic state and the largest Southeast Asian economy. Its grid context creates several high-value ML problems:

1. **Islanded and remote systems:** many communities rely on diesel, microgrids, or weak interconnections. Forecasting and storage dispatch can reduce cost and improve reliability.
2. **Tropical solar forecasting:** high irradiance meets fast cloud dynamics, monsoon effects, haze, and sparse local measurements.
3. **Large planning problem:** PLN's RUPTL 2025-2034 is now the planning anchor for generation additions, grid reinforcement, renewables, storage, and regional development.
4. **Geothermal, hydro, and biomass:** Indonesia is not only a solar case. ML projects should also look at dispatch, resource assessment, maintenance, and planning for other renewable resources.
5. **Regional inequality:** Java-Bali, Sumatra, Kalimantan, Sulawesi, Nusa Tenggara, Maluku, and Papua have very different demand, reliability, and resource profiles.

## Indonesian data sources

### PLN RUPTL

- **What:** 10-year electricity supply business plan.
- **Use for:** capacity expansion, regional grid plans, renewable additions, system-level scenarios.
- **Search terms:** `RUPTL 2025 2034 PLN PDF`, `Rencana Usaha Penyediaan Tenaga Listrik`.
- **ML opportunity:** parse PDF tables into structured data; build regional capacity-addition and grid-investment datasets.

### PLN Statistics

- **What:** annual PLN statistics.
- **Use for:** installed capacity, generation mix, sales, customers, losses, SAIDI/SAIFI, peak load.
- **Search terms:** `Statistik PLN`, `PLN Statistics PDF`.
- **ML opportunity:** build a clean longitudinal Indonesia power-sector dataset.

### DJK ESDM

- **What:** Directorate General of Electricity.
- **Use for:** electricity regulation, statistics, permits, and policy documents.

### ESDM Open Data

- **What:** Ministry-level open data portal.
- **Use for:** energy, mineral, and electricity datasets. Availability varies by dataset.

### [BMKG Open Data](https://data.bmkg.go.id/)

- **What:** meteorology, climatology, and geophysics data.
- **Use for:** solar, wind, load, hydro, and resilience forecasting.

### [Satu Data Indonesia](https://data.go.id/)

- **What:** national open data portal.
- **Use for:** demographics, regional indicators, infrastructure, public services, and energy-adjacent data.

## Indonesian institutions and communities

### Universities

- **ITB:** power systems, energy, engineering, data science.
- **UGM:** energy, climate, systems, policy.
- **ITS:** electrical power systems and engineering.
- **UI:** engineering, energy policy, data science.
- **IPB University:** climate, agriculture, water-energy nexus, remote sensing.

Use university pages and repositories as entry points, but prefer linking directly to public datasets, papers, labs, and reproducible projects when adding resources.

### Policy, research, and industry

- [IESR](https://iesr.or.id/) for Indonesia Energy Transition Outlook and policy analysis.
- Solar developers and C&I rooftop PV companies for case studies where public material exists.
- PLN and ESDM publications for official planning and statistics.

## ASEAN country notes

### Vietnam

Vietnam's rapid solar build-out created curtailment, grid congestion, and forecasting challenges.

- **Data sources:** EVN, Vietnam National Load Dispatch Centre, Ministry of Industry and Trade, ACE reports.
- **ML opportunities:** solar forecasting, curtailment prediction, grid-congestion analysis, and storage siting.

### Philippines

The Philippines has 7,641 islands and frequent typhoons. Luzon, Visayas, and Mindanao have distinct grid contexts, with many off-grid and microgrid settings.

- **Data sources:** Department of Energy, NGCP, distribution utilities, OpenStreetMap, ADB/World Bank reports.
- **ML opportunities:** typhoon-resilient microgrid control, outage restoration, extreme-weather forecasting, and rural electrification planning.

### Malaysia

Peninsular Malaysia, Sabah, and Sarawak differ substantially. Sarawak has major hydro resources; Sabah and remote areas have different reliability and access challenges.

- **Data sources:** TNB, Sabah Electricity, Sarawak Energy, Suruhanjaya Tenaga.
- **ML opportunities:** solar forecasting, hydro dispatch, demand forecasting, and cross-border interconnection studies.

### Singapore

Singapore imports most of its energy and is a strong smart-grid and demand-side benchmark context.

- **Data sources:** Energy Market Authority, SP Group, SolarNova material, public building and weather data.
- **ML opportunities:** building flexibility, EV charging, demand-side forecasting, and carbon-aware scheduling.

### Thailand

Thailand has gas-heavy generation, strong solar growth, and regional interconnection relevance.

- **Data sources:** EGAT, EPPO, DEDE.
- **ML opportunities:** solar and wind forecasting, demand forecasting, market modeling, and regional trade studies.

### Lao PDR

Lao PDR is a major hydro exporter and central to regional power trade.

- **Data sources:** EDL, ACE, HAPUA, ADB, World Bank.
- **ML opportunities:** hydro inflow forecasting, cross-border scheduling, and climate-risk analysis.

### Brunei, Cambodia, and Myanmar

These countries have smaller public-data footprints but matter for ASEAN Power Grid completeness.

- **Data sources:** national utility/regulator statistics, ACE reports, ADB country energy reports, and OpenStreetMap.
- **ML opportunities:** demand growth, energy access, grid expansion, renewable siting, and resilience analysis.

## ASEAN-wide resources

- [ASEAN Centre for Energy](https://aseanenergy.org/)
- [HAPUA](https://www.hapua.org/)
- ASEAN Energy Database and ACE statistical reports
- ADB and World Bank energy-sector reports
- ASEAN Power Grid and LTMS-PIP materials
- OpenStreetMap for grid traces, substations, roads, and buildings

## Project ideas unique to ASEAN

### Tropical PV forecasting

Compare persistence, NWP features, satellite products, BMKG weather, and local PV data where available. Report ramp detection and probabilistic calibration, not only MAE.

### Islanded microgrid control

Build a diesel-solar-battery simulator with realistic fuel cost, load uncertainty, outages, and battery degradation. Compare rule-based dispatch, optimization, and safe RL.

### RUPTL-to-data pipeline

Extract RUPTL tables into a documented CSV/Parquet dataset. Normalize province/system names, fuel types, plant names, years, and capacity units. This would be useful even before any ML model.

### ASEAN Power Grid scheduling

Model cross-border trading, hydro exports, solar variability, and demand growth as a multi-region scheduling problem.

### Extreme-weather resilience

Use typhoon, monsoon, flood, wildfire/haze, and El Nino/La Nina features to study demand, renewable generation, outages, and restoration.

### Bahasa Indonesia educational notebooks

Create bilingual notebooks for power flow, load forecasting, PV forecasting, and PLN/ESDM data cleaning.

## Reading list

- IESR Indonesia Energy Transition Outlook
- ACE ASEAN Energy Outlook
- ADB energy-sector reports
- World Bank Indonesia energy and solar reports
- IRENA Indonesia and ASEAN country profiles
- PLN RUPTL and PLN Statistics

## Contribution standard for this section

When adding ASEAN resources, include:

- direct source link or exact search term
- country and institution
- English and local-language title when useful
- what data is available
- whether it is machine-readable
- what ML task it supports
- caveats about licensing, language, completeness, or update cadence

See [CONTRIBUTING.md](../.github/CONTRIBUTING.md).
