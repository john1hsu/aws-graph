---
id: kt:bsi-c5
type: ComplianceProgram
title: BSI C5
aliases: [C5, Cloud Computing Compliance Criteria Catalogue, BSI C5 on AWS, AWS C5 attestation, C5:2020, C5:2026, Kriterienkatalog C5]
domain: public-sector-and-compliance
summary: >-
  The German Federal Office for Information Security (BSI) criteria catalogue that sets minimum security
  requirements for cloud services; AWS holds an annual C5 Type 2 attestation from independent auditors,
  covering named European Regions and a listed set of services, which customers download from AWS Artifact.
verified: 2026-12-10
status: current
broader: [kt:aws-compliance-programs]
related: [kt:aws-european-sovereign-cloud, kt:data-residency-on-aws, kt:aws-artifact, kt:aws-regions]
relations:
  - {predicate: governedBy, object: kt:shared-responsibility-model}
  - {predicate: configuredVia, object: kt:aws-artifact}
  - {predicate: scopedTo, object: kt:aws-regions}
sources:
  - id: s1
    title: "Cloud Computing Compliance Criteria Catalogue (C5)"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/compliance/bsi-c5/
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "AWS Services in Scope by Compliance Program: C5"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/compliance/services-in-scope/C5/
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "AWS achieves 2025 C5 Type 2 attestation report with 183 services in scope"
    publisher: Amazon Web Services (AWS Security Blog)
    url: https://aws.amazon.com/blogs/security/aws-achieves-2025-c5-type-2-attestation-report-with-183-services-in-scope
    type: official-blog
    accessed: 2026-12-10
  - id: s4
    title: "Cloud Computing Compliance Criteria Catalogue (C5)"
    publisher: Federal Office for Information Security (BSI)
    url: https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5.html
    type: government
    accessed: 2026-12-10
  - id: s5
    title: "C5:2020"
    publisher: Federal Office for Information Security (BSI)
    url: https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/C5_AktuelleVersion/C5_AktuelleVersion.html
    type: government
    accessed: 2026-12-10
  - id: s6
    title: "Minimum requirements for security of cloud services"
    publisher: KPMG Germany
    url: https://kpmg.com/de/en/insights/digital-transformation/cloud-transformation/minimum-requirements-for-security-of-cloud-services.html
    type: partner
    accessed: 2026-12-10
created: 2026-12-10
---

# BSI C5

C5, the Cloud Computing Compliance Criteria Catalogue, is published by Germany's Federal Office for Information Security (BSI) and sets minimum requirements for secure cloud computing.[^s4] It addresses three audiences at once: cloud providers, the auditors who examine them, and the customers who rely on the result.[^s4] BSI first released it in 2016 and reports that more than a hundred attestations have been issued against it.[^s4][^s1] C5 is not a certificate that BSI grants: an independent auditor examines the provider and writes a report, and BSI neither picks the auditors nor reviews their reports.[^s4]

## How it works

The catalogue has **basic criteria**, the minimum a provider must meet, and optional **additional criteria** for higher protection needs.[^s4][^s6] An auditor tests the provider's controls against them. Depending on the engagement, the report covers whether controls were suitably designed at a point in time, or also whether they operated over a past period.[^s4] AWS's report is the second kind, a Type 2 attestation, and covers both basic and additional criteria.[^s3]

BSI places duties on customers too. They should obtain the provider's report, analyse it against their own needs, and repeat that every year.[^s4] AWS notes that for German federal authorities a C5 attestation is a basic requirement when procuring cloud services.[^s1]

## AWS's attestation and scope

AWS's 2025 attestation cycle covered the period from 1 October 2024 to 30 September 2025, was performed by independent third-party auditors, and was announced on 23 January 2026.[^s3] It listed 183 services in scope, adding Amazon Verified Permissions, AWS B2B Data Interchange, AWS Resource Explorer, AWS Security Incident Response and AWS Transform in that cycle.[^s3] The Regions covered were Europe (Frankfurt, Ireland, London, Milan, Paris, Stockholm, Spain, Zurich) and Asia Pacific (Singapore).[^s3][^s1] AWS's C5 page also lists edge locations in many European countries within the report.[^s1]

The per-service list lives on the AWS Services in Scope page, where a tick means the service is reflected in current reports (as of 2026-12, the table showed "Last updated: January 13, 2026").[^s2] The report itself is downloaded from **AWS Artifact**.[^s1][^s3] The AWS European Sovereign Cloud has its own, separate C5 report, which attests to the suitability of control design.[^s1]

## Versions and gotchas

The version most reports use is C5:2020, completed in January 2020 after a 2019 revision.[^s5] BSI has since published C5:2026 and recommends it for test periods ending on or after 1 June 2027; earlier adoption is allowed.[^s5][^s6] According to KPMG, an auditor of C5, the new catalogue grows from 121 to 168 criteria, splits criteria into sub-criteria modelled on the EU cloud certification scheme (EUCS), expands key management from 2 to 14 controls, and adds operations controls for patching, confidential computing and container management.[^s6] Expect AWS's reports to move to the new catalogue around that deadline, and recheck which version a given report uses.

Common mistakes: assuming every AWS service or Region is covered (check the in-scope list and the Region list for the report period); treating the attestation as covering your workload (it covers AWS's controls, and BSI expects the customer to evaluate the report); and forgetting that the report is point-in-period, so it needs re-reading each cycle.[^s2][^s3][^s4]

## When to use it (and when not)

Use the C5 report when a German public body, or a regulated German or European customer, asks for evidence of a cloud provider's security, often alongside ISO 27001 and SOC reports.[^s1][^s4] If the requirement is about sovereignty or data residency rather than security controls, C5 alone is not the answer; look at Region choice and the AWS European Sovereign Cloud as well.[^s1]

## Connections

BSI C5 sits under **AWS compliance programs** as a third-party attestation.[^s1] It is `governedBy` the **shared responsibility model** because BSI expects customers to assess the report against their own controls.[^s4] It is obtained through (`configuredVia`) **AWS Artifact** and `scopedTo` specific **AWS Regions**.[^s1][^s3] It relates to the **AWS European Sovereign Cloud**, which has its own C5 report, and to **data residency on AWS**, which C5 does not by itself address.[^s1]

## Sources
[^s1]: Amazon Web Services, "Cloud Computing Compliance Criteria Catalogue (C5)". https://aws.amazon.com/compliance/bsi-c5/ (accessed 2026-12-10)
[^s2]: Amazon Web Services, "AWS Services in Scope by Compliance Program: C5". https://aws.amazon.com/compliance/services-in-scope/C5/ (accessed 2026-12-10)
[^s3]: Amazon Web Services, "AWS achieves 2025 C5 Type 2 attestation report with 183 services in scope" (2026-01-23). https://aws.amazon.com/blogs/security/aws-achieves-2025-c5-type-2-attestation-report-with-183-services-in-scope (accessed 2026-12-10)
[^s4]: Federal Office for Information Security (BSI), "Cloud Computing Compliance Criteria Catalogue (C5)". https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5.html (accessed 2026-12-10)
[^s5]: Federal Office for Information Security (BSI), "C5:2020". https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/C5_AktuelleVersion/C5_AktuelleVersion.html (accessed 2026-12-10)
[^s6]: KPMG Germany, "Minimum requirements for security of cloud services". https://kpmg.com/de/en/insights/digital-transformation/cloud-transformation/minimum-requirements-for-security-of-cloud-services.html (accessed 2026-12-10)
