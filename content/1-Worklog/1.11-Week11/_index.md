---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Develop the web interface for all three scanning modes.
* Integrate frontend requests with the backend APIs.
* Deploy and configure detection workers.
* Review credential protection and operational cost.
* Validate end-to-end request processing.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop the web interface using HTML, CSS and JavaScript <br> - Create input forms for URL, email and file scans <br> - Review client-side input validation <br> - Prepare result and error display components | 23/11/2026 | 23/11/2026 | [Frontend source](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Connect the frontend to API Gateway using API_BASE <br> - Implement scan submission and job ID handling <br> - Implement direct S3 file upload using the presigned URL <br> - Review browser error and upload handling | 24/11/2026 | 24/11/2026 | [Frontend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 4 | - Implement asynchronous result polling <br> - Display job progress and Trust Score <br> - Present risk level, confidence and Vietnamese explanations <br> - Review SCAN ERROR and incomplete results in the interface | 25/11/2026 | 25/11/2026 | [Frontend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Project README |
| 5 | - Package worker code using build_zip.py <br> - Configure Lambda handlers, memory and timeout settings <br> - Configure environment variables or SSM SecureString parameters <br> - Review IAM permissions and avoid committing API keys | 26/11/2026 | 26/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 6 | - Test the complete browser-to-backend workflow <br> - Review logs and queue processing during test scans <br> - Check cache behavior, TTL and S3 lifecycle settings <br> - Review API usage and cost-control settings | 27/11/2026 | 27/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |

### Week 11 Achievements:

* Prepared the frontend for URL, email and file submission, including:
  * HTML, CSS and JavaScript interface
  * URL scanning form
  * Email scanning form
  * File upload form
  * Client-side input validation
  * Result and error display components

* Connected the UI to asynchronous API processing and result display, including:
  * Amazon API Gateway integration
  * Scan request submission
  * Job ID handling
  * Amazon S3 presigned URL uploads
  * Asynchronous result polling
  * Trust Score visualization
  * Risk classification and confidence levels
  * Vietnamese risk explanations

* Reviewed worker packaging, deployment and credential configuration, including:
  * Worker deployment packages
  * Lambda handlers
  * Memory and timeout settings
  * Environment variables
  * SSM SecureString parameters
  * IAM permissions
  * API key protection

* Established end-to-end validation scenarios and cost-control checks, including:
  * Browser-to-backend workflow
  * Application logs
  * Amazon SQS message processing
  * DynamoDB cache behavior
  * Time to Live (TTL)
  * Amazon S3 lifecycle settings
  * External API usage
  * Operational cost control