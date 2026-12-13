![Awesome RDBMS Banner](assets/banner.svg)

# Awesome-Relational-Database-Management-RDBMS 🗄️

## Top Relational Database Management (RDBMS) Ecosystem


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Open-Source Engines, Managed Cloud Databases & Enterprise RDBMS*  

**Last updated: March 2026**


<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>


This repository tracks notable **SaaS platforms** and **open-source projects** for **Relational Database Management (RDBMS)**. These systems store structured data in tables with strict schemas, enforce ACID transactions, and support SQL for querying—remaining the backbone of transactional applications, analytics, and enterprise systems despite the rise of NoSQL.


**Examples** include Oracle Database, PostgreSQL, MySQL, Microsoft SQL Server, IBM Db2, MariaDB, Amazon RDS, Google Cloud SQL, CockroachDB, SAP HANA, and their open-source equivalents (the category leaders and notable projects).


**Open-source emphasis**: This category has the strongest open-source foundation in the entire series. **PostgreSQL** is widely regarded as the default choice for new applications in 2026—permissively licensed (PostgreSQL License), highly extensible, and good enough at JSON to postpone a separate document database. **MySQL** remains the most widely deployed engine, though its GPL licensing has driven many teams to PostgreSQL or MariaDB. **MariaDB** is a GPLv2 fork of MySQL with a more permissive client library and built-in vector search. **Firebird** and **SQLite** round out the open-source relational landscape. The gap versus commercial RDBMS is enterprise support, managed operations, and vendor-specific features—not core engine capability.




Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.




## Table of Contents 📋

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support)
- [Star History](#star-history)




---




## Sector Overview & Market Dynamics 📊

The global RDBMS market is estimated at **$80–100B annually** (2024–2026), growing at ~10% CAGR driven by cloud migration and AI/analytics workloads. The sector is **moderately concentrated** at the enterprise tier (Oracle, Microsoft, AWS, Google, IBM, SAP capture ~70% of enterprise spend) but **highly fragmented** in the open-source and mid-market segments where PostgreSQL, MySQL/MariaDB, and distributed SQL vendors (CockroachDB, YugabyteDB, TiDB) compete vigorously. No single vendor "wins all"—workload specialization (OLTP vs. HTAP vs. analytics), licensing preferences, and cloud lock-in considerations sustain a multi-vendor equilibrium.




---




## SaaS/Hosted Platforms ☁️

| Product | Company Size (Revenue/Valuation) | Starting Price (USD/month) | Free Tier / Trial Limits | Description |
|---------|----------------------------------|----------------------------|---------------------------|-------------|
| **[Oracle Database](https://www.oracle.com/database/)** 🏛️ | ~$50B revenue (Oracle total), ~$400B market cap | **$1,300/month** per OCPU (Autonomous DB on OCI) / $47,500 per processor (perpetual) | **Always Free**: 2 Autonomous DB instances (1 OCPU, 20 GB storage each) forever on Oracle Cloud Free Tier | Enterprise RDBMS with PL/SQL, advanced partitioning, Real Application Clusters, and decades of mission-critical deployments. Commercial license with restricted free tier; current release 26ai. The benchmark against which other enterprise databases are measured. |
| **[Amazon RDS](https://aws.amazon.com/rds/)** ☁️ | ~$100B+ revenue (AWS 2024), RDS multi-billion | **$13/month** (db.t3.micro, PostgreSQL/MySQL, us-east-1) | **12-month Free Tier**: 750 hrs/mo db.t2.micro/db.t3.micro + 20 GB storage + 20 GB backup | Managed relational database service supporting PostgreSQL, MySQL, MariaDB, SQL Server, and Oracle. Handles provisioning, patching, backups, and Multi-AZ failover. Default choice for teams wanting open-source engines without operational ownership. |
| **[Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server)** 🪟 | ~$200B+ revenue (Microsoft 2024), ~$3T market cap | **$245/month** (Azure SQL DB General Purpose, 2 vCore) / $3,586 per core (Standard, perpetual) | **Always Free**: SQL Server Express (10 GB DB, 1 socket/4 cores). **Azure**: 250 GB free for 12 months (General Purpose) | Microsoft's enterprise RDBMS with T-SQL, SSIS/SSRS/SSAS integration, and tight Windows ecosystem alignment. Commercial licensing with Express (free) and Developer editions. |
| **[Google Cloud SQL](https://cloud.google.com/sql)** 🔍 | ~$40B+ revenue (GCP 2024) | **$9/month** (db-f1-micro, PostgreSQL/MySQL, us-central1) | **90-day Trial**: $300 credit (no permanent free tier for Cloud SQL) | Fully managed PostgreSQL, MySQL, and SQL Server with automated backups, replication, and maintenance. Integrates with Google Cloud's IAM and networking. |
| **[IBM Db2](https://www.ibm.com/products/db2)** 💼 | ~$60B revenue (IBM 2024), ~$130B market cap | **$292/month** (Db2 on Cloud Flex One, 2 vCPU/16GB) / $8,000+ per PVU (perpetual) | **Always Free**: Db2 Developer Community Edition (16 GB RAM, 4 cores). **Cloud**: 200 MB free tier | Enterprise RDBMS with strong mainframe integration (z/OS) and BLU Acceleration for analytics. Commercial licensing. |
| **[SAP HANA](https://www.sap.com/products/hana.html)** 🏢 | ~$30B+ revenue (SAP 2024), ~$180B market cap | **$580/month** (HANA Cloud, 1 HANA unit ~64GB) / $50,000+ per 64GB (on-prem) | **30-day Trial**: HANA Cloud Trial (30 GB). **Express Edition**: Free up to 32 GB RAM | In-memory, column-oriented RDBMS available as appliance or cloud service; tightly coupled with SAP's ERP ecosystem. Commercial licensing. Not a general-purpose database—adoption typically follows SAP application choices. |
| **[CockroachDB Cloud](https://www.cockroachlabs.com/)** 🪳 | ~$5B valuation (2022), ~$100M+ ARR | **$365/month** (Dedicated, 1 node, 4 vCPU/16GB) / Serverless: $0.25/GB/mo + $1.50/1M RU | **Always Free (Serverless)**: 5M Request Units/month + 10 GB storage free forever | Distributed SQL with Postgres wire compatibility, automatic sharding, and multi-region replication. **Licensing caveat**: As of Sep 2026, Cockroach Labs stopped publishing new source code publicly; core development moved private. Existing public repos remain as historical snapshots. Managed cloud service continues under CockroachDB Software License. |




---




## Open-Source GitHub Projects 🌟

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** ⚡ | [![ClickHouse Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | Apache 2.0 | Real-time analytics database management system; column-oriented, vectorized execution, SQL-compatible. Not a traditional OLTP RDBMS but widely used for analytical workloads alongside relational systems. |
| **[DuckDB](https://github.com/duckdb/duckdb)** 🦆 | [![DuckDB Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | MIT | Embedded analytical RDBMS optimized for OLAP workloads; "SQLite for analytics." In-process, zero-config, blazing fast on Parquet/CSV/JSON. |
| **[CockroachDB](https://github.com/cockroachdb/cockroach)** 🪳 | [![CockroachDB Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers) | BSL 1.1 (source-available) | Distributed SQL with Postgres wire compatibility, automatic sharding, Raft replication, and multi-region support. Note: New development is private as of 2026; public repo is a snapshot. |
| **[TimescaleDB](https://github.com/timescale/timescaledb)** 📈 | [![TimescaleDB Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers) | Apache 2.0 | Time-series database packaged as a PostgreSQL extension; hypertables, continuous aggregates, compression, and native hypertables for scale. |
| **[PostgreSQL](https://github.com/postgres/postgres)** 🐘 | [![PostgreSQL Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers) | PostgreSQL License (BSD-like) | The default open-source RDBMS in 2026. Version 19 (Nov 2026) adds `REPACK (CONCURRENTLY)`, `pg_plan_advice`, read-your-writes consistency on standbys. Strong JSON, extensions (PostGIS, pgvector), 40+ years active development. Safest general-purpose choice. |
| **[Vitess](https://github.com/vitessio/vitess)** 🔗 | [![Vitess Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers) | Apache 2.0 | Database clustering system for horizontal scaling of MySQL; used at massive scale (YouTube, Slack, JD.com). Provides sharding, connection pooling, and query rewriting. |
| **[Apache Doris](https://github.com/apache/doris)** 🏗️ | [![Apache Doris Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | Apache 2.0 | Real-time analytics and hybrid search database for AI agents; MPP architecture, columnar storage, vectorized engine, MySQL protocol compatible. |
| **[Trino](https://github.com/trinodb/trino)** 🔍 | [![Trino Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) | Apache 2.0 | Distributed SQL query engine for big data analytics; federates across data sources (Hive, Iceberg, Delta Lake, PostgreSQL, MySQL, etc.). Not an RDBMS for transactions—a federated query layer. |
| **[StarRocks](https://github.com/starrocks/starrocks)** ⭐ | [![StarRocks Stars](https://img.shields.io/github/stars/starrocks/starrocks?style=social&color=white)](https://github.com/starrocks/starrocks/stargazers) | Apache 2.0 | Fastest open query engine for sub-second analytics on and off the data lakehouse; supports MySQL protocol, materialized views, and cost-based optimizer. |
| **[MySQL](https://github.com/mysql/mysql-server)** 🐬 | [![MySQL Stars](https://img.shields.io/github/stars/mysql/mysql-server?style=social&color=white)](https://github.com/mysql/mysql-server/stargazers) | GPLv2 | Most widely deployed relational engine (9.7 LTS). Mature replication, enormous tool ecosystem. **GPLv2 licensing**: Distributing MySQL in commercial software requires GPL-compatible license or commercial license from Oracle. |
| **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** 🌍 | [![YugabyteDB Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers) | Apache 2.0 | Distributed SQL with PostgreSQL wire compatibility, automatic sharding, Raft-based replication. For teams needing PostgreSQL semantics at global scale. |
| **[SQLite](https://github.com/sqlite/sqlite)** 💾 | [![SQLite Stars](https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white)](https://github.com/sqlite/sqlite/stargazers) | Public Domain | Most deployed database engine; embedded in browsers, phones, applications. Not client-server, but relational and SQL-compliant. Default for local storage and edge/embedded scenarios. |
| **[MariaDB](https://github.com/MariaDB/server)** 🦭 | [![MariaDB Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers) | GPLv2 (LGPL client libs) | GPLv2 fork of MySQL with LGPL client libraries. Version 11.8 LTS added native vector search. MySQL-compatible but diverged—NOT interchangeable in every scenario. |
| **[Firebird](https://github.com/FirebirdSQL/firebird)** 🔥 | [![Firebird Stars](https://img.shields.io/github/stars/FirebirdSQL/firebird?style=social&color=white)](https://github.com/FirebirdSQL/firebird/stargazers) | IPL/IDPL (MPL 1.1 variants) | Lightweight, embeddable RDBMS well-suited for embedded and small-to-mid deployments. Smaller community than PostgreSQL or MySQL. |




### Additional Strong Open-Source Options

- **TiDB** 🐼 — Open-source (Apache 2.0) distributed SQL with MySQL compatibility, HTAP support, and Raft-based replication. Used at massive scale (PingCAP, Shopee, etc.). [![TiDB Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers) (~40k+ stars)
- **SequoiaDB** 🌲 — Open-source (GPLv3) distributed NewSQL database with multi-model support (relational, JSON, object). [![SequoiaDB Stars](https://img.shields.io/github/stars/SequoiaDB/SequoiaDB?style=social&color=white)](https://github.com/SequoiaDB/SequoiaDB/stargazers)
- **OceanBase** 🌊 — Open-source (Apache 2.0) distributed relational database from Ant Group, used at massive scale for financial workloads. [![OceanBase Stars](https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white)](https://github.com/oceanbase/oceanbase/stargazers)
- **GreatSQL** 💎 — MySQL fork optimized for financial/transactional workloads, MGR enhancements, thread pool. [![GreatSQL Stars](https://img.shields.io/github/stars/GreatSQL/GreatSQL?style=social&color=white)](https://github.com/GreatSQL/GreatSQL/stargazers)




**Frameworks for building custom systems**: For a **new transactional application**, **PostgreSQL** is the safest default in 2026—permissive licensing, broad feature set, and ecosystem depth. For **read-heavy LAMP-style workloads** where the team already has MySQL expertise, **MySQL** or **MariaDB** remain viable, with MariaDB preferred if GPL linking is a concern. For **distributed SQL across regions**, **YugabyteDB** offers PostgreSQL compatibility without the licensing uncertainty now surrounding CockroachDB. For **embedded or edge storage**, **SQLite** is unmatched in deployment simplicity. For **managed operations without ownership**, **Amazon RDS** or **Google Cloud SQL** abstract the operational burden at a cost. For **real-time analytics alongside transactions**, consider **TiDB**, **StarRocks**, or **Apache Doris**.




---




## How to Contribute 🤝




1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.




Star the repo if you find it useful! ⭐




---




## Disclaimer ⚠️




- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Licensing is the hidden differentiator**: PostgreSQL is permissive (PostgreSQL License). MySQL is GPLv2 with a commercial option. MariaDB is GPLv2 with LGPL client libraries. CockroachDB is no longer open-source in the traditional sense—new source code is private, and existing repos are frozen. Verify license compatibility before embedding any database in a distributed product.
- **Benchmarks are workload-specific**: Comparative studies show contradictory results—PostgreSQL outperformed MySQL on complex JOINs and concurrent read-write workloads in some tests, while MySQL showed advantages in simpler operations on smaller datasets. There is no universal "fastest" engine; test against your queries and hardware.
- **"Open-source" vs. "source-available"**: CockroachDB's shift to private development means its public repository no longer reflects current code. The license (CockroachDB Software License) remains, but the open-source development model has ended for the core product.
- **SAP HANA is not a drop-in PostgreSQL replacement**: It is an in-memory appliance tightly coupled to SAP's application stack. Adoption typically follows SAP ERP decisions, not independent database selection.




---




## Support 💝

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive. Thank you!




---




## Star History ⭐

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Relational-Database-Management-RDBMS&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Relational-Database-Management-RDBMS&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Relational-Database-Management-RDBMS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Relational-Database-Management-RDBMS&type=date&legend=top-left)




---




**Made for database administrators, backend developers, and architects selecting relational database engines and managed services.**  🎯
Let's make RDBMS choices more informed, licensing-aware, and honestly benchmarked. 🚀
