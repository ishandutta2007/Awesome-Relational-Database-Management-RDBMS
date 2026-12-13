# Awesome-Relational-Database-Management-RDBMS

# Top Relational Database Management (RDBMS) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Open-Source Engines, Managed Cloud Databases & Enterprise RDBMS*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Relational Database Management (RDBMS)**. These systems store structured data in tables with strict schemas, enforce ACID transactions, and support SQL for querying—remaining the backbone of transactional applications, analytics, and enterprise systems despite the rise of NoSQL.

**Examples** include Oracle Database, PostgreSQL, MySQL, Microsoft SQL Server, IBM Db2, MariaDB, Amazon RDS, Google Cloud SQL, CockroachDB, SAP HANA, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has the strongest open-source foundation in the entire series. **PostgreSQL** is widely regarded as the default choice for new applications in 2026—permissively licensed (PostgreSQL License), highly extensible, and good enough at JSON to postpone a separate document database . **MySQL** remains the most widely deployed engine, though its GPL licensing has driven many teams to PostgreSQL or MariaDB . **MariaDB** is a GPLv2 fork of MySQL with a more permissive client library and built-in vector search . **Firebird** and **SQLite** round out the open-source relational landscape. The gap versus commercial RDBMS is enterprise support, managed operations, and vendor-specific features—not core engine capability.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Database](https://www.oracle.com/database/)**  
  Enterprise RDBMS with PL/SQL, advanced partitioning, Real Application Clusters, and decades of mission-critical deployments. Commercial license with a restricted free tier; current release 26ai . The benchmark against which other enterprise databases are measured.

- **[Amazon RDS](https://aws.amazon.com/rds/)**  
  Managed relational database service supporting PostgreSQL, MySQL, MariaDB, SQL Server, and Oracle. Handles provisioning, patching, backups, and Multi-AZ failover. The default choice for teams that want open-source engines without operational ownership.

- **[Google Cloud SQL](https://cloud.google.com/sql)**  
  Fully managed PostgreSQL, MySQL, and SQL Server with automated backups, replication, and maintenance. Integrates with Google Cloud's IAM and networking.

- **[Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server)**  
  Microsoft's enterprise RDBMS with T-SQL, SSIS/SSRS/SSAS integration, and tight Windows ecosystem alignment. Commercial licensing with Express (free) and Developer editions.

- **[IBM Db2](https://www.ibm.com/products/db2)**  
  Enterprise RDBMS with strong mainframe integration (z/OS) and BLU Acceleration for analytics. Commercial licensing.

- **[SAP HANA](https://www.sap.com/products/hana.html)**  
  In-memory, column-oriented RDBMS available as appliance or cloud service; tightly coupled with SAP's ERP ecosystem. Commercial licensing . Not a general-purpose database—adoption typically follows SAP application choices.

- **[CockroachDB Cloud](https://www.cockroachlabs.com/)**  
  Distributed SQL with Postgres wire compatibility, automatic sharding, and multi-region replication. **Licensing caveat**: As of September 2026, Cockroach Labs has stopped publishing new source code publicly, moving core development to private repositories . Existing public repos remain as historical snapshots. The managed cloud service continues under the CockroachDB Software License.

## Open-Source GitHub Projects

- **[PostgreSQL](https://github.com/postgres/postgres)**  
  The default open-source RDBMS in 2026 (PostgreSQL License, BSD-like). Version 19 (released November 2026) adds `REPACK (CONCURRENTLY)`, `pg_plan_advice` for plan stability, and read-your-writes consistency on standbys . Strong JSON support, extensions (PostGIS, pgvector), and 40+ years of active development. The safest general-purpose choice for new applications .

- **[MySQL](https://github.com/mysql/mysql-server)**  
  The most widely deployed relational engine, now at 9.7 LTS . Mature replication, enormous tool ecosystem, and the engine most hosting panels assume. **GPLv2 licensing**: Distributing MySQL inside commercial software requires releasing source under a GPL-compatible license or purchasing a commercial license from Oracle . This licensing fact explains much of the migration to PostgreSQL and MariaDB.

- **[MariaDB](https://github.com/MariaDB/server)**  
  GPLv2 fork of MySQL (created by MySQL's original author) with LGPL client libraries that are friendlier for linking . Version 11.8 LTS added native vector search, removing the need for a separate extension on AI-adjacent workloads . MySQL-compatible but diverged over time—not interchangeable in every scenario .

- **[Firebird](https://github.com/FirebirdSQL/firebird)**  
  Open-source RDBMS under the InterBase Public License and Initial Developer's Public License (both MPL 1.1 variants, OSI-approved) . Lightweight, embeddable, and well-suited for embedded and small-to-mid deployments. Smaller community than PostgreSQL or MySQL.

- **[SQLite](https://github.com/sqlite/sqlite)**  
  The most deployed database engine (public domain), embedded in browsers, phones, and applications. Not a client-server RDBMS, but relational and SQL-compliant. The default for local storage and edge/embedded scenarios.

### Additional Strong Open-Source Options

- **YugabyteDB** — Open-source (Apache 2.0) distributed SQL with PostgreSQL wire compatibility, automatic sharding, and Raft-based replication . For teams needing PostgreSQL semantics at global scale.
- **Trino** — Open-source (Apache 2.0) distributed SQL query engine for big data analytics . Not an RDBMS for transactions—a federated query layer over data sources.
- **DuckDB** — Embedded analytical RDBMS (MIT) optimized for OLAP workloads; the "SQLite for analytics."

**Frameworks for building custom systems**: For a **new transactional application**, **PostgreSQL** is the safest default in 2026—permissive licensing, broad feature set, and ecosystem depth . For **read-heavy LAMP-style workloads** where the team already has MySQL expertise, **MySQL** or **MariaDB** remain viable, with MariaDB preferred if GPL linking is a concern . For **distributed SQL across regions**, **YugabyteDB** offers PostgreSQL compatibility without the licensing uncertainty now surrounding CockroachDB . For **embedded or edge storage**, **SQLite** is unmatched in deployment simplicity. For **managed operations without ownership**, **Amazon RDS** or **Google Cloud SQL** abstract the operational burden at a cost.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Licensing is the hidden differentiator**: PostgreSQL is permissive (PostgreSQL License) . MySQL is GPLv2 with a commercial option . MariaDB is GPLv2 with LGPL client libraries . CockroachDB is no longer open-source in the traditional sense—new source code is private, and existing repos are frozen . Verify license compatibility before embedding any database in a distributed product.
- **Benchmarks are workload-specific**: Comparative studies show contradictory results—PostgreSQL outperformed MySQL on complex JOINs and concurrent read-write workloads in some tests, while MySQL showed advantages in simpler operations on smaller datasets . There is no universal "fastest" engine; test against your queries and hardware.
- **"Open-source" vs. "source-available"**: CockroachDB's shift to private development means its public repository no longer reflects current code . The license (CockroachDB Software License) remains, but the open-source development model has ended for the core product.
- **SAP HANA is not a drop-in PostgreSQL replacement**: It is an in-memory appliance tightly coupled to SAP's application stack . Adoption typically follows SAP ERP decisions, not independent database selection.

---

**Made for database administrators, backend developers, and architects selecting relational database engines and managed services.**  
Let's make RDBMS choices more informed, licensing-aware, and honestly benchmarked.
