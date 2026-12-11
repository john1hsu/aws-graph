---
id: kt:amazon-ec2
type: Service
title: Amazon EC2
aliases: [Amazon Elastic Compute Cloud, EC2, AWS EC2]
domain: compute
summary: >-
  AWS's core infrastructure-as-a-service offering for launching and managing virtual servers
  (instances) with a chosen instance type, machine image, storage and network configuration,
  billed per second or discounted through commitments and spare-capacity pricing.
verified: 2026-12-11
status: current
broader: [kt:aws-compute-services]
related: [kt:ec2-instance-types, kt:amazon-ec2-auto-scaling, kt:ec2-instance-metadata-service]
relations:
  - {predicate: pricedBy, object: kt:savings-plans}
  - {predicate: pricedBy, object: kt:spot-instances}
  - {predicate: governedBy, object: kt:ec2-instance-quotas}
  - {predicate: scopedTo, object: kt:aws-regions}
  - {predicate: alternativeTo, object: kt:aws-lambda}
  - {predicate: monitoredBy, object: kt:amazon-cloudwatch}
  - {predicate: coveredBy, object: kt:aws-certified-cloud-practitioner}
sources:
  - id: s1
    title: "What is Amazon EC2? - Amazon Elastic Compute Cloud"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Amazon EC2 billing and purchasing options"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Amazon EC2 instance type quotas"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html
    type: official-docs
    accessed: 2026-12-11
  - id: s7
    title: "In-Scope AWS Services - AWS Certified Cloud Practitioner (CLF-C02)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/fr_fr/aws-certification/latest/userguide/clf-02-in-scope-services.html
    type: official-learning
    accessed: 2026-12-11
  - id: s8
    title: "Top announcements of AWS re:Invent 2025"
    publisher: Amazon Web Services (AWS News Blog)
    url: https://aws.amazon.com/blogs/aws/top-announcements-of-aws-reinvent-2025/
    type: official-blog
    accessed: 2026-12-11
  - id: s9
    title: "Introducing Amazon EC2 T9g instances based on Graviton5"
    publisher: Amazon Web Services (What's New)
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-t9g-instances-ga/
    type: official-blog
    accessed: 2026-12-11
  - id: s10
    title: "AWS re:Invent 2026: AI Agents, Infrastructure and Databases among the Highlights"
    publisher: InfoQ
    url: https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/
    type: news
    accessed: 2026-12-11
created: 2026-11-08
---

# Amazon EC2

Amazon Elastic Compute Cloud (EC2) provides on-demand, scalable compute capacity in the AWS Cloud: you launch as many or as few virtual servers as you need, configure their networking and security, attach storage, and scale back down when demand drops.[^s1] It is the foundation many higher-level AWS services build on, and the service most people mean when they talk about "servers in the cloud".

## How it works

An **instance** is a virtual server. You launch it from an **Amazon Machine Image (AMI)**, a template holding the operating system and any preinstalled software, and pick an **instance type**, which fixes its CPU, memory, storage, networking and graphics capacity.[^s1] A **key pair** provides login credentials (AWS keeps the public key, you keep the private key), and **security groups** act as virtual firewalls that allow specific protocols, ports and address ranges in and out.[^s1]

Storage comes in two forms. **Amazon EBS volumes** are persistent network block storage, so an EBS-backed instance can be stopped and started again without losing its root data. **Instance store** volumes are local and temporary: their data is lost when the instance is stopped, hibernated or terminated.[^s1]

Instance type names encode series, generation, options and size; AWS's example `c7gn.2xlarge` breaks down as series `c`, generation `7`, options `gn` and size `2xlarge`.[^s1] Families span general purpose, compute-, memory- and storage-optimized, accelerated computing (GPU and AWS Trainium/Inferentia) and high-performance computing, which is why quotas are grouped by family letter (see below).[^s4]

You can manage EC2 through the console, AWS CLI, CloudFormation, the AWS SDKs, AWS Tools for PowerShell or the Query API.[^s1]

## Quotas, pricing and gotchas

**Purchasing options** (as of 2026-12): On-Demand (pay by the second, no commitment), Savings Plans (a USD-per-hour spend commitment for 1 or 3 years), Reserved Instances (a specific instance type and Region for 1 or 3 years), Spot Instances (spare capacity at a discount for interruption-tolerant work), Dedicated Hosts (for bringing per-socket, per-core or per-VM licenses), Dedicated Instances, and On-Demand Capacity Reservations in a chosen Availability Zone; Capacity Blocks reserve GPU clusters, and a Free Tier covers small trial usage.[^s1][^s2]

**Per-second billing**: On-Demand usage is charged by the second with a 60-second minimum per instance.[^s1] Remember incidental costs such as EBS snapshots; AWS points to the Pricing Calculator, Cost Explorer (up to 13 months of history and a 12-month forecast) and Trusted Advisor for estimating and optimizing.[^s1]

**Quotas** are per Region and measured in vCPUs, not instance counts. As of 2026-12, a new account's default for "Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances" is 5 vCPUs, while DL, F, G and VT, HPC, High Memory, Inf, P, Trn and X families default to 0; Spot quotas follow the same pattern. All are adjustable, and EC2 also raises On-Demand and Spot quotas automatically based on usage.[^s4] A common gotcha is a launch failing for a P or G instance simply because its quota is still 0. Dedicated Host and Capacity Block quotas also default to 0.[^s4]

## When to use it (and when not)

Choose EC2 when you need control over the operating system, long-running processes, specific hardware (GPUs, high memory, local NVMe) or software licensing tied to physical servers.[^s1][^s2] AWS lists Amazon Lightsail for simple websites, and Amazon ECS or EKS for containers, as alternatives; fully serverless options such as AWS Lambda trade that control for AWS-managed infrastructure (Lambda Managed Instances even run functions on EC2 capacity that AWS manages).[^s1][^s8] EC2 is often paired with EC2 Auto Scaling, Elastic Load Balancing, AWS Backup, Systems Manager, CloudWatch, GuardDuty and EC2 Image Builder.[^s1]

## What changed (2025-12)

At re:Invent 2025 AWS announced Graviton5 processors for EC2, Trn3 UltraServers on its 3 nm Trainium3 chip, memory-optimized X8aedz instances, and Lambda Managed Instances, which run Lambda functions on EC2 capacity.[^s8]

## What changed (2026-12)

On 2026-11-20 AWS made burstable **T9g** instances generally available. They run on Graviton5 and the sixth-generation Nitro System, claim up to 45% better price performance than T4g, come in nano to medium sizes, and t9g.micro and t9g.small are Free Tier eligible; launch Regions included US East (N. Virginia, Ohio), US West (N. California, Oregon), Europe (Frankfurt, Spain) and Asia Pacific (Tokyo, Sydney, Singapore, Malaysia), among others.[^s9] At re:Invent 2026 (30 November to 4 December 2026) AWS announced P7-VeraRubin UltraServers, which link 72 NVIDIA Rubin GPUs in one NVLink domain, and P7-Rubin instances; more Graviton5 families (C9gn in preview with up to 600 Gbps networking on Nitro v7 cards, memory-optimized X9g/X9gd and storage-optimized I9g/I9ge); and previews of Intel M9i, AMD C9a and Apple M6 / M5 Pro Mac instances.[^s10]

## Connections

- **Broader: AWS compute services** (`kt:aws-compute-services`); EC2 is listed under Compute among AWS's service categories.[^s7]
- **Related to EC2 instance types** (`kt:ec2-instance-types`), **EC2 Auto Scaling** (`kt:amazon-ec2-auto-scaling`), which keeps the right number of instances running, and the **instance metadata service** (`kt:ec2-instance-metadata-service`).[^s1]
- **Priced by Savings Plans** (`kt:savings-plans`) and **Spot Instances** (`kt:spot-instances`) as alternatives to On-Demand rates.[^s2]
- **Governed by EC2 instance quotas** (`kt:ec2-instance-quotas`), which are **scoped to AWS Regions** (`kt:aws-regions`).[^s4]
- **Alternative to AWS Lambda** (`kt:aws-lambda`) for workloads that need server-level control.[^s1][^s8]
- **Monitored by Amazon CloudWatch** (`kt:amazon-cloudwatch`), which tracks instances and EBS volumes.[^s1]
- **Covered by the AWS Certified Cloud Practitioner** exam (`kt:aws-certified-cloud-practitioner`), whose CLF-C02 in-scope list includes Amazon EC2 under Compute.[^s7]

## Sources
[^s1]: Amazon Web Services, "What is Amazon EC2?". https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html (accessed 2026-12-11)
[^s2]: Amazon Web Services, "Amazon EC2 billing and purchasing options". https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html (accessed 2026-12-11)
[^s4]: Amazon Web Services, "Amazon EC2 instance type quotas". https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html (accessed 2026-12-11)
[^s7]: Amazon Web Services, "In-Scope AWS Services - AWS Certified Cloud Practitioner (CLF-C02)". https://docs.aws.amazon.com/fr_fr/aws-certification/latest/userguide/clf-02-in-scope-services.html (accessed 2026-12-11)
[^s8]: Amazon Web Services, AWS News Blog, "Top announcements of AWS re:Invent 2025". https://aws.amazon.com/blogs/aws/top-announcements-of-aws-reinvent-2025/ (accessed 2026-12-11)
[^s9]: Amazon Web Services, "Introducing Amazon EC2 T9g instances based on Graviton5", What's New with AWS. https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-t9g-instances-ga/ (accessed 2026-12-11)
[^s10]: InfoQ, "AWS re:Invent 2026: AI Agents, Infrastructure and Databases among the Highlights". https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/ (accessed 2026-12-11)
