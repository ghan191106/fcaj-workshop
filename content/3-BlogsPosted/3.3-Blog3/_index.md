---
title: "Blog 3"
date: 2026-07-20
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# WHEN AI BECOMES A CYBERSECURITY INVESTIGATOR: EXPLORING AMAZON GUARDDUTY INVESTIGATION AGENT

Detecting suspicious activity is only the beginning of a security investigation. Understanding what happened, which resources were affected, and how to respond remains a significant challenge for security teams.

Amazon GuardDuty Investigation Agent introduces an AI-assisted approach to these challenges, helping security professionals make more informed decisions.

![Amazon GuardDuty Investigation Agent](/images/3-BlogsPosted/blog3.png)

*Overview of Amazon GuardDuty Investigation Agent.*

## 1. Key Concepts

### 1.1. Amazon GuardDuty

A managed AWS service for detecting suspicious and potentially malicious activity in cloud environments.

### 1.2. Security Finding

A security notification containing information about potentially unauthorized or suspicious activity.

### 1.3. AI Agent

An AI-powered system capable of assisting with analytical tasks based on available information.

### 1.4. MITRE ATT&CK

A knowledge framework used to categorize and understand adversarial behavior.

## 2. Challenges in Traditional Security Investigations

Detecting a threat does not necessarily explain its origin or consequences.

Security analysts must consider several questions:

- Is the detected activity genuinely malicious?
- Which resources could be affected?
- Is there enough evidence to support the conclusion?
- Which response should receive the highest priority?

For organizations operating multiple cloud workloads, answering these questions manually can become increasingly difficult.

## 3. Introducing Amazon GuardDuty Investigation Agent

Introduced on July 20, 2026, the Investigation Agent provides on-demand AI-assisted security analysis.

It connects related security evidence and produces a structured assessment to support incident response.

Three investigation scopes are available:

| Scope | Purpose |
| --- | --- |
| Finding | Examine an individual security alert |
| Account | Assess an AWS account |
| Organization | Examine security activity across authorized accounts |

## 4. How the Investigation Agent Works

The investigation process can be understood through four main stages.

### 4.1. Evidence Collection

Examine relevant findings, resource information, and historical activity.

### 4.2. Evidence Correlation

Identify relationships between security observations.

### 4.3. Threat Assessment

Evaluate the available evidence and identify potential risks.

### 4.4. Remediation Recommendations

Provide response recommendations that security analysts can review and prioritize.

The resulting report includes a summary, affected resources, MITRE ATT&CK mappings, risk classification, and confidence assessment.

## 5. Understanding Risk Level and Confidence

These two indicators answer different security questions.

### 5.1. Risk Level

| Level | Interpretation |
| --- | --- |
| Info | No meaningful risk identified |
| Low | Limited security concern |
| Medium | Requires further review |
| High | Requires prompt attention |
| Critical | Requires urgent attention |

### 5.2. Confidence

| Level | Interpretation |
| --- | --- |
| Unknown | Not enough supporting information |
| Low | Weak supporting evidence |
| Medium | Reasonable supporting evidence |
| High | Strong supporting evidence |

### 5.3. Why the Difference Matters

Consider a hypothetical alert involving unusual credential usage.

A Critical risk assessment with Low confidence would indicate that the potential consequences are serious, but additional verification is necessary.

Security teams should therefore consider both indicators instead of relying exclusively on the risk classification.

## 6. Practical Investigation Scenario

Consider a hypothetical organization receiving a GuardDuty finding about unusual activity involving an AWS workload.

The security analyst must determine whether the behavior is expected, whether other resources are involved, and whether further action is required.

An AI-assisted assessment can help organize available evidence and establish investigation priorities.

However, the analyst remains responsible for validating the assessment before taking actions that could affect production workloads.

## 7. Getting Started with Investigation Agent

### 7.1. Prerequisites

- An AWS account with GuardDuty enabled.
- A supported AWS Region.
- Appropriate IAM permissions.
- GuardDuty Investigation enabled.

### 7.2. Initiate an Investigation

1. Open the Amazon GuardDuty console.
2. Navigate to Investigations.
3. Enable the feature if necessary.
4. Choose Initiate Investigation.
5. Select the required investigation scope.
6. Submit the investigation request.

### 7.3. Review the Results

Investigations are processed asynchronously.

| Status | Meaning |
| --- | --- |
| RUNNING | Analysis is in progress |
| COMPLETED | Results are available |
| FAILED | An error occurred |

After completion, review the assessment and supporting evidence before deciding on remediation.

## 8. Integration with Security Operations

The Investigation Agent supports programmatic access through AWS CLI, APIs, SDKs, and the AWS MCP server.

The main API operations include:

- `CreateInvestigation`
- `GetInvestigation`
- `ListInvestigations`

A conceptual security workflow could follow this approach:

GuardDuty Finding → Security Investigation → AI-Assisted Assessment → Analyst Review → Incident Response

This workflow illustrates how AI-assisted investigation can complement existing security operations without removing human approval.

## 9. Security and Operational Considerations

### 9.1. Human Oversight

AI-generated conclusions may contain errors or incomplete assessments. Important security decisions should remain subject to human review.

### 9.2. IAM Permissions

Access should be granted according to the principle of least privilege and the GuardDuty administrator-member authorization model.

### 9.3. Cross-Region Inference

Investigation processing may occur in another Region within the supported geography, while stored data remains in the originating Region.

Organizations should evaluate their data residency requirements before enabling the feature.

### 9.4. Availability and Usage Limits

GuardDuty Investigation was introduced in Public Preview.

Supported Regions, usage quotas, and pricing should be reviewed in the official AWS documentation before deployment.

## 10. Lessons Learned and Conclusion

From an Information Security perspective, Amazon GuardDuty Investigation Agent demonstrates the growing role of artificial intelligence in cloud security operations.

Its greatest value is not simply automating analytical tasks, but helping security professionals organize evidence and focus their attention on important security decisions.

Nevertheless, AI should complement rather than replace professional judgment.

The combination of automated threat detection, contextual investigation, and human oversight provides a promising approach to improving cloud incident response.

## 11. References

1. Holmes, A. (2026, July 20). *Introducing the Amazon GuardDuty investigation agent: On-demand AI-powered threat assessment.* AWS Security Blog.
   [Read the original article](https://aws.amazon.com/blogs/security/introducing-the-amazon-guardduty-investigation-agent-on-demand-ai-powered-threat-assessment/)

2. Amazon Web Services. *Amazon GuardDuty User Guide.*
   [GuardDuty Investigation (Preview)](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-investigation.html)
   | [What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)