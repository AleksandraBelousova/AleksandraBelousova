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
| **[PostgreSQL to ClickHouse CDC Pipeline](https://github.com/AleksandraBelousova/clinicalsync-realtime-cdc-dwh)** | Heterogeneous DB replication (PostgreSQL WAL → Debezium → Avro / Schema Registry → Kafka → ClickHouse) with dbt data quality gates. | **Sub-second replication latency** with 100% schema evolution resilience and 15 automated data quality tests. | `Debezium` `Kafka` `Avro` `Schema Registry` `ClickHouse` `dbt` `Airflow` |
| **[PostgreSQL ETL Pipeline with HashiCorp Vault](https://github.com/AleksandraBelousova/PostgreSQL-ETL-Pipeline-with-HashiCorp-Vault)** | Secure, containerised system for ingesting, storing, and analysing data, leveraging network-isolated PostgreSQL and HashiCorp Vault for runtime secrets management. | **Production-ready secret isolation** with automated two-step initialisation and zero hardcoded credentials. | `PostgreSQL` `HashiCorp Vault` `Python` `Pandas` `Docker` |
