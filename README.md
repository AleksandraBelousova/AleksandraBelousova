### Skills

| Category | Tech Stack |
| :--- | :--- |
| **Languages** | Python, SQL |
| **DB & DWH** | ClickHouse, PostgreSQL |
| **Streaming & CDC** | Apache Kafka, Redpanda, Debezium, Confluent Schema Registry, Avro |
| **DE & Orchestration** | dbt (dbt-core, dbt-clickhouse), Apache Airflow, Prefect |
| **Infra & Security** | Docker, Docker Compose, Kubernetes (Manifests), FastAPI, AWS (S3), HashiCorp Vault |
| **Data & Validation** | Pandas, NumPy, Dask, Pydantic, Scikit-learn |

---

### Projects

| Project | System Architecture | Key Result / Metric | Tech Stack |
| :--- | :--- | :--- | :--- |
| **[PostgreSQL to ClickHouse CDC Pipeline](https://github.com/AleksandraBelousova/PostgreSQL-to-ClickHouse-CDC-Pipeline)** | Heterogeneous DB replication (PostgreSQL WAL → Debezium → Avro / Schema Registry → Kafka → ClickHouse) with dbt data quality gates, orchestrated by Airflow. | **15 automated dbt data quality tests**: schema checks plus business rules (non-negative billing, no duplicate patients, patient–clinic consistency). | `Debezium` `Kafka` `Avro` `Schema Registry` `ClickHouse` `dbt` `Airflow` |
| **[PostgreSQL ETL Pipeline with HashiCorp Vault](https://github.com/AleksandraBelousova/PostgreSQL-ETL-Pipeline-with-HashiCorp-Vault)** | Containerised system for ingesting, storing, and analysing data, with a network-isolated PostgreSQL and HashiCorp Vault for runtime secrets management. | **Runtime secrets from Vault**: database credentials are fetched at runtime, none live in application code, and the database port is not exposed to the host. | `PostgreSQL` `HashiCorp Vault` `Python` `Pandas` `Docker` |`PostgreSQL` `HashiCorp Vault` `Python` `Pandas` `Docker` |
