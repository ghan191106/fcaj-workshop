---
title: "Error and cache testing"
weight: 2
chapter: false
pre: "<b>5.5.2.</b> "
---

Test these cases against your own deployment and record actual results.

| Case | Expected behavior |
|---|---|
| Unsupported type such as sms | HTTP 400 |
| Unknown job ID | HTTP 404 |
| ftp URL | SCAN ERROR |
| File job without upload | SCAN ERROR after upload wait |
| Repeated eligible link/email | Reuse unexpired cache entry |

Inspect `PhishingScanCache` in DynamoDB after a scan with sufficient confidence. LOW-confidence and SCAN ERROR results should not be cached. File cache reuse is limited by the fact that the content hash is not known at initial submission.

## Known issue documented by the team

A cache hit can fail with HTTP 500 because DynamoDB Decimal values are not directly JSON serializable. The team suggests changing the response serialization in `ingest_lambda.py` to `json.dumps(body, default=str)`. Test the change locally and verify client handling of numeric strings before redeploying. Do not report the defect as fixed until a repeat scan succeeds.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.5-testing-validation/5.5.2-errors-cache/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
