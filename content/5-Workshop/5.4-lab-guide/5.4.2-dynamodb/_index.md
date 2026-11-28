---
title: "Create DynamoDB tables"
weight: 2
chapter: false
pre: "<b>5.4.2.</b> "
---

In DynamoDB, open Tables → Create table. Create both tables below with a String partition key and no sort key. Select customized provisioned capacity, 5 RCU and 5 WCU per table, with autoscaling disabled for this lab.

| Table | Partition key | Retention |
|---|---|---|
| PhishingScanJobs | job_id | 7 days |
| PhishingScanCache | target_hash | 24 hours |

After both tables are Active, open Additional settings → Time to Live and enable TTL on `expires_at` for each table. This attribute is an epoch timestamp in seconds. Expired records may remain visible until asynchronous deletion; application logic must verify expiry.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.2-dynamodb/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
