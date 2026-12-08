---
id: kt:aws-sign-in
type: Service
title: AWS Sign-In
aliases: [AWS sign-in, signin.aws, AWS login, aws login]
domain: identity-and-access
summary: >-
  The AWS service that authenticates people into AWS, routing each user type (root user, IAM user,
  IAM Identity Center user, federated identity or AWS Builder ID) to its own sign-in path, and since
  November 2025 also issuing short-lived CLI and SDK credentials from console sign-in through `aws login`.
verified: 2026-12-08
status: current
broader: [kt:aws-iam]
related: [kt:iam-users]
relations:
  - {predicate: hasPart, object: kt:aws-builder-id}
  - {predicate: integratesWith, object: kt:iam-identity-center}
  - {predicate: enables, object: kt:aws-cli}
  - {predicate: monitoredBy, object: kt:aws-cloudtrail}
  - {predicate: governedBy, object: kt:service-control-policies}
sources:
  - id: s1
    title: "Determine your user type - AWS Sign-In"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/signin/latest/userguide/user-types-list.html
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Sign in through the AWS Command Line Interface - AWS Sign-In"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "AWS enables developers to use console credentials for AWS CLI and SDK authentication"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/about-aws/whats-new/2025/11/console-credentials-aws-cli-sdk-authentication
    type: official-blog
    accessed: 2026-12-08
  - id: s4
    title: "Simplified developer access to AWS with 'aws login'"
    publisher: AWS Security Blog
    url: https://aws.amazon.com/blogs/security/simplified-developer-access-to-aws-with-aws-login
    type: official-blog
    accessed: 2026-12-08
created: 2026-12-08
---

# AWS Sign-In

AWS Sign-In is the front door to AWS: the service and user guide that explain how a person proves who they are before reaching an AWS account or an AWS tool. Its central idea is that there is no single sign-in page. Where you sign in depends on what *type* of user you are, and AWS documents seven types: the root user, IAM users, IAM Identity Center users, federated identities, AWS Builder ID, and two roles (project owner and project team member) used only in the "new AWS experience," which accept Google, GitHub, Apple or Amazon logins.[^s1]

## How it works: one user type, one path

- **Root user.** The identity created with the account; it signs in to the AWS Management Console with the account's email address and password and has unrestricted access.[^s1]
- **IAM user.** Signs in to the console with a user name and password defined in the account by an administrator.[^s1]
- **IAM Identity Center user.** Signs in through an organization-specific AWS access portal URL, supplied by an administrator or an invitation email, and cannot use the ordinary console sign-in URL.[^s1]
- **Federated identity.** Authenticates at an external identity provider (Login with Amazon, Google, Facebook or any OpenID Connect provider) and receives temporary credentials mapped to an IAM role, without using either the console or the access portal.[^s1]
- **AWS Builder ID.** A personal profile that signs in to a specific AWS tool or service and works even without an AWS account.[^s1]

AWS notes that root, IAM user and federated sign-in in this guide are supported for accounts opened with the advanced sign-up path, which matters for newcomers who start in the simplified new experience.[^s1]

## Command-line sign-in with `aws login`

Historically, console sign-in and programmatic access were separate worlds: console users who needed the CLI created long-term access keys. On 19 November 2025 AWS launched login for local development, which lets developers use their console credentials to obtain temporary credentials for the AWS CLI, AWS Tools for PowerShell and the AWS SDKs.[^s3] Running `aws login` (AWS CLI 2.32.0 or later) opens a browser, completes sign-in, and hands the CLI a session; `aws login --remote` covers servers without a browser, and `aws logout` ends the session.[^s2] Under the hood it uses the OAuth 2.0 authorization code flow with PKCE.[^s4]

This path is for root users, IAM users and IAM-federated users; IAM Identity Center users keep using `aws configure sso` and `aws sso login`.[^s2]

## Quotas, limits and gotchas

- **Session length.** The CLI session lasts up to 12 hours.[^s2] The tools rotate the underlying credentials automatically every 15 minutes, and the session is capped by the principal's configured session duration, after which the user must log in again.[^s4]
- **Permissions.** IAM principals need the `SignInLocalDevelopmentAccess` managed policy (or a custom policy granting `signin:AuthorizeOAuth2Access` and `signin:CreateOAuth2Token`); a root user needs none.[^s2][^s4]
- **Availability and cost (as of 2026-12).** AWS's announcement says the feature works in all commercial Regions;[^s3] the Security Blog post adds that China and GovCloud (US) are excluded and that there is no additional charge.[^s4] Public-sector teams should not assume it is available in GovCloud.

## When to use it (and when not)

For individual developers who already sign in to the console as IAM users or through IAM federation, `aws login` removes the need to mint long-lived access keys, a common source of leaked credentials.[^s4] Organizations that run workforce identity through IAM Identity Center should keep using its access portal and `aws sso login`, which is the path designed for those users.[^s2] Teams that want to forbid the new flow can deny the two `signin:` OAuth actions with service control policies, and centralized root access management blocks root logins (and therefore root `aws login`) in member accounts whose root credentials have been removed.[^s4]

## Connections

AWS Sign-In sits under **AWS IAM**, whose users, roles and federation it authenticates, and it is the parent of **AWS Builder ID**, the account-independent profile type.[^s1] It integrates with **IAM Identity Center**, whose users sign in via the access portal rather than the console URL.[^s1] It enables the **AWS CLI** to run on console-derived temporary credentials.[^s2] Sign-in OAuth activity is recorded in **AWS CloudTrail** as `AuthorizeOAuth2Access` and `CreateOAuth2Token` events from `signin.amazonaws.com`, and the flow can be switched off with **service control policies**.[^s4]

## Sources
[^s1]: Amazon Web Services, "Determine your user type - AWS Sign-In". https://docs.aws.amazon.com/signin/latest/userguide/user-types-list.html (accessed 2026-12-08)
[^s2]: Amazon Web Services, "Sign in through the AWS Command Line Interface - AWS Sign-In". https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html (accessed 2026-12-08)
[^s3]: Amazon Web Services, "AWS enables developers to use console credentials for AWS CLI and SDK authentication" (What's New, 2025-11-19). https://aws.amazon.com/about-aws/whats-new/2025/11/console-credentials-aws-cli-sdk-authentication (accessed 2026-12-08)
[^s4]: AWS Security Blog, "Simplified developer access to AWS with 'aws login'" (2025-11-19). https://aws.amazon.com/blogs/security/simplified-developer-access-to-aws-with-aws-login (accessed 2026-12-08)
