---
title: "Clean-up"
weight: 6
chapter: false
pre: "<b>5.6.</b> "
---

Remove only resources created specifically for this workshop. Export any authorized evidence first and stop the local web server.

1. Delete the HTTP API to stop new submissions.
2. Disable and remove Lambda event source mappings; then delete the four functions.
3. Delete the two processing queues followed by the DLQ.
4. Delete both DynamoDB tables after confirming no data is needed.
5. Empty and delete the workshop S3 buckets (including any versions if applicable).
6. Remove workshop-specific Parameter Store entries and rotate exposed credentials if necessary.
7. Remove the four workshop IAM roles and their inline policies.
8. Delete workshop CloudWatch log groups and review Billing for remaining resources.

Do not delete shared resources or credentials used by other projects. Billing data can arrive with a delay.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.6-cleanup/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
