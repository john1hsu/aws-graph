---
id: kt:aws-region-selection
type: Concept
title: AWS Region selection
aliases: [choosing an AWS Region, selecting an AWS Region, Region selection]
domain: global-infrastructure
summary: >-
  The decision of which AWS Region (or Regions) should host a workload, made by weighing compliance and
  data residency first, then latency to users, Regional price differences, service and feature
  availability, and, in the Well-Architected sustainability guidance, the carbon intensity of the local grid.
verified: 2026-12-03
status: concept
broader: [kt:aws-regions, kt:sustainability-pillar, kt:cost-optimization-pillar]
related: [kt:multi-region-architecture, kt:aws-pricing-calculator, kt:amazon-cloudfront]
relations:
  - {predicate: governedBy, object: kt:data-residency-on-aws}
  - {predicate: integratesWith, object: kt:aws-capabilities-by-region}
sources:
  - id: s1
    title: "What to Consider when Selecting a Region for your Workloads"
    publisher: Amazon Web Services (AWS Architecture Blog)
    url: https://aws.amazon.com/blogs/architecture/what-to-consider-when-selecting-a-region-for-your-workloads
    type: official-blog
    accessed: 2026-12-03
  - id: s2
    title: "SUS01-BP01 Choose Region based on both business requirements and sustainability goals - AWS Well-Architected Framework"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sus_sus_region_a2.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "COST07-BP02 Choose Regions based on cost - AWS Well-Architected Framework"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost_pricing_model_region_cost.html
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Introducing AWS Capabilities by Region for easier Regional planning and faster global deployments"
    publisher: Amazon Web Services (AWS News Blog)
    url: https://aws.amazon.com/blogs/aws/introducing-aws-capabilities-by-region-for-easier-regional-planning-and-faster-global-deployments
    type: official-blog
    accessed: 2026-12-03
  - id: s5
    title: "AWS announces a new Regional planning tool in Builder Center"
    publisher: Amazon Web Services (What's New with AWS)
    url: https://aws.amazon.com/about-aws/whats-new/2025/11/aws-regional-planning-tool-builder-center
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# AWS Region selection

Every AWS workload lives in one or more Regions, and picking them is usually the first architectural
decision of a deployment. AWS's Architecture Blog calls choosing the optimal Region "an important first
step when deploying new workloads", because the choice shapes compliance, cost, performance and which
services you can use.[^s1] The Well-Architected Framework treats the same decision in two places: the
Sustainability Pillar (SUS01-BP01) and the Cost Optimization Pillar (COST07-BP02), both rated medium risk
if no practice is in place.[^s2][^s3]

## How it works: the criteria, in order

AWS guidance converges on a short list of criteria and a rough order for applying them.[^s1][^s2]

1. **Compliance and data residency.** If regulation binds where data may be stored or processed, the
   compliant Regions are the only candidates; this criterion overrides the rest.[^s1] Both
   Well-Architected practices name data sovereignty as a hard constraint on the shortlist.[^s2][^s3]
2. **Latency.** Running close to end users cuts network latency because traffic crosses fewer
   exchange points. Measure latency from real user locations to each candidate rather than assuming.[^s1][^s2]
3. **Cost.** Prices differ by Region because local costs of land, fiber, electricity and taxes differ.
   COST07-BP02 says to reprice the workload in other Regions, starting with the highest-cost services
   and usage types, and to move only if the forecast saving outweighs the cost of migrating.[^s3]
4. **Service and feature availability.** New services and features reach Regions gradually, and larger
   Regions usually get them first, so a smaller Region may lack something you need.[^s1]
5. **Sustainability.** SUS01-BP01 adds choosing Regions near Amazon renewable energy projects or with a
   grid of lower published carbon intensity, and tracking the result with the Greenhouse Gas Protocol's
   market-based and location-based methods.[^s2]

The blog suggests capturing the shortlist in a comparison matrix (compliant or not, measured latency,
relative cost, services present) and then deciding whether the workload needs more than one Region.[^s1]

## Tools

Cost per Region is estimated with the AWS Pricing Calculator.[^s1][^s2] For availability, AWS launched
**AWS Capabilities by Region** in AWS Builder Center on 6 November 2025.[^s4][^s5] It compares
Regions side by side for services and features, API operations, CloudFormation resource types and EC2
instance types, with a filter for features common to every selected Region.[^s4] Each item is shown as
Available, Planning, Not Expanding, or with a target quarter, so the tool also exposes directional
roadmap information.[^s4][^s5] The same Regional data was added to the AWS Knowledge MCP Server so AI
assistants and CI/CD checks can query it programmatically; AWS says that server is free and needs no
AWS account, subject to rate limits.[^s4]

## Gotchas

- **Do not default to your own location.** SUS01-BP01 lists choosing a Region by where your team sits,
  and consolidating every workload into one geography, as anti-patterns.[^s2]
- **Data transfer changes the maths.** COST07-BP02 makes analysing required data transfer its own step:
  keep data close to customers and resources, and prefer cheaper Regions where data flows are small.[^s3]
- **Latency-insensitive work can move.** Batch workloads such as HPC, analytics and machine learning
  training are not tied to users, so the lowest-cost compliant Region is often right for them.[^s1]
- **Multi-Region is a permission question too.** Spread across Regions only where privacy, security and
  business obligations allow it.[^s3]
- **Larger Regions have more Spot capacity**, which matters for Spot-heavy fleets.[^s1]

## When to choose one Region vs several

A single Region is simplest when users are concentrated and one Region meets every constraint. Split
the workload when constraints pull apart: the blog's example keeps a customer-facing serverless app in
Bahrain near its users while running analytics in Ireland for lower cost and broader features.[^s1]
For globally spread users, COST07-BP02 recommends multiple locations, and a CDN at edge locations can
cut latency without adding Regions.[^s3][^s1]

## Connections

Region selection refines the **AWS Regions** node into a decision procedure, and it is a named best
practice in both the **Sustainability Pillar** and the **Cost Optimization Pillar**.[^s2][^s3] It is
**governed by data residency** requirements, which come first in every AWS version of the
checklist.[^s1][^s2] **AWS Capabilities by Region** supplies the availability data, the **AWS Pricing
Calculator** the cost comparison, and **Amazon CloudFront** is the blog's lever for lowering latency
when the chosen Region is far from users.[^s1][^s4] When the answer is more than one Region, the design
continues as **multi-Region architecture**, for example routing reads to the nearest Region with Route
53 latency-based routing and sending writes to a primary that can fail over.[^s1]

## Sources
[^s1]: Amazon Web Services (AWS Architecture Blog), "What to Consider when Selecting a Region for your Workloads" (2021). https://aws.amazon.com/blogs/architecture/what-to-consider-when-selecting-a-region-for-your-workloads (accessed 2026-12-03)
[^s2]: Amazon Web Services, "SUS01-BP01 Choose Region based on both business requirements and sustainability goals - AWS Well-Architected Framework". https://docs.aws.amazon.com/wellarchitected/latest/framework/sus_sus_region_a2.html (accessed 2026-12-03)
[^s3]: Amazon Web Services, "COST07-BP02 Choose Regions based on cost - AWS Well-Architected Framework". https://docs.aws.amazon.com/wellarchitected/latest/framework/cost_pricing_model_region_cost.html (accessed 2026-12-03)
[^s4]: Amazon Web Services (AWS News Blog), "Introducing AWS Capabilities by Region for easier Regional planning and faster global deployments" (2025-11-06). https://aws.amazon.com/blogs/aws/introducing-aws-capabilities-by-region-for-easier-regional-planning-and-faster-global-deployments (accessed 2026-12-03)
[^s5]: Amazon Web Services (What's New with AWS), "AWS announces a new Regional planning tool in Builder Center" (2025-11-06). https://aws.amazon.com/about-aws/whats-new/2025/11/aws-regional-planning-tool-builder-center (accessed 2026-12-03)
