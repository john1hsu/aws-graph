---
id: kt:aws-cloudtrail-lake
type: Feature
title: AWS CloudTrail Lake
aliases: [CloudTrail Lake]
domain: security
summary: >-
  A managed audit data lake inside AWS CloudTrail that stores CloudTrail events, AWS Config
  configuration items, Audit Manager evidence and external activity logs in immutable, columnar
  event data stores queried with Trino-based SQL; closed to new customers since May 31, 2026, with
  Amazon CloudWatch as AWS's recommended migration target.
verified: 2026-12-06
status: closed-to-new-customers
broader: [kt:aws-cloudtrail]
related: [kt:aws-config, kt:aws-audit-manager]
relations:
  - {predicate: partOf, object: kt:aws-cloudtrail}
  - {predicate: replacedBy, object: kt:amazon-cloudwatch}
  - {predicate: alternativeTo, object: kt:amazon-security-lake}
  - {predicate: queriedWith, object: kt:amazon-athena}
  - {predicate: integratesWith, object: kt:aws-lake-formation}
  - {predicate: securedBy, object: kt:aws-kms}
  - {predicate: configuredVia, object: kt:aws-organizations}
sources:
  - id: s1
    title: "Working with AWS CloudTrail Lake"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "CloudTrail Lake concepts and terminology"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-concepts.html
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "CloudTrail Lake availability change"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---

# AWS CloudTrail Lake

AWS CloudTrail Lake is a capability of AWS CloudTrail that lets you keep activity logs in a managed data lake and run SQL queries over them. Instead of leaving events as row-based JSON files, Lake converts them to Apache ORC, a columnar format tuned for fast retrieval, and groups them into *event data stores*: immutable collections of events chosen by advanced event selectors.[^s1] Since May 31, 2026, Lake has been closed to new customers; existing customers can keep using it, but it now receives only critical bug fixes and security updates.[^s3]

## How it works

Each event data store holds one event category, because each category has its own schema. A store can contain CloudTrail management, data or network activity events, CloudTrail Insights events, AWS Config configuration items, AWS Audit Manager evidence, or events from outside AWS.[^s1] For CloudTrail events, advanced event selectors filter what is ingested; the concepts guide points out that AWS KMS actions such as Encrypt, Decrypt and GenerateDataKey can make up more than 99 percent of events, so excluding them is a common cost lever. For Config items, Audit Manager evidence and external events, the selector only picks the event type.[^s2]

External sources arrive through *integrations*: a channel attached to an event data store that logs `ActivityAuditLog` events, fed by partner solutions or by your own code calling the `PutAuditEvents` API. Without a resource policy on the channel, only the channel owner can send events to it.[^s2] You can also copy events that existing trails already delivered into a new or existing store as a point-in-time snapshot.[^s1]

Queries use SQL based on Trino; Lake accepts any valid Trino SELECT statement and function, and JOINs can span several event data stores. You can write queries in the editor, start from saved or sample queries, or have the query generator draft one from a natural-language prompt. Results stay viewable for up to seven days and can be saved to Amazon S3.[^s1] Lake also provides 14 managed dashboards, custom dashboards of up to 10 widgets with manual or scheduled refresh, and a Highlights dashboard that refreshes every six hours and covers the last 24 hours.[^s1][^s2]

## Retention, pricing model and gotchas

The pricing option is chosen when you create a store and fixes its ingestion and storage cost plus its default and maximum retention. Storage up to the default retention period is included in ingestion pricing, and storage after that is pay-as-you-go. The one-year extendable option allows up to 3,653 days (about 10 years) of retention, and the seven-year option allows up to 2,557 days (about 7 years). Queries are billed by data scanned.[^s1][^s2] Per-GB rates were not re-checked in this article; the AWS CloudTrail node records the pricing page's figures.

Gotchas:

- Events are removed once their `eventTime` is older than the retention period.[^s2]
- Termination protection is on by default, so you must turn it off before you can delete a store.[^s2]
- Everything is encrypted by default. If you choose your own AWS KMS key, KMS charges apply and the key cannot be removed or changed later.[^s1]
- Delivery typically averages about five minutes after an API call, but that is not guaranteed.[^s1]
- Since the closure, account-level stores won't ingest accounts added to your organization later. Organization event data stores still pick up new member accounts and Regions.[^s3]

## When to use it (and when not)

If you already use Lake, it still works for SQL investigations across accounts and Regions, for joining CloudTrail activity with Config items, and for keeping years of audit history.[^s1][^s3] New customers can no longer sign up. AWS recommends moving Lake data to Amazon CloudWatch, which it describes as offering Lake's current capabilities at a comparable price, along with more data sources, data transformation, alarms and metrics. You lose some things in the move: nested SQL isn't supported, CloudTrail event selectors are limited to data events, and cross-Region collection has to be enabled in each Region.[^s3] Migration runs as an asynchronous import task, from the console's **Export to CloudWatch** action or the CloudWatch Logs `create-import-task` API. Data from before 2023 is not migrated and must stay in Lake or be moved to S3. AWS suggests a pilot first, for example a 24-hour window, to check the schema, cost and Logs Insights queries.[^s3]

## Connections

CloudTrail Lake is part of **AWS CloudTrail**, which stays fully supported, along with its trails, Insights and aggregated events.[^s3] **Amazon CloudWatch** is AWS's recommended migration path.[^s3] **Amazon Security Lake** is an alternative for long-term security data in your own S3 buckets. Lake query federation shows event data store metadata in the AWS Glue Data Catalog, registers the federated resources with **AWS Lake Formation**, and lets **Amazon Athena** query the data directly.[^s1][^s2] **AWS Config** configuration items and **AWS Audit Manager** evidence can be stored alongside CloudTrail events. Customer-managed **AWS KMS** keys secure the stores, and **AWS Organizations** enables organization event data stores that span member accounts.[^s1][^s3]

## Sources
[^s1]: Amazon Web Services, "Working with AWS CloudTrail Lake". https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html (accessed 2026-12-06)
[^s2]: Amazon Web Services, "CloudTrail Lake concepts and terminology". https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-concepts.html (accessed 2026-12-06)
[^s3]: Amazon Web Services, "CloudTrail Lake availability change". https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html (accessed 2026-12-06)
