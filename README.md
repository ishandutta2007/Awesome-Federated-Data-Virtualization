<p align="center">
  <img src="assets/banner.svg" alt="Awesome Federated Data Virtualization - Logical Data Fabrics, Distributed SQL Federation, and GraphQL Gateways" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Federated-Data-Virtualization/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Federated-Data-Virtualization/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Federated-Data-Virtualization?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follww" /></a>
</p>

# 🚀 Awesome Federated Data Virtualization

## 🌐 Top Federated Data Virtualization Ecosystem: SaaS Platforms & Open-Source Engines

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Logical Data Fabrics & Virtual Views, Distributed SQL Query Federation, Federated GraphQL & API Gateways, Ontology-Based Data Access (OBDA), Foreign Data Wrappers & Zero-Copy Lakehouse Tables*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Federated Data Virtualization**. These logical data fabrics, federated query engines, and API virtualization layers abstract physical storage locations—allowing applications, BI tools, and AI agents to query and join live relational databases, NoSQL stores, cloud data warehouses, S3/Iceberg lakes, and REST/gRPC APIs through unified virtual schemas without physically moving or duplicating data.

**Examples** include Palantir Foundry Virtual Tables, Starburst Galaxy, Dremio Cloud, Denodo Platform, Trino (Enterprise/Managed), Google BigQuery Omni, Snowflake (External & Apache Iceberg Tables), CData Virtuality & Connect Cloud, Hasura DDN, and GraphQL Mesh (The Guild) (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship distributed SQL virtualization engines (Trino, Presto, StarRocks, Apache Doris, Apache Calcite, DuckDB, Polars), federated GraphQL & API virtualization gateways (GraphQL Mesh, Hasura GraphQL Engine, Cosmo Router), PostgreSQL Foreign Data Wrappers (Supabase Wrappers, Steampipe), and Ontology-Based Data Access / semantic virtualization engines (Ontop, MindsDB, Cube) — ideal for data fabric architects, platform engineers, lakehouse leads, and API developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📚 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **Data Virtualization** market is valued at approximately **$6.24B–$6.68B in 2025** and is projected to reach **$7.37B–$8.10B in 2026** (growing at an **17.8%–20.4% CAGR**), driven by AI-ready data fabrics, multi-cloud analytics, and zero-copy lakehouse architectures. The sector is **moderately concentrated** at the enterprise core—led by Denodo, Informatica, IBM, and hyperscalers (AWS, Google Cloud, Snowflake)—while remaining **fragmented across the long tail** of open-source distributed SQL engines, GraphQL federation gateways, and specialized semantic layers.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery Omni](https://google.com)** | Multi-cloud analytics and data virtualization service enabling enterprises to query and join AWS S3 and Azure Blob Storage data in place using standard BigQuery SQL. | **$6.25 / TiB** scanned (on-demand); active logical storage ~$0.023 / GiB/month | **Free Forever:** 1 TiB query data/month & 10 GiB active storage/month (BigQuery Sandbox) | **~$3.55T** market cap (~$471B TTM revenue, Alphabet) |
| **[Trino (Enterprise / Managed Cloud Offerings)](https://trino.io)** | Commercial managed offerings (Amazon Athena, Starburst, Alibaba EMR) built around the open-source Trino MPP SQL engine for interactive cross-source data virtualization. | **$5.00 / TB** scanned (Amazon Athena on-demand, 10 MB min/query); Provisioned from ~$0.30/DPU-hr | **No SQL query free tier** on Athena (DDL & failed 0-byte queries free); Starburst Galaxy offers 3 forever-free clusters | **~$2.95T** market cap (Amazon; AWS ~$128.7B annual revenue) |
| **[Palantir Virtual Tables (Palantir Foundry)](https://palantir.com)** | Zero-copy data virtualization layer registering external Snowflake, BigQuery, Databricks, and S3/Iceberg tables directly inside Foundry and the operational Ontology without duplicating storage. | **$250,000+ / year** (typical commercial entry-level contract) | **No self-serve free trial**; gated enterprise AIP Bootcamps / Discovery Pilots (scoping workshops) | **~$430B–$500B** market cap ($4.48B FY25 revenue) |
| **[Snowflake (External & Apache Iceberg Tables)](https://snowflake.com)** | Cloud data platform supporting zero-copy querying across external cloud object stores, open Apache Iceberg catalogs, and cross-cloud Direct Data Sharing. | **$2.00 / credit** (Standard edition on-demand, AWS US East); Enterprise $3.00/credit | **30-day free trial** with **$400 in free usage credits** | **~$104B** market cap (~$4.68B+ annual revenue) |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed cloud data lakehouse and federated SQL virtualization platform powered by Trino featuring Warp Speed caching, cross-cloud governance, and 50+ enterprise connectors. | **$0.50 / credit** (Pro tier); Enterprise $0.75/credit | **Free Forever:** Up to 3 forever-free clusters; **30-day free trial** with **$500 in compute credits** | **$3.4B** peak valuation ($100M+ ARR) |
| **[Denodo Platform](https://denodo.com)** | Industry-benchmark enterprise data virtualization and logical data fabric suite unifying relational databases, cloud warehouses, SaaS APIs, and mainframes with AI-assisted query optimization. | **Hourly PAYG** via AWS/Azure/GCP marketplaces or volume-based Team/Enterprise tiers (quoted by GB processed) | **30-day free trial** (Professional / Denodo Agora cloud) + free Developer evaluation tier | **Private Unicorn** (~$150M–$290M est. ARR) |
| **[Hasura DDN (Data Delivery Network)](https://hasura.io)** | Next-generation federated GraphQL and semantic data delivery platform uniting PostgreSQL, MongoDB, SQL Server, Snowflake, and REST APIs into a single low-latency supergraph. | **$5 / active model / month** (models with ≥1,000 hits/month) | **Free Forever:** $0 hosted API data layer for individual/small-scale projects (connector compute $0.075/vCPU-hr if scaled) | **$1.0B** valuation ($40M+ est. ARR) |
| **[CData Virtuality & CData Connect Cloud](https://cdata.com)** | Enterprise data virtualization and universal connectivity platform exposing 270+ SaaS, ERP, CRM, and NoSQL sources as virtualized SQL databases and OData/REST APIs. | **~$7,500+ / year** (Connect Cloud SMB) / **~$9,600+ / year** (Data Virtuality core baseline) | **No open self-serve free trial**; gated sales demos, POCs, and developer-tier access | **$800M+** valuation ($100M est. ARR) |
| **[Dremio Cloud](https://dremio.com)** | Self-service lakehouse and data virtualization platform built on Apache Arrow and Apache Iceberg offering semantic virtual datasets, Reflections acceleration, and zero-copy database joins. | **$0.20 / DCU** (Dremio Compute Unit, billed per second, 60s min) | **30-day free trial** with **$400 in credits** (no credit card required) | **~$600M (€515M)** SAP acquisition ($2B peak 2022 valuation; $40M–$66M est. ARR) |
| **[GraphQL Mesh (The Guild Platform)](https://the-guild.dev)** | Enterprise-supported federated API virtualization gateway unifying REST/OpenAPI, gRPC, SOAP, GraphQL subgraphs, SQL databases, and Kafka streams into a single federated graph. | **$20 / month** (GraphQL Hive Pro, includes 1M operations; +$10 per additional 1M ops) | **Free Forever:** Hobby tier ($0, unlimited seats/projects, **1M operations/month**, 7-day retention) | **Private Collective** (undisclosed valuation/ARR) |



## 🛠️ Open-Source GitHub Projects

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** <a href="https://github.com/duckdb/duckdb/stargazers"><img src="https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Ultra-fast, in-process open-source analytical SQL engine featuring native extensions to mount and join live PostgreSQL, MySQL, SQLite, S3 Parquet, Iceberg, and Delta tables in place without ETL.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** <a href="https://github.com/pola-rs/polars/stargazers"><img src="https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white" alt="GitHub_Stars"></a>  
  Blazingly fast multi-threaded DataFrame and SQL query engine written in Rust with lazy evaluation and zero-copy Arrow streaming across Parquet, Iceberg, Delta Lake, and cloud object stores.

- **[MindsDB (`mindsdb/mindsdb`)](https://github.com/mindsdb/mindsdb)** <a href="https://github.com/mindsdb/mindsdb/stargazers"><img src="https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source AI data virtualization platform connecting 200+ databases, SaaS applications, and vector stores into a unified virtual SQL/AI layer for cross-source queries and predictive models.

- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com/hasura/graphql-engine)** <a href="https://github.com/hasura/graphql-engine/stargazers"><img src="https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white" alt="GitHub_Stars"></a>  
  Popular open-source engine generating instant, low-latency GraphQL APIs with Remote Joins across PostgreSQL, SQL Server, BigQuery, and custom REST/GraphQL endpoints.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** <a href="https://github.com/cube-js/cube/stargazers"><img src="https://img.shields.io/github/stars/cube-js/cube?style=social&color=white" alt="GitHub_Stars"></a>  
  Leading open-source universal semantic layer virtualizing business metrics, dimensional models, and intelligent pre-aggregations across multiple underlying SQL warehouses behind SQL/REST/GraphQL APIs.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** <a href="https://github.com/prestodb/presto/stargazers"><img src="https://img.shields.io/github/stars/prestodb/presto?style=social&color=white" alt="GitHub_Stars"></a>  
  Battle-tested Linux Foundation open-source distributed SQL engine originally created at Meta for low-latency federated virtualization across petabyte lakes and operational databases.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** <a href="https://github.com/apache/doris/stargazers"><img src="https://img.shields.io/github/stars/apache/doris?style=social&color=white" alt="GitHub_Stars"></a>  
  High-performance open-source vectorized MPP analytical database featuring Multi-Catalog virtualization to query and join Iceberg, Hive, Hudi, MySQL, PostgreSQL, and Oracle tables at sub-second speed.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** <a href="https://github.com/trinodb/trino/stargazers"><img src="https://img.shields.io/github/stars/trinodb/trino?style=social&color=white" alt="GitHub_Stars"></a>  
  Flagship open-source distributed MPP SQL query engine enabling virtualized views and cross-source joins across PostgreSQL, MySQL, MongoDB, Iceberg, Delta Lake, Kafka, Elasticsearch, and S3.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** <a href="https://github.com/open-policy-agent/opa/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white" alt="GitHub_Stars"></a>  
  General-purpose open-source policy engine enforcing fine-grained authorization, row-level filtering, and dynamic column masking across virtualized Trino, Presto, and API views.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** <a href="https://github.com/StarRocks/starrocks/stargazers"><img src="https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white" alt="GitHub_Stars"></a>  
  Next-generation open-source vectorized MPP analytical engine featuring Multi-Catalog virtualization to query and join Iceberg, Hive, Hudi, and JDBC sources without data ingestion.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com/apache/datafusion)** <a href="https://github.com/apache/datafusion/stargazers"><img src="https://img.shields.io/github/stars/apache/datafusion?style=social&color=white" alt="GitHub_Stars"></a>  
  Extensible, high-performance open-source query execution engine written in Rust using Apache Arrow—serving as the core building block for custom federated SQL and virtualization systems.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** <a href="https://github.com/apache/iceberg/stargazers"><img src="https://img.shields.io/github/stars/apache/iceberg?style=social&color=white" alt="GitHub_Stars"></a>  
  Open table format for huge analytic datasets enabling zero-copy multi-engine virtualization across Trino, Spark, Flink, DuckDB, Snowflake, and BigQuery.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** <a href="https://github.com/turbot/steampipe/stargazers"><img src="https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white" alt="GitHub_Stars"></a>  
  Developer-favorite open-source CLI and PostgreSQL FDW virtualization server exposing 140+ live cloud, SaaS, and DevOps APIs (AWS, GitHub, Kubernetes, Okta, Jira, Slack) as queryable SQL tables.

- **[Ibis (`ibis-project/ibis`)](https://github.com/ibis-project/ibis)** <a href="https://github.com/ibis-project/ibis/stargazers"><img src="https://img.shields.io/github/stars/ibis-project/ibis?style=social&color=white" alt="GitHub_Stars"></a>  
  Portable Python dataframe library that compiles unified expressions to 20+ backends (DuckDB, Trino, Polars, BigQuery, Snowflake, PostgreSQL) for federated analytics.

- **[Apache Calcite (`apache/calcite`)](https://github.com/apache/calcite)** <a href="https://github.com/apache/calcite/stargazers"><img src="https://img.shields.io/github/stars/apache/calcite?style=social&color=white" alt="GitHub_Stars"></a>  
  Industry-standard open-source dynamic data management and SQL query optimization framework providing cost-based federated query planning, predicate pushdowns, and adapters across dozens of sources.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** <a href="https://github.com/ardatan/graphql-mesh/stargazers"><img src="https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white" alt="GitHub_Stars"></a>  
  Leading open-source federated API virtualization framework unifying REST, OpenAPI/Swagger, gRPC, SOAP/WSDL, SQL databases, and Kafka topics behind a single type-safe GraphQL schema.

- **[Apache Drill (`apache/drill`)](https://github.com/apache/drill)** <a href="https://github.com/apache/drill/stargazers"><img src="https://img.shields.io/github/stars/apache/drill?style=social&color=white" alt="GitHub_Stars"></a>  
  Schema-free open-source SQL virtualization engine engineered for ad-hoc exploration and joins across self-describing JSON/Parquet files, MongoDB, HBase, Kafka, and RDBMS sources.

- **[Dremio OSS (`dremio/dremio-oss`)](https://github.com/dremio/dremio-oss)** <a href="https://github.com/dremio/dremio-oss/stargazers"><img src="https://img.shields.io/github/stars/dremio/dremio-oss?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source edition of Dremio's Arrow-native SQL lakehouse engine enabling virtual datasets, cross-source joins, and Apache Iceberg table management.

- **[WunderGraph Cosmo (`wundergraph/cosmo`)](https://github.com/wundergraph/cosmo)** <a href="https://github.com/wundergraph/cosmo/stargazers"><img src="https://img.shields.io/github/stars/wundergraph/cosmo?style=social&color=white" alt="GitHub_Stars"></a>  
  High-performance open-source GraphQL Federation router and schema registry unifying distributed microservice subgraphs, REST APIs, and event streams into a single governed enterprise supergraph.

- **[Apache Ranger (`apache/ranger`)](https://github.com/apache/ranger)** <a href="https://github.com/apache/ranger/stargazers"><img src="https://img.shields.io/github/stars/apache/ranger?style=social&color=white" alt="GitHub_Stars"></a>  
  Centralized open-source security and governance framework providing fine-grained row-level filtering, column masking, and RBAC policies across Trino, Presto, and Hadoop/Iceberg lakes.

- **[Ontop (`ontop/ontop`)](https://github.com/ontop/ontop)** <a href="https://github.com/ontop/ontop/stargazers"><img src="https://img.shields.io/github/stars/ontop/ontop?style=social&color=white" alt="GitHub_Stars"></a>  
  Premier open-source Ontology-Based Data Access (OBDA) and semantic data virtualization engine (Stardog virtual-graph alternative) translating SPARQL queries over W3C OWL ontologies into live SQL.

- **[GlareDB (`GlareDB/glaredb`)](https://github.com/GlareDB/glaredb)** <a href="https://github.com/GlareDB/glaredb/stargazers"><img src="https://img.shields.io/github/stars/GlareDB/glaredb?style=social&color=white" alt="GitHub_Stars"></a>  
  Modern open-source SQL database written in Rust designed specifically for hybrid data virtualization—joining PostgreSQL, BigQuery, Snowflake, MongoDB, and Parquet files in one query.

- **[Apollo Router (`apollographql/router`)](https://github.com/apollographql/router)** <a href="https://github.com/apollographql/router/stargazers"><img src="https://img.shields.io/github/stars/apollographql/router?style=social&color=white" alt="GitHub_Stars"></a>  
  High-performance Rust-based GraphQL Federation runtime routing and composing queries across distributed subgraphs into a unified supergraph API.

- **[Supabase Wrappers (`supabase/wrappers`)](https://github.com/supabase/wrappers)** <a href="https://github.com/supabase/wrappers/stargazers"><img src="https://img.shields.io/github/stars/supabase/wrappers?style=social&color=white" alt="GitHub_Stars"></a>  
  Modern open-source Rust framework for building PostgreSQL Foreign Data Wrappers with pre-built virtual connectors for Stripe, Firebase, BigQuery, ClickHouse, Airtable, S3, and Redis.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Federated-Data-Virtualization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Federated-Data-Virtualization&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Federated Data Virtualization**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to bookmark it and help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your data engineering, platform, and architecture teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms or open-source projects. Keep descriptions factual, include official links, and follow the existing formatting.

## ⚖️ Disclaimer

Pricing, free tier limits, valuations, and GitHub Stars_Counts are based on publicly available information at the time of writing and may change over time. Always verify current terms on each vendor's official website.
