# Awesome-Federated-Data-Virtualization

# Top Federated Data Virtualization Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Logical Data Fabrics & Virtual Views, Distributed SQL Query Federation, Federated GraphQL & API Gateways, Ontology-Based Data Access (OBDA), Foreign Data Wrappers & Zero-Copy Lakehouse Tables*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Federated Data Virtualization**. These logical data fabrics, federated query engines, and API virtualization layers abstract physical storage locations—allowing applications, BI tools, and AI agents to query and join live relational databases, NoSQL stores, cloud data warehouses, S3/Iceberg lakes, and REST/gRPC APIs through unified virtual schemas without physically moving or duplicating data.

**Examples** include Palantir Foundry Virtual Tables, Starburst Galaxy, Dremio Cloud, Denodo Platform, Trino (Enterprise/Managed), Google BigQuery Omni, Snowflake (External & Apache Iceberg Tables), CData Virtuality & Connect Cloud, Hasura DDN, and GraphQL Mesh (The Guild) (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship distributed SQL virtualization engines (Trino, Presto, StarRocks, Apache Doris, Apache Calcite), federated GraphQL & API virtualization gateways (GraphQL Mesh, Hasura GraphQL Engine, Cosmo Router), PostgreSQL Foreign Data Wrappers (Supabase Wrappers, Steampipe, Multicorn), and Ontology-Based Data Access / semantic virtualization engines (Ontop, MindsDB, Cube) — ideal for data fabric architects, platform engineers, lakehouse leads, and API developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Virtual Tables (Palantir Foundry)](https://palantir.com)**  
  Zero-copy data virtualization layer registering external Snowflake, BigQuery, Databricks, and S3/Iceberg tables directly inside Foundry and the operational Ontology without duplicating storage.

- **[Starburst Galaxy](https://starburst.io)**  
  Fully managed cloud data lakehouse and federated SQL virtualization platform powered by Trino featuring Warp Speed caching, cross-cloud governance, and 50+ enterprise connectors.

- **[Dremio Cloud](https://dremio.com)**  
  Self-service lakehouse and data virtualization platform built on Apache Arrow and Apache Iceberg offering semantic virtual datasets, Reflections acceleration, and zero-copy database joins.

- **[Denodo Platform](https://denodo.com)**  
  Industry-benchmark enterprise data virtualization and logical data fabric suite unifying relational databases, cloud warehouses, SaaS APIs, and mainframes with AI-assisted query optimization.

- **[Trino (Enterprise / Managed Cloud Offerings)](https://trino.io)**  
  Commercial managed offerings (Starburst, Amazon Athena, Alibaba EMR) built around the open-source Trino MPP SQL engine for interactive cross-source data virtualization.

- **[Google BigQuery Omni](https://google.com)**  
  Multi-cloud analytics and data virtualization service enabling enterprises to query and join AWS S3 and Azure Blob Storage data in place using standard BigQuery SQL.

- **[Snowflake (External & Apache Iceberg Tables)](https://snowflake.com)**  
  Cloud data platform supporting zero-copy querying across external cloud object stores, open Apache Iceberg catalogs, and cross-cloud Direct Data Sharing.

- **[CData Virtuality & CData Connect Cloud](https://cdata.com)**  
  Enterprise data virtualization and universal connectivity platform exposing 270+ SaaS, ERP, CRM, and NoSQL sources as virtualized SQL databases and OData/REST APIs.

- **[Hasura DDN (Data Delivery Network)](https://hasura.io)**  
  Next-generation federated GraphQL and semantic data delivery platform uniting PostgreSQL, MongoDB, SQL Server, Snowflake, and REST APIs into a single low-latency supergraph.

- **[GraphQL Mesh (The Guild Platform)](https://the-guild.dev)**  
  Enterprise-supported federated API virtualization gateway unifying REST/OpenAPI, gRPC, SOAP, GraphQL subgraphs, SQL databases, and Kafka streams into a single federated graph.

## Open-Source GitHub Projects

- **[Trino (`trinodb/trino`)](https://github.com)**  
  Flagship open-source distributed MPP SQL query engine enabling virtualized views and cross-source joins across PostgreSQL, MySQL, MongoDB, Iceberg, Delta Lake, Kafka, Elasticsearch, and S3.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com)**  
  Leading open-source federated API virtualization framework unifying REST, OpenAPI/Swagger, gRPC, SOAP/WSDL, SQL databases, and Kafka topics behind a single type-safe GraphQL schema.

- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com)**  
  Popular open-source engine generating instant, low-latency GraphQL APIs with Remote Joins across PostgreSQL, SQL Server, BigQuery, and custom REST/GraphQL endpoints.

- **[Apache Calcite (`apache/calcite`)](https://github.com)**  
  Industry-standard open-source dynamic data management and SQL query optimization framework providing cost-based federated query planning, predicate pushdowns, and adapters across dozens of sources.

- **[Presto (`prestodb/presto` & Prestissimo C++ Velox)](https://github.com)**  
  Battle-tested Linux Foundation open-source distributed SQL engine originally created at Meta for low-latency federated virtualization across petabyte lakes and operational databases.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  Ultra-fast, in-process open-source analytical SQL engine featuring native extensions to mount and join live PostgreSQL, MySQL, SQLite, S3 Parquet, Iceberg, and Delta tables in place without ETL.

- **[StarRocks (`StarRocks/starrocks`) & Apache Doris (`apache/doris`)](https://github.com)**  
  Next-generation open-source vectorized MPP analytical engines featuring Multi-Catalog virtualization to query and join Iceberg, Hive, Hudi, MySQL, PostgreSQL, and Oracle tables at sub-second speed.

- **[Ontop (`ontop/ontop`)](https://github.com)**  
  Premier open-source Ontology-Based Data Access (OBDA) and semantic data virtualization engine (Stardog virtual-graph alternative) translating SPARQL queries over W3C OWL ontologies into live SQL.

- **[MindsDB (`mindsdb/mindsdb`)](https://github.com)**  
  Open-source AI data virtualization platform connecting 200+ databases, SaaS applications, and vector stores into a unified virtual SQL/AI layer for cross-source queries and predictive models.

- **[PostgreSQL Foreign Data Wrappers (`postgres_fdw`, `mongo_fdw`, `tds_fdw`, `multicorn`)](https://github.com)**  
  Built-in SQL/MED (`Management of External Data`) virtualization layer in PostgreSQL allowing standard Postgres instances to expose remote RDBMS, NoSQL, CSV, and API data as local virtual views.

- **[Supabase Wrappers (`supabase/wrappers`)](https://github.com)**  
  Modern open-source Rust framework for building PostgreSQL Foreign Data Wrappers with pre-built virtual connectors for Stripe, Firebase, BigQuery, ClickHouse, Airtable, S3, and Redis.

- **[Steampipe (`turbot/steampipe`)](https://github.com)**  
  Developer-favorite open-source CLI and PostgreSQL FDW virtualization server exposing 140+ live cloud, SaaS, and DevOps APIs (AWS, GitHub, Kubernetes, Okta, Jira, Slack) as queryable SQL tables.

- **[WunderGraph Cosmo (`wundergraph/cosmo`) & Apollo Router (`apollographql/router`)](https://github.com)**  
  High-performance open-source GraphQL Federation routers unifying distributed microservice subgraphs, REST APIs, and event streams into a single governed enterprise supergraph.

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Leading open-source universal semantic layer virtualizing business metrics, dimensional models, and intelligent pre-aggregations across multiple underlying SQL warehouses behind SQL/REST/GraphQL APIs.

- **[GlareDB (`GlareDB/glaredb`)](https://github.com)**  
  Modern open-source SQL database written in Rust designed specifically for hybrid data virtualization—joining PostgreSQL, BigQuery, Snowflake, MongoDB, and Parquet files in one query.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com)**  
  Extensible, high-performance open-source query execution engine written in Rust using Apache Arrow—serving as the core building block for custom federated SQL and virtualization systems.

- **[Apache Drill (`apache/drill`)](https://github.com)**  
  Schema-free open-source SQL virtualization engine engineered for ad-hoc exploration and joins across self-describing JSON/Parquet files, MongoDB, HBase, Kafka, and RDBMS sources.

- **[Dremio OSS (`dremio/dremio-oss`)](https://github.com)**  
  Open-source edition of Dremio's Arrow-native SQL lakehouse engine enabling virtual datasets, cross-source joins, and Apache Iceberg table management.

- **[Apache Ranger (`apache/ranger`) & OPA (`open-policy-agent/opa`)](https://github.com)**  
  Essential open-source fine-grained authorization engines enforcing centralized row-level filtering, dynamic column masking, and RBAC policies across virtualized Trino, Presto, and API views.
