---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Set up the core serverless resources.
* Implement asynchronous job submission and status retrieval.
* Configure database caching and direct file uploads.
* Review IAM permissions and failure handling.
* Validate the backend integration.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Configure DynamoDB tables for scan jobs and cached results <br>&emsp; + PhishingScanJobs <br>&emsp; + PhishingScanCache <br> - Define job identifiers and cache keys <br> - Review TTL and provisioned capacity | 02/11/2026 | 02/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 3 | - Configure Amazon SQS queues <br>&emsp; + phishing-fast-queue <br>&emsp; + phishing-file-queue <br>&emsp; + phishing-dlq <br> - Review visibility timeouts and dead-letter routing | 03/11/2026 | 03/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 4 | - Develop the ingestion workflow in ingest_lambda.py <br> - Validate scan type and payload <br> - Generate SHA-256 cache keys and check stored results <br> - Create jobs and route messages to the appropriate queue | 04/11/2026 | 04/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 5 | - Configure Amazon S3 for file uploads and optional audit logs <br> - Implement the presigned upload URL workflow <br> - Review object access permissions and lifecycle rules <br> - Configure worker access using IAM roles | 05/11/2026 | 05/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 6 | - Develop the status retrieval workflow in status_lambda.py <br> - Configure API Gateway HTTP API routes and CORS <br> - Test job submission and status retrieval with sample requests <br> - Review error handling and state transitions | 06/11/2026 | 06/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |

### Week 8 Achievements:

* Established the core asynchronous backend workflow, including:
  * Scan request submission
  * Input validation
  * Job creation
  * Message routing
  * Job status retrieval

* Defined separate queue paths for fast and file scans, including:
  * phishing-fast-queue
  * phishing-file-queue
  * phishing-dlq
  * Visibility timeouts
  * Dead-letter routing

* Prepared DynamoDB job storage and caching mechanisms, including:
  * PhishingScanJobs table
  * PhishingScanCache table
  * SHA-256 cache keys
  * Time to Live (TTL)

* Reviewed direct file upload and status retrieval integration, including:
  * Amazon S3 presigned URLs
  * IAM access permissions
  * S3 lifecycle rules
  * API Gateway HTTP API routes
  * Cross-Origin Resource Sharing (CORS)
  * Error handling and job state transitions