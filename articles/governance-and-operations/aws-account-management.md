---
id: kt:aws-account-management
type: Service
title: AWS Account Management
aliases: [Account Management, AWS Account Management API, Accounts API]
domain: governance-and-operations
summary: >-
  The AWS service and API (namespace `account`) for changing an AWS account's own settings, such as its name,
  primary and alternate contacts, primary email and opt-in Regions, for one account or, through AWS Organizations
  trusted access, for every member account.
verified: 2026-12-02
status: current
broader: [kt:aws-management-and-governance-services]
related: [kt:aws-organizations, kt:multi-account-strategy, kt:aws-control-tower, kt:aws-regions]
relations:
  - {predicate: integratesWith, object: kt:aws-organizations}
  - {predicate: securedBy, object: kt:aws-iam}
  - {predicate: monitoredBy, object: kt:aws-cloudtrail}
  - {predicate: governedBy, object: kt:account-management-quotas}
sources:
  - id: s1
    title: "Welcome - AWS Account Management (API Reference)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/accounts/latest/APIReference/Welcome.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Quotas for AWS Account Management"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/accounts/latest/reference/quotas.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Update the alternate contacts for your AWS account - AWS Account Management"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Enable or disable AWS Regions in your account - AWS Account Management"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Update the account name - AWS Account Management"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-acct-name.html
    type: official-docs
    accessed: 2026-12-02
  - id: s6
    title: "Document history for the Account Management User Guide - AWS Account Management"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/accounts/latest/reference/doc-history.html
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# AWS Account Management

AWS Account Management is the service behind the `account` API namespace. It lets you change settings that belong to an AWS account itself rather than to any resource inside it. By default a call acts on the caller's own account. A principal in an AWS Organizations management account can instead pass a member account's ID and change that account.[^s1] It is the programmatic counterpart of the console's account settings page, and there is no separate service to deploy or pay for.

## What it manages

- **Account name.** `GetAccountInformation` and `PutAccountName` arrived on April 22, 2025. They let IAM principals rename an account, which before then required the root user.[^s6] A rename can take up to four hours to show everywhere. AWS suggests a naming standard of organization, purpose and environment, and warns against putting personal data in names.[^s5]
- **Contacts.** An account has one primary contact and up to three alternate contacts: one billing, one operations and one security.[^s1] Repeating `PutAlternateContact` overwrites the contact of that type. Running `DeleteAlternateContact` twice returns a not-found error.[^s3] On October 1, 2026, AWS added phone-number verification APIs (`SendPhoneNumberVerification`, `VerifyPhoneNumber`), and `GetContactInformation` now returns a verification status.[^s6]
- **Primary (root) email.** `GetPrimaryEmail`, `StartPrimaryEmailUpdate` and `AcceptPrimaryEmailUpdate` were added on June 6, 2024. They change the root user's email address through a start-and-accept flow.[^s6]
- **Opt-in Regions.** Regions launched before March 20, 2019 are on by default and can't be turned off. Regions launched later are opt-in and off until you enable them.[^s4] `EnableRegion`, `DisableRegion`, `GetRegionOptStatus` and `ListRegions` handle this. A Region moves through ENABLING, ENABLED, DISABLING and DISABLED, and EventBridge sends an event at each change.[^s4]

## How it works across an organization

To manage member accounts centrally, two things must be true. The organization must have all features enabled, and trusted access for AWS Account Management must be turned on. Calls can then come from the management account or from a delegated administrator account. Neither can reach an account in a different organization.[^s3] The management account changes its own settings by leaving out the account ID, not by passing its own.[^s4] Access is controlled with IAM actions such as `account:PutAlternateContact`, `account:EnableRegion` and `account:PutAccountName`. The `account:AlternateContactTypes` condition key can limit a principal to certain contact types. That key is multi-valued, so it needs `ForAnyValue` or `ForAllValues`.[^s3][^s5]

## Quotas, pricing and gotchas

- **Price:** enabling or disabling a Region costs nothing. You pay only for the resources you run there.[^s4]
- **Quotas (as of 2026-12, per the Account Management quotas page):** 3 alternate contacts per account; 6 Region-opt requests in progress per account and 50 per organization; at most 3 `StartPrimaryEmailUpdate` requests per target account per 30 seconds. API rates include `PutAccountName` and `EnableRegion` at 1 request/s and `GetAlternateContact` at 10/s with a burst of 15.[^s2] The page notes these quotas are Region-specific unless stated otherwise. It does not say whether this table is adjustable.[^s2] The Regions page gives two different per-organization concurrency figures (50, and 20 elsewhere on the same page), so plan for the lower one.[^s4]
- **Enabling is slow and one-way until it finishes.** Enabling a Region copies IAM data to it. AWS says this usually takes minutes but can take hours. During that time you can't use the Region or cancel the request.[^s4]
- **Disabling doesn't delete anything.** IAM access to the Region is cut off, but your resources stay and keep being billed. Clean up first.[^s4]
- **STS tokens.** Tokens from the global STS endpoint work only in Regions that are enabled or on by default. Regional STS endpoints avoid this.[^s4]

## When to use it

Use the Account Management API in account-vending and landing-zone automation to name accounts consistently, set security and operations contacts so AWS notices reach the right team, and allow only approved opt-in Regions. AWS Organizations creates accounts and draws the boundaries between them. Account Management changes the settings of each account once it exists. For one account, the console's account page does the same job without code.[^s1][^s3]

## Connections

- **AWS Organizations** (`kt:aws-organizations`): the integration that makes central management work, through trusted access and delegated administration.[^s3]
- **AWS Regions** (`kt:aws-regions`): opt-in Regions are switched on and off through this service's Region APIs.[^s4]
- **AWS IAM** (`kt:aws-iam`): `account:` actions and condition keys decide who can change which settings. Renaming an account no longer needs the root user.[^s5]
- **AWS CloudTrail** (`kt:aws-cloudtrail`): records Account Management API calls.[^s1]
- **Multi-account strategy** and **AWS Control Tower**: account-vending pipelines use these APIs to standardize names, contacts and Regions for new accounts.[^s3]
- **Account Management quotas** (`kt:account-management-quotas`): the request-rate and concurrency limits above.[^s2]

## Sources
[^s1]: Amazon Web Services, "Welcome - AWS Account Management (API Reference)". https://docs.aws.amazon.com/accounts/latest/APIReference/Welcome.html (accessed 2026-12-02)
[^s2]: Amazon Web Services, "Quotas for AWS Account Management". https://docs.aws.amazon.com/accounts/latest/reference/quotas.html (accessed 2026-12-02)
[^s3]: Amazon Web Services, "Update the alternate contacts for your AWS account". https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html (accessed 2026-12-02)
[^s4]: Amazon Web Services, "Enable or disable AWS Regions in your account". https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html (accessed 2026-12-02)
[^s5]: Amazon Web Services, "Update the account name". https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-acct-name.html (accessed 2026-12-02)
[^s6]: Amazon Web Services, "Document history for the Account Management User Guide". https://docs.aws.amazon.com/accounts/latest/reference/doc-history.html (accessed 2026-12-02)
