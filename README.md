# Source Onboarding Framework (Databricks)

A config-driven framework for onboarding new data sources on Databricks. Adding a source takes one config entry.
The framework applies ingestion, data quality checks, masking, lineage and publishing without a new code.

**Status:** In progress

## Problem
In shared operations teams, every new source feed tend to get a custom pipeline with its own quality checks, PII handling
and monitoring. This framework turns source onboarding into a reviewed config change, so every feed inherits the same controls.

## Success Criteria
- [ ] A new source needs zero new code, only a config entry
- [ ] Every feed inherits the same quality controls: quality rules,masking, lineage,audit columns
- [ ] Onboarding happens through a reviewed change (config PR --> CI), not a manual deploy
- [ ] Soruce data is never silently altered: types preserve source precision and rejected rows are kept not dropped
- [ ] A failure can be traced to which feed, which rule, and which file from the ops view.

## Demo use case
Anti-money-laundering (AML) monitoring on IBM's synthetic AML transactions
dataset (HI-Small, Kaggle), split into two simulated source feeds:
- `card_platform` – CSV, credit card transactions
- `payments_hub` – JSON, all other payment formats

## Planned components
- [ ] Config-driven ingestion to bronze (Auto Loader)
- [ ] Medallion pipeline with data quality rules (silver/gold, star schema)
- [ ] Suspicious-activity report (fan-out/fan-in rules) + ops view
- [ ] Unity Catalog governance (column masking via access mapping)
- [ ] Lakeflow job orchestration
- [ ] Asset bundles + Github actions CI/CD
- [ ] Monitoring, staged failure and root-cause write up
- [ ] Design docs: standards, ADRs, runbook

## Tech
Databricks Free Edition · Delta Lake · Unity Catalog · Lakeflow · Python · SQL

## Data
Source data is not stored in this repo. See IBM's
"IBM Transactions for Anti Money Laundering (AML)" dataset on Kaggle.
