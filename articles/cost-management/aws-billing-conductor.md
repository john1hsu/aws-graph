---
id: kt:aws-billing-conductor
type: Service
title: AWS Billing Conductor
aliases: [Billing Conductor, ABC, AWS ABC]
domain: cost-management
summary: >-
  An AWS cost management service that produces pro forma billing data for groups of accounts, using
  custom pricing plans, pricing rules and custom line items for showback and chargeback, without
  changing the amounts AWS actually bills the payer or management account.
verified: 2026-11-29
status: current
broader: [kt:aws-cost-management-services, kt:aws-billing-and-cost-management]
related: [kt:aws-cost-and-usage-report, kt:aws-cost-explorer, kt:aws-billing-transfer, kt:savings-plans, kt:reserved-instances]
relations:
  - {predicate: dependsOn, object: kt:aws-organizations}
  - {predicate: integratesWith, object: kt:aws-billing-transfer}
  - {predicate: integratesWith, object: kt:aws-cost-explorer}
  - {predicate: integratesWith, object: kt:aws-cost-and-usage-report}
  - {predicate: securedBy, object: kt:aws-iam}
sources:
  - id: s1
    title: "What is pro forma billing data? - AWS Billing Conductor"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/billingconductor/latest/userguide/understanding-proforma.html
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Concepts and best practice for AWS Billing Conductor - AWS Billing Conductor"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/billingconductor/latest/userguide/best-practices.html
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "AWS Billing Conductor Pricing"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/aws-cost-management/aws-billing-conductor/pricing/
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "AWS Billing Conductor FAQs"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "AWS Billing Conductor now supports custom rates and usage tier pricing configurations"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/about-aws/whats-new/2026/09/AWS-Billing-Conductor-custom-rates-usage-tier/
    type: official-blog
    accessed: 2026-11-29
  - id: s6
    title: "AWS Billing Conductor launches Passthrough Pricing Plan for Billing Transfer users"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/about-aws/whats-new/2026/04/aws-billing-conductor-launches-passthrough/
    type: official-blog
    accessed: 2026-11-29
  - id: s7
    title: "AWS announces enhanced custom line item controls for AWS Billing Conductor"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/about-aws/whats-new/2025/12/enhanced-custom-line-item-controls-aws-billing-conductor/
    type: official-blog
    accessed: 2026-11-29
  - id: s8
    title: "AWS launches Cost Explorer historical data retention for accounts in billing groups"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/about-aws/whats-new/2026/06/aws-cost-explorer/
    type: official-blog
    accessed: 2026-11-29
created: 2026-11-29
---

# AWS Billing Conductor

AWS Billing Conductor (often abbreviated ABC) lets the payer or management account of an organization present an *alternate* version of its billing data to groups of accounts. That alternate view, called pro forma data, is the output of pricing plans, pricing rules and custom line items, and it exists for showback and chargeback; it does not alter the standard AWS bill or reflect the charges AWS actually invoices.[^s1] AWS describes the two views as separate domains: a "pro forma domain" and the normal "billable domain".[^s1]

## How it works

The unit of configuration is the **billing group**: a set of accounts that share a common end customer, with one primary account that sees the group's costs. An account can belong to only one billing group in a billing period.[^s4] Each group has a **pricing plan**, a collection of **pricing rules** that mark public on-demand rates up or down. Rules can be scoped globally, to a billing entity such as AWS Marketplace, to a service, or to a SKU (usage type and operation within a service).[^s4] Since 2026-09-15, SKU-scoped rules can also set an exact custom rate and custom usage tiers instead of a percentage off on-demand.[^s5] **Custom line items** add one-time or recurring fees or credits, flat or percentage, which appear under "AWS Billing Conductor" in the cost and usage report; margin is the charged amount minus the real AWS cost.[^s4] Since 2025-12-17 a custom line item can be scoped to one service or a selected set of services and shown itemized or consolidated under a chosen service.[^s7]

Pro forma bills appear on the Bills page, in Cost and Usage Reports and in Cost Explorer; member accounts see them through the integrated services, and for standalone groups the primary account sees data for every account in its group.[^s1] Since 2026-06-15, accounts in billing groups also keep their historical Cost Explorer data at original billable rates.[^s8] Billing data refreshes at least daily; current-month custom line items show within 24 hours and prior-period ones can take up to 48 hours.[^s2]

With **Billing Transfer**, a billing group can instead cover a whole external organization. AWS added an AWS-managed Passthrough Pricing Plan on 2026-04-27 that shows those accounts data matching the AWS invoice value, for partners and customers who do not need to protect discounts.[^s6]

## Pricing, gotchas and limits

As of 2026-11, AWS's pricing page says standalone use pays standard per-account pricing, but does not state the rate on the page itself. For Billing Transfer, AWS-managed pricing plans are free and customer-managed plans cost USD 50 per AWS Organization per month, charged from 2026-06-01 after a free period; new adopters after that date get two months free from first use of customer-managed plans.[^s3] Deleting billing groups stops future charges.[^s4]

Pro forma math differs from the real bill in ways that surprise people. In a standalone group, Reserved Instances and Savings Plans apply only if an account in the group bought them, benefiting the purchasing account first, and payer-level sharing preferences are ignored; volume tiers and Free Tier are computed only on the group's usage. Credits, support charges, private discounts, tax and refunds are left out, margins can go negative, and pro forma totals cannot be reconciled from the standard bill.[^s1] Moving an account between groups mid-month recomputes both groups for the whole period, and if the primary account leaves, the group is marked for deletion the next month.[^s2] Only users with access to the payer or management account can configure it, and they also need permission to list the organization's accounts.[^s2] The newer features are offered in commercial Regions except the two China Regions.[^s5][^s7]

## When to use it (and when not)

Use Billing Conductor when you resell AWS or run internal chargeback and need each customer or business unit to see a bill with your rates, fees and credits rather than your negotiated AWS price.[^s4] For simply attributing actual cost, cost allocation tags and Cost Explorer are enough; Billing Conductor is about re-pricing, not tagging.[^s1]

## Connections

The node sits under `kt:aws-cost-management-services` and `kt:aws-billing-and-cost-management`, whose console hosts its pro forma Bills view.[^s1] It `dependsOn` `kt:aws-organizations` because billing groups are drawn from the payer's member accounts, and it is `securedBy` `kt:aws-iam` access to that account.[^s2] It `integratesWith` `kt:aws-cost-explorer` and `kt:aws-cost-and-usage-report`, which display pro forma data, and with `kt:aws-billing-transfer`, which uses organization-wide billing groups.[^s1][^s6] It is related to `kt:savings-plans` and `kt:reserved-instances` because their discounts are recalculated inside each group.[^s1]

## Sources
[^s1]: Amazon Web Services, "What is pro forma billing data? - AWS Billing Conductor". https://docs.aws.amazon.com/billingconductor/latest/userguide/understanding-proforma.html (accessed 2026-11-29)
[^s2]: Amazon Web Services, "Concepts and best practice for AWS Billing Conductor - AWS Billing Conductor". https://docs.aws.amazon.com/billingconductor/latest/userguide/best-practices.html (accessed 2026-11-29)
[^s3]: Amazon Web Services, "AWS Billing Conductor Pricing". https://aws.amazon.com/aws-cost-management/aws-billing-conductor/pricing/ (accessed 2026-11-29)
[^s4]: Amazon Web Services, "AWS Billing Conductor FAQs". https://aws.amazon.com/aws-cost-management/aws-billing-conductor/faqs/ (accessed 2026-11-29)
[^s5]: Amazon Web Services, "AWS Billing Conductor now supports custom rates and usage tier pricing configurations". https://aws.amazon.com/about-aws/whats-new/2026/09/AWS-Billing-Conductor-custom-rates-usage-tier/ (accessed 2026-11-29)
[^s6]: Amazon Web Services, "AWS Billing Conductor launches Passthrough Pricing Plan for Billing Transfer users". https://aws.amazon.com/about-aws/whats-new/2026/04/aws-billing-conductor-launches-passthrough/ (accessed 2026-11-29)
[^s7]: Amazon Web Services, "AWS announces enhanced custom line item controls for AWS Billing Conductor". https://aws.amazon.com/about-aws/whats-new/2025/12/enhanced-custom-line-item-controls-aws-billing-conductor/ (accessed 2026-11-29)
[^s8]: Amazon Web Services, "AWS launches Cost Explorer historical data retention for accounts in billing groups". https://aws.amazon.com/about-aws/whats-new/2026/06/aws-cost-explorer/ (accessed 2026-11-29)
