![Awesome NoSQL Document Databases Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📚 Awesome-Nosql-Document-Database

## 🚀 Top NoSQL Document Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Document Stores, Managed Cloud Databases & Self-Hosted Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **NoSQL Document Databases**. These tools store semi-structured data as JSON-like documents—flexible schemas, nested objects, and query languages that map naturally to application objects—trading relational joins for horizontal scale and developer agility.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global NoSQL market is estimated at **$17.7B–$19.4B in 2026** (growing at ~27%–28% CAGR), with **document-oriented databases accounting for ~39%–40% (~$7B)** of total market share. The sector exhibits **moderate concentration**: hyperscalers (Microsoft, Amazon, Google) and pure-play leader MongoDB dominate enterprise DBaaS revenue at the top, while the edge remains **fragmented** with specialized, multi-model, and open-source engines competing for local-first, edge, and AI/vector workloads.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Overview & Best For | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Cosmos DB](https://azure.microsoft.com/en-us/products/cosmos-db/)** | **Fully managed NoSQL database** with global distribution, 5 consistency levels, and 99.999% availability SLA (<10ms P99). **Best for**: globally distributed applications needing configurable consistency and low-latency reads/writes. | **Microsoft**: ~$3.1T+ market cap / ~$245B+ annual revenue | Serverless from **$0.25 per 1M RUs** + **$0.25/GB-month**; Provisioned from **$0.008 per 100 RU/s-hour**. | **Free forever**: 1,000 RU/s throughput and 25 GB storage per month (1 account per Azure subscription). |
| **[Amazon DocumentDB](https://aws.amazon.com/documentdb/)** | **Managed document database** compatible with MongoDB workloads. **Best for**: AWS-native teams wanting a managed document store without operating MongoDB themselves. | **Amazon (AWS)**: ~$2.3T+ market cap / ~$638B+ annual revenue | Provisioned (`db.t4g.medium`) from **~$0.075–$0.083/hour** + ~$0.10/GB-mo; Serverless from **~$0.082–$0.091 per DCU-hour** (0.5 DCU min). | **30-day free trial**: 750 hours/month of `db.t3.medium`, 30M I/Os, 5 GB database storage, and 5 GB backup storage. |
| **[Google Cloud Firestore](https://cloud.google.com/firestore)** | **Serverless document database** with hierarchical collections/subcollections, real-time sync, and offline support. **Best for**: mobile and web developers wanting serverless document storage with real-time sync. | **Alphabet (Google)**: ~$2.2T+ market cap / ~$350B+ annual revenue | **$0.03 per 100K reads** ($0.30/M), **$0.09 per 100K writes** ($0.90/M), **$0.01 per 100K deletes** ($0.10/M). | **Free forever**: 50,000 reads, 20,000 writes, and 20,000 deletes per day. |
| **[Oracle Autonomous JSON Database](https://www.oracle.com/)** | **Autonomous document database** for JSON-centric application development. **Best for**: Oracle-centric organizations wanting document storage with autonomous operations. | **Oracle**: ~$450B+ market cap / ~$53B+ annual revenue | **$0.0807 per ECPU/hour** (2 ECPU min); Developer shape (4 ECPUs, 20 GB) from **$0.0391/hour**. | **Always Free (never expires)**: Up to 2 instances, 20 GB storage each, ~1 OCPU/shared ECPU, max 30 simultaneous sessions. |
| **[MongoDB Atlas](https://www.mongodb.com/atlas)** | **Unified operational and vector database** on a document model—deploy on any cloud or on-premises. Integrated Vector Search, Atlas Stream Processing, multi-document ACID transactions, and secondary indexing. **Best for**: teams wanting a document database with integrated vector search and analytics—accepting the SSPL licensing landscape for self-hosted Community Server. | **MongoDB, Inc.**: ~$26B–$27B market cap / ~$2.46B–$2.5B annual revenue (FY26) | Flex tier from **~$8/month** ($0.011/hr base, up to ~$30/mo cap, 5 GB storage); Dedicated M10 from **~$56–$58/month** (~$0.08/hr, 10 GB storage). | **Free forever (M0)**: 512 MB storage, shared RAM/vCPU, up to 500 connections, 100 ops/sec, 10 GB/week data transfer (pauses after 30 days of inactivity). |
| **[Couchbase Capella](https://www.couchbase.com/)** | **Fully managed Couchbase** on AWS, GCP, and Azure—JSON, key-value, SQL++, full-text search, vector search, events, and App Services in one copy. Inactive cluster hibernation up to 30 days. **Best for**: teams wanting a managed document database with SQL, vector search, and mobile sync from one engine. | **Couchbase, Inc.**: ~$1.2B–$1.35B market cap / ~$260.5M ARR | Basic tier from **$0.15/hour per node**; Developer Pro from **$0.35/hour per node**; Enterprise from **$0.49/hour per node**. | **Free forever**: 1-node cluster, 8 GB memory/storage footprint, Data/Index/Query/Search + App Services (1 per org; pauses if inactive). |
| **[ArangoDB Oasis](https://arangodb.com/)** | **Managed multi-model database**—document, graph, key-value, and search in one engine. **Best for**: teams needing graph and document capabilities in one database with managed operations. | **ArangoDB**: Private (~$58.6M–$65.9M funding / ~$8M–$15M est. revenue) | Oasis from **$0.20/hour**. | **14-day free trial**: 1 small deployment (4 GB) in a chosen region, no credit card required (deleted after 14 days). |
| **[RavenDB Cloud](https://cloud.ravendb.net/)** | **Managed RavenDB** with auto-scaling Serverless tier (billed on reserved capacity, not per operation; production capped around ~$250/mo) and Azure Premium SSD v2. **Best for**: teams wanting predictable costs with auto-scaling and no per-operation billing. | **Hibernating Rhinos**: Private (bootstrapped, ~$5M–$10M est. revenue) | Development tier (*Dev10*) from **~$13–$14/month** (billed hourly). | **Free forever**: 1 free node per account ($14/mo credit), 2 burstable vCPUs, 0.5 GB RAM, 10 GB disk, 250 IOPS (terminates after 37 days of inactivity). |
| **[Fauna](https://fauna.com/)** | **Adaptive operational database**—document-relational, globally distributed, delivered as a cloud API (service shut down May 30, 2025; core open-sourced). **Best for**: historical reference for globally distributed document-relational APIs. | **Fauna, Inc.**: Private — shut down May 30, 2025 (~$47M+ historical funding) | *(Historical)* Paid tiers started around **$25–$150/month** before usage-based scaling. | *(Historical)* **Free forever**: Up to 5 databases, 1 GB storage, 100K read ops, 50K write ops, and 500K compute ops/month. |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub stars descending)*

- **[PocketBase](https://github.com/pocketbase/pocketbase)** [![GitHub stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers)  
  **Open-source (MIT) Go backend** in a single file with an embedded SQLite-backed document/collection store, real-time subscriptions, built-in auth, and admin dashboard. **Best for**: lightweight, self-hosted apps needing a single-binary backend with a document-like collection API.

- **[SurrealDB](https://github.com/surrealdb/surrealdb)** [![GitHub stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  **Multi-model, cloud-native database** (BSL 1.1) written in Rust—combining document, graph, relational, and vector capabilities with SurrealQL and real-time live queries. **Best for**: modern apps wanting document flexibility alongside graph relations and SQL-like querying.

- **[MongoDB Community Server](https://github.com/mongodb/mongo)** [![GitHub stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers)  
  **Most widely deployed document database**—flexible JSON-like documents, secondary indexes, aggregation pipelines, multi-document ACID transactions, and change streams. **Licensing**: **Server Side Public License (SSPL)**—not OSI-approved; copyleft applies when offering MongoDB as a service to third parties. **Best for**: teams wanting the most mature document database—accepting SSPL licensing and self-managed operations.

- **[RethinkDB](https://github.com/rethinkdb/rethinkdb)** [![GitHub stars](https://img.shields.io/github/stars/rethinkdb/rethinkdb?style=social&color=white)](https://github.com/rethinkdb/rethinkdb/stargazers)  
  **Open-source (Apache 2.0) document database** with **changefeeds**—persistent connections delivering change events as they happen. **Status**: functionally stable, not actively evolving (community maintains bug fixes only). **Best for**: teams maintaining existing RethinkDB deployments; **not recommended for new projects**.

- **[RxDB](https://github.com/pubkey/rxdb)** [![GitHub stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers)  
  **Reactive, offline-first JavaScript database** (Apache 2.0) with MongoDB-style query syntax, real-time replication, and multi-tab/local-first sync. **Best for**: local-first web, mobile, and Electron apps needing reactive queries.

- **[PouchDB](https://github.com/pouchdb/pouchdb)** [![GitHub stars](https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white)](https://github.com/pouchdb/pouchdb/stargazers)  
  **Open-source (Apache 2.0) JavaScript document database** inspired by Apache CouchDB, designed to run in browsers and Node.js with seamless bidirectional sync to CouchDB. **Best for**: offline-first web applications syncing with CouchDB-compatible backends.

- **[FerretDB](https://github.com/FerretDB/FerretDB)** [![GitHub stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers)  
  **Truly open-source (Apache 2.0) MongoDB alternative**—translates MongoDB wire protocol queries into PostgreSQL/DocumentDB. **Best for**: teams wanting MongoDB compatibility under an OSI-approved license backed by PostgreSQL.

- **[Apache CouchDB](https://github.com/apache/couchdb)** [![GitHub stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  **Open-source (Apache 2.0) document database** with a **RESTful HTTP API**, crash-only append-only storage, MVCC, and built-in resumable replication. **Best for**: teams wanting a lightweight, HTTP-native document database with robust replication.

- **[LokiJS](https://github.com/techfort/LokiJS)** [![GitHub stars](https://img.shields.io/github/stars/techfort/LokiJS?style=social&color=white)](https://github.com/techfort/LokiJS/stargazers)  
  **Fast JavaScript in-memory document database** (MIT) for browsers, Node.js, and mobile apps (~1.1M ops/s unique index, dynamic views, persistence adapters). **Best for**: client-side in-memory storage and lightweight embedded document queries.

- **[Couchbase Server](https://github.com/couchbase/couchbase)** [![GitHub stars](https://img.shields.io/github/stars/couchbase/couchbase?style=social&color=white)](https://github.com/couchbase/couchbase/stargazers)  
  **Source-available document database** with JSON, key-value, SQL++, full-text search, vector search, events, and integrated cache in one data copy. **Best for**: teams wanting a multi-model document database with SQL and vector search—with a path to managed Capella when ready.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Submit a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Nosql-Document-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Nosql-Document-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out this repository! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing updates
- 📢 **Sharing** it with your team or community

☕ **Buy me a coffee** or support my open-source work via the **[GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)**.

---

## ⚠️ Disclaimer

This list is for informational purposes only. Pricing, free tier limits, and company valuations change frequently—always verify directly with the vendor.

Let's make document database choices more open, license-aware, and honestly scoped.
