# Awesome-Nosql-Document-Database

# Top NoSQL Document Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Document Stores, Managed Cloud Databases & Self-Hosted Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **NoSQL Document Databases**. These tools store semi-structured data as JSON-like documents—flexible schemas, nested objects, and query languages that map naturally to application objects—trading relational joins for horizontal scale and developer agility.

**Examples** include MongoDB Atlas, Couchbase Capella, Google Cloud Firestore, Azure Cosmos DB, Amazon DocumentDB, Oracle Autonomous JSON Database, Fauna, RavenDB Cloud, ArangoDB Oasis, CouchDB, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine layer**, though licensing and architecture vary significantly. **MongoDB Community Server** is the most widely deployed document database, but it uses the **SSPL**—a source-available license that is **not OSI-approved** and imposes copyleft conditions on companies offering MongoDB as a service . **CouchDB** is **Apache 2.0** with a crash-only, append-only design and built-in replication . **Couchbase Server** is source-available with a free tier and managed Capella offering . **RethinkDB** is **Apache 2.0** but **functionally stable, not actively evolving**—the company shut down in 2016 . The gap versus SaaS is **managed operations and global distribution**—Cosmos DB offers five consistency levels and 99.999% availability SLA with multi-region writes , while self-hosted engines require you to operate replication, sharding, and backups yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas](https://www.mongodb.com/atlas)**  
  **Unified operational and vector database** on a document model—deploy on any cloud or on-premises . **Vector Search** integrates operational and vector data in one platform for semantic search, recommendation engines, and RAG . **Atlas Stream Processing** unifies event-driven applications with MongoDB aggregation pipelines . **Search** combines database, search engine, and sync mechanisms for **30–50% faster** results . **Transactions**: multi-document ACID with secondary indexing, joins, and millisecond response times at scale . **Best for**: teams wanting a document database with integrated vector search and analytics—accepting the SSPL licensing landscape for self-hosted Community Server.

- **[Couchbase Capella](https://www.couchbase.com/)**  
  **Fully managed Couchbase on AWS, Google Cloud, and Azure**—same engine as Couchbase Server: JSON, key-value, SQL, full-text search, vector search, events, and integrated cache in one data copy . **Code, SDK, and skills move in both directions**—choosing managed today doesn't prevent running it yourself tomorrow . **Pricing**: pay-per-node-per-hour, independent service scaling, and **inactive cluster hibernation** up to 30 days at a lower rate . **Free tier**: a real operational cluster—single node, 8 GB memory, SQL, key-value, vector, full-text search, and App Services for mobile sync—no credit card required . **Security**: TLS 1.2+ mandatory, AES-256 at rest with FIPS 140-2 validated HSM keys, private networking, and audited compliance . **Best for**: teams wanting a managed document database with SQL, vector search, and mobile sync from one engine—with a genuine free tier.

- **[Google Cloud Firestore](https://cloud.google.com/firestore)**  
  **Serverless document database** with flexible NoSQL hierarchical data in collections and subcollections . **Pricing**: per-document operations—**$0.03 per 100K reads** ($0.30/M), **$0.09 per 100K writes** ($0.90/M), **$0.01 per 100K deletes** ($0.10/M) . **Free tier**: **50K reads, 20K writes, 20K deletes per day** . **Real-time listeners** billed as standard document reads; **index entry reads** for complex operations like aggregations or vector search . **Best for**: mobile and web developers wanting serverless document storage with real-time sync and offline support.

- **[Azure Cosmos DB](https://azure.microsoft.com/en-us/products/cosmos-db/)**  
  **Fully managed NoSQL database** with **global distribution**—add Azure regions and data replicates automatically . **Five consistency levels**: Strong, Bounded Staleness, Session, Consistent Prefix, Eventual—Session is most common . **99.999% availability SLA** with multi-region writes; **<10ms** read/write at P99, **<4ms** read and **<5ms** write at P50 . **Throughput**: Request Units (RU/s)—one RU ≈ 1 KB item read by ID and partition key . **Modes**: Dedicated, Shared (up to 25 containers), Serverless (intermittent traffic, single region), Autoscale . **Best for**: globally distributed applications needing configurable consistency and low-latency reads/writes across regions.

- **[Amazon DocumentDB](https://aws.amazon.com/documentdb/)**  
  **Managed document database** compatible with MongoDB workloads. **Best for**: AWS-native teams wanting a managed document store without operating MongoDB themselves.

- **[Oracle Autonomous JSON Database](https://www.oracle.com/)**  
  **Autonomous document database** for JSON-centric application development. **Best for**: Oracle-centric organizations wanting document storage with autonomous operations.

- **[Fauna](https://fauna.com/)**  
  **Adaptive operational database**—document-relational, globally distributed, delivered as a cloud API . **Data recorded by at least three data nodes** for strong consistency and reliability . **Usage-based pricing**—pay for data stored and transactions performed, scaling up or down without over-provisioning . **Best for**: teams wanting a globally distributed document-relational database with usage-based pricing.

- **[RavenDB Cloud](https://cloud.ravendb.net/)**  
  **Managed RavenDB** with a **new Serverless tier** that auto-scales CPU within a range you define—**not billed per read, write, or operation**, only for reserved capacity within the range . **Hard compute cap**: production tier capped at two cores and 4 GB RAM—max charge **around $250/month** . **Azure Premium SSD v2** support decouples IOPS/throughput from disk size . **Best for**: teams wanting predictable costs with auto-scaling and no per-operation billing—suited for prototypes and variable-traffic workloads.

- **[ArangoDB Oasis](https://arangodb.com/)**  
  **Managed multi-model database**—document, graph, key-value, and search in one engine . **Pricing**: **Oasis from $0.20/hour**—fully managed, auto-scaling, all cloud providers, 24/7 support . **Free trial available**; no permanent free plan . **Best for**: teams needing graph and document capabilities in one database with managed operations.

## Open-Source GitHub Projects

- **[MongoDB Community Server](https://github.com/mongodb/mongo)**  
  **Most widely deployed document database**—flexible JSON-like documents, secondary indexes, aggregation pipelines, multi-document ACID transactions, and change streams . **Licensing**: **Server Side Public License (SSPL)**—based on GPL v3 with a new Section 13. **Not OSI-approved** . **Copyleft condition applies only when offering MongoDB as a service to third parties**—other SaaS applications using MongoDB as a database are unaffected . **Best for**: teams wanting the most mature document database—accepting SSPL licensing and self-managed operations.

- **[CouchDB](https://github.com/apache/couchdb)**  
  **Open-source (Apache 2.0) document database** with a **RESTful HTTP API** for reading and updating documents . **Crash-only design**: append-only file layout with atomic commits—no overwriting committed data, always consistent after crash . **MVCC**: readers never locked out, each client sees a consistent snapshot . **Replication**: built-in, resumable, incremental—documents and design documents replicate, so application designs move too . **Views**: dynamic aggregation and reporting, virtual and separate from data . **Trade-off**: lacks ACID transactions, optimization, and support barriers compared to MongoDB and Couchbase . **Best for**: teams wanting a lightweight, HTTP-native document database with robust replication—accepting weaker transactional guarantees.

- **[Couchbase Server](https://github.com/couchbase/couchbase)**  
  **Source-available document database** with JSON, key-value, SQL, full-text search, vector search, events, and integrated cache in one data copy . **Managed Capella runs the same engine**—code, SDK, and skills move in both directions . **Best for**: teams wanting a multi-model document database with SQL and vector search—with a path to managed Capella when ready.

- **[RethinkDB](https://github.com/rethinkdb/rethinkdb)**  
  **Open-source (Apache 2.0) document database** with **changefeeds**—persistent connections delivering change events as they happen . **Status**: **functionally stable, not actively evolving**—company shut down October 2016; community maintains bug fixes only . **ReQL** is specific to RethinkDB and not portable . **Operational cost**: sharding, replication factor, and topology configured manually—no managed hosting or official support . **Best for**: teams maintaining existing RethinkDB deployments; **not recommended for new projects** due to no commercial backer, no managed hosting, and no active feature roadmap .

### Additional Strong Open-Source Options

- **LokiJS** — JavaScript **in-memory document database** (MIT) for browsers, Node.js, NativeScript, and hybrid mobile apps . **Performance**: unique index **1.1M ops/s**, binary index **500K ops/s** . **Features**: dynamic views, persistence adapters, Changes API, joins . **Best for**: client-side in-memory storage and offline-syncing mobile/web apps .
- **RxDB** — **Reactive, offline-first JavaScript database** with MongoDB-style query syntax and sync capabilities. **Best for**: local-first applications needing reactive queries and replication.

**Frameworks for building custom systems**: For a **mature document database with the broadest feature set**, **MongoDB Community Server** provides aggregation pipelines, ACID transactions, and change streams—accepting SSPL licensing . For **HTTP-native replication and crash-only durability**, **CouchDB** offers RESTful access and built-in replication under Apache 2.0 . For **SQL + vector search + mobile sync from one engine**, **Couchbase** provides a path from self-hosted to managed Capella . For **client-side in-memory storage**, **LokiJS** delivers high-performance JavaScript document storage . **No open-source project matches Cosmos DB's five consistency levels and 99.999% SLA** or **MongoDB Atlas's integrated vector search and stream processing** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Licensing is the hidden differentiator**: **MongoDB Community Server is SSPL**—based on GPL v3 but **not OSI-approved** . The copyleft condition applies only when offering MongoDB as a service to third parties—other SaaS applications using MongoDB as a database are unaffected . **CouchDB and RethinkDB are Apache 2.0** . Verify license compatibility before embedding any engine in a distribution model.
- **RethinkDB is not for new projects**: The company shut down October 2016; the project is **functionally stable, not actively evolving**—community maintains bug fixes only . No commercial backer, no managed hosting, no active feature roadmap, and ReQL is not portable . Teams already running MongoDB had little reason to migrate just for changefeeds, especially as MongoDB added change streams .
- **Transactional guarantees vary significantly**: MongoDB and Couchbase support multi-document ACID transactions . **CouchDB lacks ACID transactions** and shows higher query times (6 ms vs. MongoDB's 1.5 ms and Couchbase's 2.6 ms in an IEEE study) .
- **Managed pricing models differ**: Firestore bills per document operation with a daily free tier (50K reads/20K writes) . Cosmos DB bills in Request Units (RU/s) with five consistency levels and 99.999% SLA . RavenDB Cloud's Serverless tier bills for reserved capacity, not per operation—max ~$250/month . Couchbase Capella offers a genuine free operational cluster (single node, 8 GB) .

---

**Made for application developers, database architects, and platform teams evaluating NoSQL document database infrastructure.**  
Let's make document database choices more open, license-aware, and honestly scoped.
