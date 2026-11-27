
dbt = data build tool
- mainly uses SQL to define data models and transformations.

dbt-core is free and open-source.
dbt-cloud is the enterprise/proprietary version

who is dbt for? any user that needs to transform data

Command for creating a new dbt project: `dbt init`

Profiles are saved in `profiles.yml` file.

DuckDB is an open-source serverless database.

Command to test dbt configurations and verify connectivity to data sources: `dbt debug`


**Workflow for dbt**
1. Create project `dbt init`
2. Define configuration `profiles.yml`
3. Create / use models / tremplates
4. Instantiate models `dbt run`
5. Verify / Test / Troubleshoot
6. Repeat as needed


Command to execute the data transformations: `dbt run`
- Run whenever there is a model change or when the data process needs to be materialized.


