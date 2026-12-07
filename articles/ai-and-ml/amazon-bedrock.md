---
id: kt:amazon-bedrock
type: Service
title: Amazon Bedrock
aliases: [Bedrock, AWS Bedrock]
domain: ai-and-ml
summary: >-
  AWS's fully managed, serverless service for building generative AI applications and agents on
  foundation models from Amazon and third-party providers through a single API, with built-in
  retrieval, guardrails, customization and tiered per-token pricing.
verified: 2026-12-07
status: current
broader: [kt:generative-ai-on-aws]
related: [kt:amazon-bedrock-knowledge-bases, kt:amazon-bedrock-guardrails]
relations:
  - {predicate: alternativeTo, object: kt:amazon-sagemaker-ai}
  - {predicate: governedBy, object: kt:service-control-policies}
  - {predicate: monitoredBy, object: kt:aws-cloudtrail}
  - {predicate: coveredBy, object: kt:aws-certified-ai-practitioner}
sources:
  - id: s1
    title: "Amazon Bedrock FAQs"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/bedrock/faqs/
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Amazon Bedrock or Amazon SageMaker AI? - AWS Decision Guides"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/decision-guides/latest/bedrock-or-sagemaker/bedrock-or-sagemaker.html
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Amazon Bedrock Pricing"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/bedrock/pricing/
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Global cross-Region inference - Amazon Bedrock"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Amazon Bedrock - Generative AI inference architecture and best practices on AWS (AWS Prescriptive Guidance)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-inference-architecture-and-best-practices-on-aws/amazon-bedrock.html
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "In-Scope AWS Services - AWS Certified AI Practitioner (AIF-C01)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-in-scope-services.html
    type: official-learning
    accessed: 2026-12-07
  - id: s7
    title: "AWS builds for more ambitious agents"
    publisher: Amazon Web Services (AWS News Blog)
    url: https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
    type: official-blog
    accessed: 2026-12-07
  - id: s8
    title: "Amazon Bedrock On-Demand Tiers"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/bedrock/service-tiers/
    type: official-docs
    accessed: 2026-12-07
created: 2026-11-08
---

# Amazon Bedrock

Amazon Bedrock is AWS's fully managed, serverless service for building generative AI applications: there is no infrastructure to manage.[^s1] It exposes foundation models (FMs) from Amazon (including the Nova and Titan families) and from third-party providers such as AI21 Labs, Anthropic, Cohere, DeepSeek, Luma AI, Meta, Mistral AI, OpenAI, Stability AI, TwelveLabs and Writer behind one API, so an application can switch models with small code changes.[^s1] Around the models it adds managed building blocks for retrieval-augmented generation (RAG), safety guardrails, data automation, model customization and agents, several of which are priced separately from inference.[^s2]

## How it works

Applications call Bedrock through the AWS SDKs, the REST API or OpenAI-compatible endpoints, authenticated with IAM like any other AWS API.[^s2][^s5] Requests can reach the service privately over AWS PrivateLink/VPC endpoints, are logged in AWS CloudTrail, and remain subject to KMS keys, service control policies and AWS Config.[^s1][^s5] AWS states that customer content is not used to improve the base models and is not shared with model providers, and that content is encrypted and stored at rest in the Region where you use Bedrock, optionally with your own keys.[^s1]

Customization options include fine-tuning on labeled data, continued pre-training on unlabeled data for Amazon Titan models, and Custom Model Import for supported open architectures (such as Llama, Mistral and Flan); customized models are invoked through the same API.[^s1] Knowledge Bases provide managed RAG over sources such as Amazon S3, returning citations with retrieved content.[^s1] Bedrock Agents remain available to existing users, but AWS recommends Amazon Bedrock AgentCore for richer agent functionality.[^s1]

### Cross-Region inference

Instead of a model ID, you can invoke an *inference profile* that lets Bedrock route each request to another Region. Geographic profiles keep processing within a geography; Global profiles can route to any supported commercial Region and save about 10% on input and output token prices compared with geographic profiles, with pricing based on the source Region.[^s4] CloudWatch and CloudTrail keep recording in the source Region.[^s4] A Region-restricting SCP must allow `aws:RequestedRegion` = `unspecified` for Global profiles, and because Global requests may be processed in any supported commercial Region, they are not a fit for strict data-residency requirements.[^s4] The pricing page shows the gap in practice: for Kimi K3.1 Pro, Global cross-Region inference listed $4.00/$20.00 per million input/output tokens versus $4.40/$22.00 for the US profile (as of 2026-12).[^s3]

## Quotas, pricing and gotchas

On-demand pricing is per input and output token.[^s2] As of 2026-12, on-demand use has service tiers chosen per request: **Standard** (default), **Flex** at a 50% discount to Standard (processed after Standard traffic when demand is high), **Priority** at a 75% premium with up to 25% better output-tokens-per-second latency, and **Reserved** capacity for 1 or 3 months at a fixed monthly price per 1,000 tokens-per-minute.[^s3][^s8] Batch inference is offered for select models at 50% below on-demand pricing, and Provisioned Throughput for some providers is billed hourly with no-commitment, 1-month or 6-month terms.[^s3] As a dated example, Mistral Large 3 Standard on-demand was listed at $0.50 per million input tokens and $1.50 per million output tokens in US East (N. Virginia), US East (Ohio) and US West (Oregon) (as of 2026-12); prices vary by model, Region and profile type.[^s3]

Gotchas worth knowing:

- Priority, Standard and Flex share a single per-model on-demand quota; omitting the tier resolves to Standard; and Reserved traffic that exceeds its reservation overflows to Standard, so watch the `ResolvedServiceTier` CloudWatch dimension.[^s5] Reserved capacity has minimums of 100,000 input and 10,000 output tokens per minute.[^s5]
- Tier support, prompt caching, structured output and other features vary by model and API, so validate before moving production traffic.[^s5]

## What changed (2026-12)

At re:Invent 2026 AWS announced Amazon Ergo, a generally available open-weight model offered on Bedrock (its faster Turbo mode is in limited preview); smart routing, which picks a model per request within supported Anthropic or OpenAI model families and can run in shadow mode first; and Amazon Bedrock Gateway, in limited preview, for identity-based access and per-user or per-group budgets.[^s7] The FAQ also lists Amazon Bedrock Managed Agents, powered by OpenAI, in preview.[^s1] Separately, cache-read pricing for Claude Sonnet 5.5 was cut by 50% from October 7, 2026.[^s3]

## When to use it (and when not)

AWS's decision guide positions Bedrock for teams that want a fully managed, serverless way to build AI applications and agents on pre-trained models with prompt engineering and RAG, without deep ML expertise, and for proprietary models such as Claude that are not in SageMaker JumpStart.[^s2] Amazon SageMaker AI fits when you need full control over training workflows, frameworks, infrastructure and deployment, reinforcement-learning-based customization, HyperPod clusters, or predictive and classical ML.[^s2] The two are complementary: a common path starts with Bedrock prompting and RAG, moves to SageMaker AI customization when prompting is not enough, then serves the result on SageMaker endpoints or imports it into Bedrock.[^s2]

## Connections

Bedrock sits under the broader **generative AI on AWS** landscape. **Amazon Bedrock Knowledge Bases** and **Amazon Bedrock Guardrails** are its main built-in capabilities for grounding and safety.[^s1][^s2] **Amazon SageMaker AI** is its principal alternative for deeper model control.[^s2] Access is constrained by **service control policies**, especially with cross-Region inference, and calls are audited by **AWS CloudTrail**.[^s4][^s5] Bedrock is listed among the in-scope machine-learning services for the **AWS Certified AI Practitioner** (AIF-C01) exam.[^s6]

## Sources
[^s1]: Amazon Web Services, "Amazon Bedrock FAQs". https://aws.amazon.com/bedrock/faqs/ (accessed 2026-12-07)
[^s2]: Amazon Web Services, "Amazon Bedrock or Amazon SageMaker AI? - AWS Decision Guides". https://docs.aws.amazon.com/decision-guides/latest/bedrock-or-sagemaker/bedrock-or-sagemaker.html (accessed 2026-12-07)
[^s3]: Amazon Web Services, "Amazon Bedrock Pricing". https://aws.amazon.com/bedrock/pricing/ (accessed 2026-12-07)
[^s4]: Amazon Web Services, "Global cross-Region inference - Amazon Bedrock". https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html (accessed 2026-12-07)
[^s5]: Amazon Web Services, "Amazon Bedrock - Generative AI inference architecture and best practices on AWS". https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-inference-architecture-and-best-practices-on-aws/amazon-bedrock.html (accessed 2026-12-07)
[^s6]: Amazon Web Services, "In-Scope AWS Services - AWS Certified AI Practitioner". https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-in-scope-services.html (accessed 2026-12-07)
[^s7]: Amazon Web Services, "AWS builds for more ambitious agents" (AWS News Blog, 2026-12-01). https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (accessed 2026-12-07)
[^s8]: Amazon Web Services, "Amazon Bedrock On-Demand Tiers". https://aws.amazon.com/bedrock/service-tiers/ (accessed 2026-12-07)
