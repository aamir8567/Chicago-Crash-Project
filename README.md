# Chicago Traffic Crash Lakehouse

An end-to-end Databricks lakehouse built on the City of Chicago's public traffic crash data. It answers one question a city road-safety team would ask:

> **When, where and in what conditions do Chicago crashes injure people, and which vehicles and drivers are involved?**

Built with Unity Catalog, a bronze/silver/gold (medallion) design, Auto Loader, Lakeflow declarative pipelines and jobs, an AI/BI dashboard, and Declarative Automation Bundles with GitHub Actions CI.

## Data sources

| Source | Grain | Link |
| --- | --- | --- |
| Traffic Crashes - Crashes | One row per crash | https://data.cityofchicago.org/d/85ca-t3if |
| Traffic Crashes - Vehicles | One row per vehicle in a crash | https://data.cityofchicago.org/d/68nd-jvt3 |
| Traffic Crashes - People | One row per person in a crash | https://data.cityofchicago.org/d/u6pd-qa9d |
| Open-Meteo historical weather | One row per day (JSON) | https://open-meteo.com/en/docs/historical-weather-api |

The three crash tables join on `crash_record_id`. Exact download requests, download dates and terms of use: _to be filled in (Milestone 1, Task 3)._

Raw data files are not stored in this repository. They are downloaded from the sources above and uploaded to a Unity Catalog volume.

## Repository layout

| Folder | What lives here |
| --- | --- |
| `notebooks/` | Databricks notebooks for each layer (bronze, silver, gold) and analysis |
| `sql/` | SQL scripts: Unity Catalog setup, table definitions, gold views |
| `docs/` | Data profile, data dictionary, architecture diagram, screenshots |
| `resources/` | Declarative Automation Bundle resource files (jobs, pipelines), added in Milestone 6 |
| `databricks.yml` | Bundle configuration, added in Milestone 6 |

## Architecture

_Bronze/silver/gold plan and diagram: to be filled in (Milestone 1, Task 7)._

## How to run

_To be filled in (Milestone 1, Task 7)._

## Project status

- [ ] Milestone 1: repo, Unity Catalog setup, raw landing, data profile, bronze tables
- [ ] Milestone 2: silver cleaning
- [ ] Milestone 3: gold star schema and tuning
- [ ] Milestone 4: materialized views, constraints, time travel, dashboard
- [ ] Milestone 5: Auto Loader, declarative pipeline, scheduled job
- [ ] Milestone 6: governance, bundles, CI
- [ ] Milestone 7: optimization and final write-up

## License

Code in this repository is released under the MIT License (see `LICENSE`). The data belongs to its publishers and is subject to their terms of use.
