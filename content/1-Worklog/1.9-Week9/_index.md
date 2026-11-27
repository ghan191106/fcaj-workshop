---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Implement URL and email analysis modules.
* Integrate external URL reputation services.
* Analyze email headers and text-based phishing indicators.
* Combine findings from embedded links and attachments.
* Prepare local tests for detection logic.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop URL structure checks <br>&emsp; + HTTPS usage and suspicious tokens <br>&emsp; + IP-based URLs and abnormal hostnames <br>&emsp; + Brand impersonation and shortened links <br> - Review normalization and extracted indicators | 09/11/2026 | 09/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Develop domain and landing-page checks <br> - Review RDAP domain age information <br> - Analyze redirect chains and certificate information <br> - Inspect landing pages for password forms without submitting credentials | 10/11/2026 | 10/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Shared modules |
| 4 | - Integrate URL reputation lookups <br>&emsp; + VirusTotal <br>&emsp; + Google Safe Browsing <br>&emsp; + URLhaus <br> - Handle missing keys, rate limits and network failures | 11/11/2026 | 11/11/2026 | [Shared modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 5 | - Develop email parsing and header analysis <br> - Review SPF, DKIM and DMARC results in existing headers <br> - Check Reply-To, Return-Path and display-name inconsistencies <br> - Identify urgency and sensitive-information requests in English and Vietnamese | 12/11/2026 | 12/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 6 | - Extract and analyze links from email content <br> - Compare displayed link text with actual destinations <br> - Review attachment-related findings <br> - Run offline tests with benign and simulated phishing samples | 13/11/2026 | 13/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Unit tests |

### Week 9 Achievements:

* Developed URL and email detection workflows based on the documented indicators, including:
  * HTTPS usage
  * Suspicious URL tokens
  * IP-based URLs and abnormal hostnames
  * Brand impersonation
  * Shortened links
  * Email header inconsistencies

* Reviewed domain, reputation and email authentication evidence, including:
  * RDAP domain age information
  * Redirect chains
  * Certificate information
  * VirusTotal
  * Google Safe Browsing
  * URLhaus
  * SPF, DKIM and DMARC results

* Combined multiple indicators into structured findings, including:
  * Suspicious URL characteristics
  * Email authentication results
  * Sender information inconsistencies
  * Sensitive-information requests
  * Embedded links and attachment-related findings

* Prepared tests for offline detection and external-source failures, including:
  * Benign samples
  * Simulated phishing samples
  * Missing API keys
  * External API rate limits
  * Network failures