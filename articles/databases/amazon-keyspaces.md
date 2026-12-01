---
id: kt:amazon-keyspaces
type: Service
title: Amazon Keyspaces (for Apache Cassandra)
aliases: [Amazon Keyspaces, Keyspaces, Amazon Managed Apache Cassandra Service, Amazon MCS]
domain: databases
summary: >-
  AWS's serverless, Apache Cassandra-compatible wide-column database, which runs CQL workloads with
  existing Cassandra drivers, replicates every write three times across Availability Zones, and bills
  by on-demand or provisioned read/write capacity plus storage.
verified: 2026-12-01
status: current
broader: [kt:purpose-built-databases]
related: [kt:amazon-dynamodb, kt:dynamodb-global-tables, kt:aws-govcloud-us]
relations:
  - {predicate: alternativeTo, object: kt:amazon-dynamodb}
  - {predicate: governedBy, object: kt:keyspaces-quotas}
  - {predicate: pricedBy, object: kt:database-savings-plans}
  - {predicate: scopedTo, object: kt:aws-regions}
  - {predicate: monitoredBy, object: kt:amazon-cloudwatch}
  - {predicate: configuredVia, object: kt:service-quotas}
sources:
  - id: s1
    title: "Amazon Keyspaces for Apache Cassandra FAQs"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/keyspaces/faqs/
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Quotas for Amazon Keyspaces (for Apache Cassandra)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/keyspaces/latest/devguide/quotas.html
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Configure on-demand capacity mode"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/keyspaces/latest/devguide/ReadWriteCapacityMode.OnDemand.html
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "How multi-Region replication works in Amazon Keyspaces"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/keyspaces/latest/devguide/multiRegion-replication_how-it-works.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Amazon Keyspaces (for Apache Cassandra) pricing"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/keyspaces/pricing/
    type: official-docs
    accessed: 2026-12-01
  - id: s6
    title: "Amazon Keyspaces (for Apache Cassandra) in AWS GovCloud (US)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-keyspaces.html
    type: official-docs
    accessed: 2026-12-01
  - id: s7
    title: "Amazon Keyspaces (for Apache Cassandra) reduces prices by up to 75%"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-keyspaces-apache-cassandra-reduces-prices-75-percent
    type: official-blog
    accessed: 2026-12-01
created: 2026-12-01
---

# Amazon Keyspaces (for Apache Cassandra)

Amazon Keyspaces is AWS's managed, Apache Cassandra-compatible database. Applications talk to it in the Cassandra Query Language (CQL) through the same Apache 2.0-licensed drivers and tools they use with self-managed Cassandra, while AWS runs a modified Cassandra engine behind the endpoint.[^s1] It is serverless: there are no nodes or clusters to size, patch or repair, tables grow and shrink automatically, and operators no longer tune compaction strategies, tombstone handling or garbage collection.[^s1] AWS describes reads and writes as consistent single-digit-millisecond operations at virtually any scale, with no stated cap on table size or row count.[^s1]

## How it works

Data is organized the Cassandra way, into keyspaces that hold tables with a partition key and optional clustering columns. Every write is stored three times across multiple Availability Zones in the Region.[^s1] Writes always use `LOCAL_QUORUM` consistency; reads can use `LOCAL_QUORUM` or the cheaper `LOCAL_ONE`.[^s3]

Each table runs in one of two capacity modes. **On-demand** bills per request in read request units (one RRU covers a `LOCAL_QUORUM` read, or two `LOCAL_ONE` reads, of a row up to 4 KB) and write request units (one WRU per write of up to 1 KB); lightweight transactions carry no surcharge.[^s3] A new on-demand table starts with a notional previous peak of 2,000 WRUs and 6,000 RRUs, so it can serve double that immediately; after that it absorbs up to twice its last peak at once, and AWS advises spreading larger jumps over at least 30 minutes to avoid throughput errors.[^s3] **Provisioned** mode reserves read and write capacity units of the same sizes and can be driven by Application Auto Scaling.[^s2][^s5]

**Multi-Region replication** turns a keyspace into active-active copies in Regions you choose. Each Region reads and writes locally, replication lag is typically under one second, and conflicts are settled by last-writer-wins using client-side timestamps, which are forced on for multi-Region tables.[^s4] A Region removed from a multi-Region keyspace gets a 24-hour grace period and cannot be added back afterwards; point-in-time recovery must be enabled on every replica, and an `ALTER TABLE` change to it applies only to the local Region.[^s4] Point-in-time recovery keeps 35 days of history at per-second granularity.[^s5]

## Quotas, pricing and gotchas

Default quotas (as of 2026-12, commercial Regions) include 256 keyspaces and 256 tables per Region, 40,000 RRU/RCU and 40,000 WRU/WCU per second per table, and 80,000 RCU and 80,000 WCU of provisioned throughput per account per Region; all of these are adjustable in Service Quotas.[^s2] Data-model limits are not marked adjustable: rows up to 1 MB (excluding static data), partition keys up to 2,048 bytes, combined clustering keys up to 850 bytes, 350 KB of table schema, and 3,000 CQL queries per second on each client TCP connection, so high-throughput clients need many connections.[^s2] Provisioned capacity can be lowered at most 27 times per day.[^s2]

Pricing combines capacity (RRU/WRU or RCU/WCU), storage billed on actual table size, PITR storage and restores, TTL deletes (one per KB of row deleted or updated), and stream reads; multi-Region writes are billed in every replica Region, but replication traffic between Regions carries no data-transfer charge.[^s5] New payer accounts get three months of a free tier of 30 million on-demand WRUs, 30 million RRUs and 1 GB of storage per month.[^s5] Per-unit rates vary by Region; the pricing page did not render them this run, so none are quoted here. In November 2024 AWS cut on-demand prices by up to 56% single-Region and 65% multi-Region, cut TTL deletes by 75%, and made on-demand the recommended default.[^s7] Keyspaces is eligible for Database Savings Plans.[^s1]

## When to use it (and when not)

Keyspaces fits teams with existing Cassandra data models, CQL code and drivers who want to stop operating clusters, or new wide-column workloads that need predictable low latency without capacity planning.[^s1] Workloads not tied to Cassandra or CQL can also be weighed against DynamoDB, AWS's native key-value and document service. Designs that need rows larger than 1 MB, more than 3,000 queries per second on a single connection, or wide schemas beyond the column and schema-size limits should be reworked or tested before migrating.[^s2]

In AWS GovCloud (US-West) and (US-East), Keyspaces is available but without multi-Region replication or CloudFormation support, and per-table throughput defaults drop to 10,000 units per second.[^s6]

## Connections

Keyspaces is one of AWS's **purpose-built databases** and a wide-column **alternative to Amazon DynamoDB**, with multi-Region replication that parallels **DynamoDB global tables**.[^s1][^s4] Tables live in **AWS Regions**, its limits are captured in **Keyspaces quotas** and raised through **Service Quotas**, and replication latency is tracked in **Amazon CloudWatch**.[^s2][^s4] Its availability in **AWS GovCloud (US)** comes with the differences above, and committed spend can be covered by **Database Savings Plans**.[^s6][^s1]

## Sources
[^s1]: Amazon Web Services, "Amazon Keyspaces for Apache Cassandra FAQs". https://aws.amazon.com/keyspaces/faqs/ (accessed 2026-12-01)
[^s2]: Amazon Web Services, "Quotas for Amazon Keyspaces (for Apache Cassandra)". https://docs.aws.amazon.com/keyspaces/latest/devguide/quotas.html (accessed 2026-12-01)
[^s3]: Amazon Web Services, "Configure on-demand capacity mode". https://docs.aws.amazon.com/keyspaces/latest/devguide/ReadWriteCapacityMode.OnDemand.html (accessed 2026-12-01)
[^s4]: Amazon Web Services, "How multi-Region replication works in Amazon Keyspaces". https://docs.aws.amazon.com/keyspaces/latest/devguide/multiRegion-replication_how-it-works.html (accessed 2026-12-01)
[^s5]: Amazon Web Services, "Amazon Keyspaces (for Apache Cassandra) pricing". https://aws.amazon.com/keyspaces/pricing/ (accessed 2026-12-01)
[^s6]: Amazon Web Services, "Amazon Keyspaces (for Apache Cassandra) in AWS GovCloud (US)". https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-keyspaces.html (accessed 2026-12-01)
[^s7]: Amazon Web Services, "Amazon Keyspaces (for Apache Cassandra) reduces prices by up to 75%". https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-keyspaces-apache-cassandra-reduces-prices-75-percent (accessed 2026-12-01)
