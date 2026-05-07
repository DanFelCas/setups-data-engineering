# dbt Deployment Guide (Snowflake)

This guide covers installing dbt, connecting it to Snowflake and running your first models.

---

## Set Up a Virtual Environment
 
Create and activate an isolated Python environment before installing dbt.
 
```bash
python3 -m venv dbt_env
source dbt_env/bin/activate
```
 
---

## Install dbt
 
```bash
pip install dbt-core dbt-snowflake
```
 
Verify the installation:
 
```bash
dbt --version
```
 
Expected output:
 
```
Core:
  - installed: 1.11.8
  - latest:    1.11.8 - Up to date!
 
Plugins:
  - snowflake: 1.11.4 - Up to date!
```
 
---

## Initialize a Project
 
```bash
dbt init my_dbt_project
```
 
This creates the project scaffold and walks you through the initial connection setup, including your Snowflake account, warehouse, and target schema.
 
### Project Structure
 
After initialization, the project directory looks like this:
 
```
my_dbt_project/
├── dbt_project.yml       # project configuration: name, models paths, materializations
├── packages.yml          # external package dependencies
├── models/               # SQL transformation models
├── seeds/                # CSV files loaded as tables
├── tests/                # custom data tests
├── macros/               # reusable Jinja macros
└── target/               # compiled SQL and run artifacts (gitignored)
```
 
### Key Configuration: dbt_project.yml
 
`dbt_project.yml` is the main configuration file. It controls model paths, default materializations, and tags. For example, to set all models in the `marts/` folder to materialize as tables:
 
```yaml
models:
  my_dbt_project:
    marts:
      +materialized: table
    staging:
      +materialized: view
```
 
---

## Configure the Snowflake Connection
 
dbt stores connection profiles in `~/.dbt/profiles.yml`, outside the project directory. This file is shared across projects and should never be committed to version control.
 
A minimal Snowflake profile looks like this:
 
```yaml
my_dbt_project:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: your_account_identifier
      user: your_user
      password: your_password
      role: TRANSFORMER
      database: ANALYTICS
      warehouse: COMPUTE_WH
      schema: DEV_YOUR_NAME
      threads: 4
 
    prod:
      type: snowflake
      account: your_account_identifier
      user: your_user
      password: your_password
      role: TRANSFORMER
      database: ANALYTICS
      warehouse: COMPUTE_WH
      schema: PROD
      threads: 8
```
 
> **Note:** The profile name (`my_dbt_project`) must match the `profile:` field in `dbt_project.yml`.
 
---
 
 ## Validate the Connection
 
```bash
dbt debug
```
 
If the connection fails, edit your profiles file with the correct credentials and re-run:
 
```bash
nano ~/.dbt/profiles.yml
```
 
To target a specific environment:
 
```bash
dbt debug --target prod
```
 
---

## Prepare the Workspace
 
Clean compiled artifacts from previous runs, then install any packages defined in `packages.yml`.
 
```bash
dbt clean
dbt deps
```
 
---

## Load Seed Data
 
Seeds are CSV files in the `seeds/` directory that dbt loads as tables in Snowflake.
 
```bash
dbt seeds
```
 
---

## Run Models
 
Run all models:
 
```bash
dbt run
```
 
Run against a specific target environment:
 
```bash
dbt run --target prod
```
 
Re-run failed models and their downstream dependents:
 
```bash
dbt run --select result:fail+
```
 
Run only models modified since the last recorded state:
 
```bash
dbt run --select state:modified+  --state path/to/prior/manifest
```
 
> **Note:** `state:modified+` compares against a `manifest.json` from a previous run. This is typically used in CI pipelines to avoid running unchanged models.
 
Run models by tag:
 
```bash
dbt run --select tag:critical
```
 
---

## Test Models
 
dbt ships with four built-in tests: `unique`, `not_null`, `accepted_values`, and `relationships`. Tests are defined in `.yml` files alongside your models.
 
Run all tests:
 
```bash
dbt test
```
 
Run tests for a specific model:
 
```bash
dbt test --select my_model
```
 
Run only tests of a specific type:
 
```bash
dbt test --select test_type:generic
dbt test --select test_type:singular
```
 
---

## Build (Run Everything)
 
`dbt build` runs seeds, models, snapshots, and tests together in DAG order. It is the recommended command when you want a full end-to-end execution.
 
```bash
dbt build
```
 
Build only a specific model and its upstream dependencies:
 
```bash
dbt build --select +my_model
```
 
---

## Generate and Serve Documentation
 
dbt can generate a documentation site with model descriptions, column definitions, and a lineage graph.
 
Generate the docs:
 
```bash
dbt docs generate
```
 
Serve them locally:
 
```bash
dbt docs serve
```
 
This starts a local web server at `http://localhost:8080`. The lineage graph is available under the project explorer.
 
---
 
## Common Selector Patterns
 
| Selector | Description |
|---|---|
| `dbt run --select my_model` | Run a single model |
| `dbt run --select +my_model` | Run a model and all its upstream dependencies |
| `dbt run --select my_model+` | Run a model and all its downstream dependents |
| `dbt run --select tag:critical` | Run all models with the `critical` tag |
| `dbt run --select result:fail+` | Re-run failed models and their dependents |
| `dbt run --select state:modified+` | Run models changed since last state |
| `dbt run --select models/marts/` | Run all models in a directory |
