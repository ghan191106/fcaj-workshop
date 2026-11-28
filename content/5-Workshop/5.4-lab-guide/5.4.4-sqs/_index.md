---
title: "Create SQS queues"
weight: 4
chapter: false
pre: "<b>5.4.4.</b> "
---

Create three Standard queues from the SQS console. Create the DLQ first, then configure redrive on the processing queues.

| Queue | Sample visibility | Recommended lab visibility |
|---|---:|---:|
| phishing-dlq | Default | Default |
| phishing-fast-queue | 60 s | 270 s |
| phishing-file-queue | 300 s | 540 s |

For both processing queues, select `phishing-dlq` as the dead-letter target and set maximum receives to 3 (sample setting). The recommended visibility values allow six times the corresponding worker timeout; these are deliberate adjustments to the sample. Keep batch window zero. Verify queue names before creating event source mappings.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.4-sqs/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
