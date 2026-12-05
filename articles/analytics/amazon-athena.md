---
id: kt:amazon-athena
type: Service
title: Amazon Athena
aliases: [Athena, AWS Athena, Athena for SQL]
domain: analytics
summary: >-
  AWS's serverless, interactive query service that runs standard SQL (on a Trino-based engine) and
  Apache Spark directly against data in Amazon S3 and other sources, billed per terabyte scanned or
  by reserved DPU capacity.
verified: 2026-12-05
status: current
broader: [kt:data-lake-on-aws]
related: [kt:aws-lake-formation, kt:aws-lambda]
relations:
  - {predicate: dependsOn, object: kt:amazon-s3}
  - {predicate: integratesWith, object: kt:aws-glue}
  - {predicate: alternativeTo, object: kt:amazon-redshift}
  - {predicate: alternativeTo, object: kt:amazon-emr}
sources:
  - id: s1
    title: "Amazon Athena FAQs"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/athena/faqs/
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Amazon Athena Pricing"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/athena/pricing/
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Service Quotas - Amazon Athena"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/athena/latest/ug/service-limits.html
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Amazon Athena endpoints and quotas (AWS General Reference)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/general/latest/gr/athena.html
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Configure per-query and per-workgroup data usage controls - Amazon Athena"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html
    type: official-docs
    accessed: 2026-12-05
  - id: s6
    title: "Top 10 performance tuning tips for Amazon Athena"
    publisher: Amazon Web Services (AWS Big Data Blog)
    url: https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena
    type: official-blog
    accessed: 2026-12-05
  - id: s7
    title: "Amazon Athena powered by DuckDB, now available in preview"
    publisher: Amazon Web Services (What's New with AWS)
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/
    type: official-blog
    accessed: 2026-12-05
  - id: s8
    title: "Amazon Athena introduces system tables for observability, auditing, and usage analytics"
    publisher: Amazon Web Services (What's New with AWS)
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/athena-system-tables/
    type: official-blog
    accessed: 2026-12-05
created: 2026-11-08
---

# Amazon Athena

Amazon Athena is a serverless query service for analysing data where it already lives, chiefly in Amazon S3, without loading it or managing a cluster. You define tables over files in S3, write SQL, and Athena scans the files in parallel; it also offers managed Apache Spark for notebook-style analytics.[^s1]

## How it works

Athena for SQL engine version 3 is built on Trino (version 2 was built on Presto); Apache Hive is used only for DDL.[^s1] Table and schema metadata live in the AWS Glue Data Catalog wherever Glue is available (an internal catalog is used elsewhere), so other services can share the same tables.[^s1]

Athena reads delimited text (CSV, TSV), JSON, Avro and the columnar formats Parquet and ORC, including data compressed with Snappy, Zlib, LZO or GZIP. It can also query open table formats such as Apache Iceberg and Apache Hudi, with fine-grained access control applied through AWS Lake Formation.[^s1] For data outside S3, **Athena Federated Query** uses connectors that run as AWS Lambda functions and translate between Athena and the source; AWS cites 30 built-in connectors plus an SDK for writing your own.[^s1]

Workgroups separate users, teams or applications. A workgroup can enforce a single **per-query data scanned limit** (anywhere from 10 MB to 7 EB) that cancels any query exceeding it, and any number of **per-workgroup** hourly or daily thresholds that raise an alarm and send an Amazon SNS notification without cancelling queries.[^s5]

## Quotas, pricing and gotchas

Pricing (as of 2026-12; the pricing page names no Region, so check yours):[^s2]

- **SQL, per-query billing:** $5 per TB scanned, available only with engine version 3; DDL statements are free. S3 charges are separate. Failed queries are free; cancelled queries are billed for data scanned.[^s2]
- **Federated queries:** billed per TB scanned, rounded up to the nearest megabyte with a 10 MB minimum per query, plus standard Lambda charges for the connector.[^s2]
- **Capacity Reservations:** $0.30 per DPU-hour for dedicated capacity instead of per-scan billing, with a 1-minute minimum and capacity added in 4-DPU increments.[^s2]
- **Apache Spark:** $0.35 per DPU-hour for worker and driver DPUs; one DPU is 4 vCPUs and 16 GB of memory.[^s2]
- **DuckDB engine (preview):** billed per millisecond with a 100 ms minimum; the pricing page's examples use $0.35 per DPU-hour.[^s2]

Default quotas (as of 2026-12): active DML queries (running plus queued) default to 200 in us-east-1; 150 in us-east-2, us-west-2, ap-northeast-1, eu-central-1 and eu-west-1; 100 in ap-northeast-2, ap-south-1, ap-southeast-1, ap-southeast-2 and eu-west-2; and 20 in every other Region; active DDL queries default to 20 per Region. Both are adjustable. The DML timeout defaults to 30 minutes and is adjustable; the DDL timeout is 600 minutes and is not adjustable.[^s4] The DML timeout can be raised to at most 240 minutes; query strings are capped at 262,144 bytes; an account can have 1,000 workgroups per Region; and quotas are shared across workgroups, with excess queries returning `TooManyRequestsException`.[^s3] Athena can query Glue tables with up to 10 million partitions but reads no more than 1 million partitions in a single scan.[^s3]

Gotchas: cost tracks bytes scanned, so file layout matters most. Partition on columns you filter by, convert to compressed Parquet or ORC so queries read only the columns they reference, and aim for splits of around 128 MB, since many small files slow planning and can trigger S3 request throttling.[^s6] Cancelled or failed queries can leave partial result files in S3 that Athena does not delete, so put a lifecycle rule on the results bucket.[^s5]

## What changed (2026-11 to 2026-12)

On 2026-11-09 Athena added **system tables**: service-managed, read-only Iceberg tables on Amazon S3 Tables (for example `query_executions`) that record usage across workgroups within minutes, for auditing and cost allocation.[^s8] At re:Invent 2026 (announced 2026-12-01) AWS previewed an Athena engine powered by DuckDB. AWS claims it is up to 2x faster and up to 50% cheaper than engine version 3 on large datasets, and it adds an Arrow streaming API, an ADBC driver and Iceberg v3 support; you opt in per workgroup. The preview covers US East (N. Virginia), US East (Ohio), US West (Oregon), Europe (Ireland) and Asia Pacific (Tokyo).[^s7][^s2]

## When to use it (and when not)

AWS positions Athena for serverless, interactive SQL over data in S3 with no infrastructure to manage. Amazon Redshift fits enterprise reporting and BI with heavy, complex SQL, joins and subqueries over a data warehouse, while Amazon EMR fits custom, large-scale processing frameworks where you want full control of the cluster.[^s1] In practice Athena suits ad-hoc log analysis (CloudTrail, VPC Flow Logs, ALB logs) and data-lake exploration; steady, high-concurrency BI usually justifies a warehouse or Capacity Reservations instead of per-scan billing.[^s1][^s2]

## Connections

- **Depends on Amazon S3** (`kt:amazon-s3`): S3 is Athena's primary storage and also where query results are written, billed at S3 rates.[^s2][^s3]
- **Integrates with AWS Glue** (`kt:aws-glue`): the Glue Data Catalog holds Athena's table metadata and its quotas bound databases, tables and partitions.[^s1][^s3]
- **Alternative to Amazon Redshift and Amazon EMR** (`kt:amazon-redshift`, `kt:amazon-emr`): the AWS FAQ contrasts the three by workload.[^s1]
- **Related to AWS Lambda** (`kt:aws-lambda`), which runs federated-query connectors, and **AWS Lake Formation** (`kt:aws-lake-formation`), which governs fine-grained access to the Iceberg, Hudi and Hive tables Athena queries.[^s1]
- **Broader: data lake on AWS** (`kt:data-lake-on-aws`): Athena is the serverless SQL layer over an S3-based lake.[^s1]

## Sources
[^s1]: Amazon Web Services, "Amazon Athena FAQs". https://aws.amazon.com/athena/faqs/ (accessed 2026-12-05)
[^s2]: Amazon Web Services, "Amazon Athena Pricing". https://aws.amazon.com/athena/pricing/ (accessed 2026-12-05)
[^s3]: Amazon Web Services, "Service Quotas - Amazon Athena". https://docs.aws.amazon.com/athena/latest/ug/service-limits.html (accessed 2026-12-05)
[^s4]: Amazon Web Services, "Amazon Athena endpoints and quotas". https://docs.aws.amazon.com/general/latest/gr/athena.html (accessed 2026-12-05)
[^s5]: Amazon Web Services, "Configure per-query and per-workgroup data usage controls". https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html (accessed 2026-12-05)
[^s6]: Amazon Web Services, AWS Big Data Blog, "Top 10 performance tuning tips for Amazon Athena" (updated 2024). https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena (accessed 2026-12-05)
[^s7]: Amazon Web Services, What's New, "Amazon Athena powered by DuckDB, now available in preview" (2026-12-01). https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/ (accessed 2026-12-05)
[^s8]: Amazon Web Services, What's New, "Amazon Athena introduces system tables for observability, auditing, and usage analytics" (2026-11-09). https://aws.amazon.com/about-aws/whats-new/2026/11/athena-system-tables/ (accessed 2026-12-05)
