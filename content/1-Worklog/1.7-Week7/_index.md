---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Identify phishing detection requirements and project scope.
* Research URL, email and attachment threats.
* Design an event-driven AWS serverless architecture.
* Define service responsibilities, API contracts and team development workflow.
* Plan security, cost and testing requirements.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review the project problem and intended users <br> - Research phishing indicators in URLs, emails and attachments <br> - Define the three supported scan types <br> - Discuss project scope and expected outputs | 26/10/2026 | 26/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Compare rule-based detection and external threat intelligence <br> - Identify reputation sources: <br>&emsp; + VirusTotal <br>&emsp; + Google Safe Browsing <br>&emsp; + URLhaus <br>&emsp; + MalwareBazaar <br> - Define Trust Score and risk categories <br> - Consider rate limits and incomplete reputation results | 27/10/2026 | 27/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 4 | - Design the asynchronous processing workflow <br>&emsp; + Amazon API Gateway and AWS Lambda <br>&emsp; + Amazon SQS fast and file queues <br>&emsp; + Amazon DynamoDB and Amazon S3 <br> - Map request submission, processing and result retrieval | 28/10/2026 | 28/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 5 | - Define the API contract <br>&emsp; + POST /scan <br>&emsp; + GET /scan/{job_id} <br> - Plan job identifiers and status transitions <br> - Design the storage model for scan jobs and cache | 29/10/2026 | 29/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 6 | - Organize project folders and development responsibilities <br> - Review Git collaboration and code structure <br> - Plan least-privilege permissions and secret handling <br> - Prepare implementation milestones and test scenarios | 30/10/2026 | 30/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Backend source |

### Week 7 Achievements:

* Defined the project scope and three scanning modes:
  * URL scanning
  * Email scanning
  * File and attachment scanning

* Established an event-driven AWS serverless architecture linking API, compute, queues and storage, including:
  * Amazon API Gateway
  * AWS Lambda
  * Amazon SQS
  * Amazon DynamoDB
  * Amazon S3

* Outlined API operations, job states and Trust Score requirements, including:
  * Asynchronous scan submission
  * Job status retrieval
  * Risk classification
  * Scan result caching

* Identified security, cost and testing considerations for implementation, including:
  * Least-privilege IAM permissions
  * Secure secret handling
  * External API rate limits
  * Cost optimization
  * Functional testing scenarios