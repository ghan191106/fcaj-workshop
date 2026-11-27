---
title: "Proposal"
date: 2026-09-14
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AWS Phishing Detection Engine – Trust Check
## An Explainable Serverless Solution for Phishing Threat Detection

### 1. Executive Summary

Trust Check is a cloud-based cybersecurity platform designed to assist users in identifying potential phishing threats through automated URL, email and file analysis.

The system combines heuristic detection, static content analysis and external threat intelligence to generate a Trust Score ranging from 0 to 100, accompanied by risk classifications and explanations.

Built on an event-driven AWS serverless architecture, Trust Check integrates Amazon API Gateway, AWS Lambda, Amazon SQS, Amazon DynamoDB and Amazon S3 to support asynchronous scanning, efficient resource utilization and scalable threat detection.

### 2. Problem Statement

#### What's the Problem?

Phishing attacks continue to evolve through fraudulent websites, deceptive emails and malicious attachments. Users with limited cybersecurity knowledge may struggle to recognize suspicious content and understand potential security risks.

Existing detection tools may rely heavily on reputation databases, provide limited explanations or support only a particular type of content.

#### The Solution

Trust Check provides a centralized web-based platform that supports three scanning modes:

- **URL Detection:** Analyzes suspicious URL structures, domain characteristics and reputation information.
- **Email Detection:** Examines email headers, message content, embedded links and attachment-related indicators.
- **File Detection:** Performs static analysis of uploaded files, including file signatures, metadata and reputation checks.

The collected indicators are evaluated through a centralized Scoring Engine to provide an explainable security assessment.

| Trust Score | Classification | Description |
| --- | --- | --- |
| 80–100 | SAFE | No significant threats identified by the available detection methods. |
| 50–79 | SUSPICIOUS | Potential threats detected; further verification is recommended. |
| 0–49 | DANGEROUS | Significant threat indicators detected; interaction should be avoided. |

The Trust Score represents an assessment based on available evidence rather than an absolute guarantee of safety.

#### Benefits and Return on Investment

- Simplifies phishing threat assessment for non-technical users.
- Combines multiple detection techniques within a single platform.
- Provides understandable explanations for security classifications.
- Reduces infrastructure management through AWS managed services.
- Minimizes repeated scanning and external API requests through caching.
- Establishes a reusable foundation for future cloud security projects.

The expected value comes primarily from reduced manual analysis, efficient resource utilization and improved security awareness. A financial break-even period has not been established.

### 3. Solution Architecture

Trust Check adopts an event-driven serverless architecture that separates request management, threat detection and data storage.

URL and email scanning tasks are processed through a fast queue, while file scanning tasks are handled through a dedicated file queue. This separation allows different workloads to be processed independently.

![AWS Phishing Detection Engine Architecture](/images/2-Proposal/trust_check_architecture.png)
*Figure 2.1. High-Level Architecture of the AWS Phishing Detection Engine.*

#### AWS Services Used

- **Amazon API Gateway:** Receives scan requests and provides job status APIs.
- **AWS Lambda:** Handles request validation, job creation, detection processing and result retrieval.
- **Amazon SQS:** Supports asynchronous task distribution through separate scanning queues and a Dead-Letter Queue.
- **Amazon DynamoDB:** Stores scanning jobs, detection results and eligible cached results.
- **Amazon S3:** Supports file uploads through presigned URLs and optional audit log storage.
- **AWS IAM:** Controls service permissions using the principle of least privilege.
- **Amazon CloudWatch:** Supports application logging and operational monitoring.
- **AWS Systems Manager Parameter Store:** Supports optional secure storage of external API keys.

#### Component Design

- **Frontend:** A web interface developed using HTML, CSS and JavaScript for submitting suspicious content and viewing results.
- **Request Management:** API Gateway and Lambda validate requests, initialize scanning jobs and retrieve job status.
- **Asynchronous Processing:** Amazon SQS distributes tasks to the appropriate detection workers.
- **Detection Engine:** Specialized modules analyze URLs, emails and files using heuristic and static analysis techniques.
- **Threat Intelligence:** Integrates available external services, including VirusTotal, Google Safe Browsing, URLhaus and MalwareBazaar.
- **Scoring Engine:** Evaluates detection indicators and generates Trust Scores, confidence levels and explanations.
- **Data Management:** DynamoDB stores job information and cached results, while S3 manages uploaded files.

#### System Workflow

1. Users submit a URL, email or file through the web interface.
2. API Gateway forwards the request to the ingestion Lambda function.
3. The system validates the input and checks for eligible cached results.
4. If a new scan is required, a scanning job is created in DynamoDB.
5. Amazon SQS routes the task to the appropriate detection worker.
6. The worker analyzes the submitted content and retrieves available threat intelligence.
7. The Scoring Engine generates a Trust Score and risk classification.
8. Results are stored in DynamoDB.
9. The frontend retrieves and displays the completed security assessment.

For file scanning, Amazon S3 presigned URLs support direct uploads without exposing AWS credentials to users.

### 4. Technical Implementation

#### Implementation Phases

- **Phase 1 – AWS Learning and Preparation:** Study AWS fundamentals, networking, security and serverless services.
- **Phase 2 – Research and Architecture Design:** Define project requirements, scanning modes, system architecture and API contracts.
- **Phase 3 – Backend Development:** Configure AWS resources and implement asynchronous processing, job management and caching.
- **Phase 4 – Detection Engine Development:** Develop URL, email and file detection modules and integrate external threat intelligence.
- **Phase 5 – System Integration:** Implement the frontend and integrate detection workers with backend APIs.
- **Phase 6 – Testing and Documentation:** Evaluate system functionality, review limitations and prepare final project materials.

#### Technical Requirements

| Category | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python 3.12, AWS Lambda |
| API Management | Amazon API Gateway |
| Message Queuing | Amazon SQS |
| Database and Caching | Amazon DynamoDB |
| File Storage | Amazon S3 |
| Security and Permissions | AWS IAM |
| Monitoring | Amazon CloudWatch |
| Credential Management | AWS Systems Manager Parameter Store |
| Threat Intelligence | VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar |
| AWS SDK | Boto3 |
| Testing | Python unittest |
| Development Tools | Visual Studio Code |
| Version Control | Git and GitHub |

#### Project Repository

[Trust Check – AWS Phishing Detection Engine](https://github.com/thgdoge/AWS-Phishing-Detection)

### 5. Timeline & Milestones

The project is conducted within the First Cloud AI Journey Workforce Bootcamp 2026, from September 14 to December 14, 2026.

| Period | Main Activities | Expected Milestones |
| --- | --- | --- |
| Week 1–2 (14/09–25/09) | AWS fundamentals, IAM, VPC, compute, storage and databases | AWS foundational knowledge |
| Week 3–4 (28/09–09/10) | Networking, migration, monitoring and Infrastructure as Code | Cloud architecture knowledge |
| Week 5–6 (12/10–23/10) | Cost management, cloud security and messaging services | Technical preparation |
| Week 7 (26/10–30/10) | Project research, requirements and architecture design | Project architecture and scope |
| Week 8 (02/11–06/11) | Serverless backend development | Core backend workflow |
| Week 9 (09/11–13/11) | URL and email detection development | URL and email detection modules |
| Week 10 (16/11–20/11) | File detection and Trust Score development | File detection and Scoring Engine |
| Week 11 (23/11–27/11) | Frontend development and system integration | Integrated web application |
| Week 12 (30/11–04/12) | Testing, evaluation and documentation | Final project materials |
| 07/12–14/12 | Final review and submission preparation | Project handover |

### 6. Budget Estimation

Trust Check uses AWS managed services with consumption-based pricing to minimize infrastructure and maintenance costs.

The preliminary budget estimation is approximately **$7.68 USD per month**, based on a hypothetical workload of 10,000 scanning requests per month in the Asia Pacific (Singapore) Region.

#### Infrastructure Costs

The main cost components include:

- AWS Lambda function invocations and execution duration.
- Amazon API Gateway requests.
- Amazon SQS message processing.
- Amazon DynamoDB capacity and storage.
- Amazon S3 storage and object requests.
- Amazon CloudWatch logging and monitoring.
- External threat intelligence services, where applicable.

| Budget Category | Estimated Cost |
| --- | --- |
| Monthly AWS infrastructure | $7.68 |
| Three-month operation | $23.04 |
| Annual operation | $92.16 |

These figures are preliminary estimates before applicable AWS Free Tier allowances and promotional credits. Actual charges depend on resource configuration and service usage.

#### Cost Optimization Strategies

- Use serverless services instead of continuously running servers.
- Apply DynamoDB caching to reduce repeated scans.
- Separate fast and file processing workloads.
- Configure appropriate Lambda memory and timeout settings.
- Apply lifecycle policies to uploaded files.
- Monitor resource usage and configure AWS Budget alerts.

[AWS Pricing Calculator](https://calculator.aws/)

### 7. Risk Assessment

#### Risk Matrix

| Risk | Potential Impact | Mitigation Strategy |
| --- | --- | --- |
| External API failures | Incomplete threat intelligence | Handle failures and communicate analysis limitations |
| API rate limits | Reduced scanning capacity | Apply caching and request optimization |
| False positives and false negatives | Incorrect security classification | Evaluate detection rules and test different scenarios |
| Failed or duplicate scanning jobs | Unreliable processing | Configure SQS retries, visibility timeouts and DLQ policies |
| Unauthorized file access | Exposure of uploaded files | Apply IAM permissions and temporary presigned URLs |
| Cost overruns | Increased operational expenses | Monitor AWS usage and optimize resource allocation |
| Incomplete scan results | Unreliable security assessment | Track job status and distinguish failed scans from completed results |

#### Contingency Plans

- Continue local heuristic analysis when external threat intelligence services are unavailable.
- Use the Dead-Letter Queue to manage failed processing tasks.
- Review application logs to identify operational issues.
- Apply budget alerts and adjust resource configurations when necessary.
- Communicate incomplete analysis and avoid presenting unavailable security evidence as a safe result.

### 8. Expected Outcomes

#### Technical Improvements

- A functional web-based platform supporting URL, email and file scanning.
- Integration of heuristic detection and external threat intelligence.
- An explainable Trust Score with three security classifications.
- An asynchronous AWS serverless architecture.
- Efficient scanning through caching and workload separation.
- Secure file upload and job management mechanisms.
- Technical documentation and deployment instructions.

#### Long-term Value

- Establish a reusable foundation for future cloud security solutions.
- Improve cybersecurity awareness through understandable threat assessments.
- Provide opportunities for further research into phishing detection and automated threat analysis.
- Strengthen practical knowledge of AWS architecture, cloud security and serverless application development.

Overall, Trust Check demonstrates how AWS cloud technologies can be applied to develop an accessible, explainable and resource-efficient phishing detection platform.