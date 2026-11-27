---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Develop file analysis and reputation lookup workflows.
* Implement centralized rule-based risk scoring.
* Define confidence and score classification behavior.
* Integrate the fast and file detection workers.
* Review detection limitations and edge cases.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop file identification checks <br> - Calculate SHA-256 and MD5 hashes <br> - Compare extensions with magic bytes <br> - Identify misleading filenames and double extensions | 16/11/2026 | 16/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Review static content indicators <br>&emsp; + Office macro and remote-template indicators <br>&emsp; + Active PDF content and archive entries <br>&emsp; + HTML password forms <br> - Evaluate entropy and YARA-lite byte-pattern findings | 17/11/2026 | 17/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 4 | - Integrate file reputation checks using VirusTotal and MalwareBazaar <br> - Review optional ClamAV behavior when clamscan is available <br> - Handle unavailable services without treating them as clean results <br> - Test using harmless sample files and mocked responses | 18/11/2026 | 18/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Shared modules |
| 5 | - Develop the centralized scoring rules in common/scoring.py <br> - Apply penalties, deduplication and category caps <br> - Classify scores as SAFE, SUSPICIOUS or DANGEROUS <br> - Generate explanations and confidence levels | 19/11/2026 | 19/11/2026 | [Shared modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 6 | - Integrate FastDetectWorker and FileDetectWorker with the scoring pipeline <br> - Update job results in DynamoDB <br> - Review cache eligibility and optional S3 audit logging <br> - Test failure states and low-confidence results | 20/11/2026 | 20/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Unit tests |

### Week 10 Achievements:

* Prepared file analysis using metadata, signatures and reputation evidence, including:
  * SHA-256 and MD5 hashes
  * File extensions and magic bytes
  * Misleading filenames and double extensions
  * Office macro indicators
  * Active PDF content
  * Entropy analysis
  * YARA-lite byte-pattern findings
  * VirusTotal and MalwareBazaar reputation checks

* Established a centralized Trust Score mechanism and explanation output, including:
  * Rule-based risk scoring
  * Risk penalties
  * SAFE classification
  * SUSPICIOUS classification
  * DANGEROUS classification
  * Risk explanations

* Reviewed confidence handling and safeguards against duplicate penalties, including:
  * Confidence levels
  * Indicator deduplication
  * Category caps
  * Unavailable external services
  * Low-confidence detection results

* Integrated the worker workflows with result persistence and caching, including:
  * FastDetectWorker
  * FileDetectWorker
  * Centralized scoring pipeline
  * DynamoDB result storage
  * Cache eligibility
  * Optional S3 audit logging
  * Failure-state handling