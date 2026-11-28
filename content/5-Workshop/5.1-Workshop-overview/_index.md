---
title: "Overview"
weight: 1
chapter: false
pre: "<b>5.1.</b> "
---

Trust Check examines URLs, email text and uploaded files. Findings are combined into a score and explanations so users can understand why an item appears risky.

| Score | Classification |
|---|---|
| 80–100 | SAFE |
| 50–79 | SUSPICIOUS |
| 0–49 | DANGEROUS |

Confidence describes the coverage of the assessment. A low-confidence SAFE result is not proof of safety.

## Learning outcomes

- Deploy an asynchronous application using Lambda, SQS and API Gateway.
- Persist scan state and reusable results in DynamoDB.
- Upload files through private S3 storage and signed requests.
- Configure restricted execution roles and optional threat intelligence credentials.
- Validate failure handling and remove resources after the lab.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
