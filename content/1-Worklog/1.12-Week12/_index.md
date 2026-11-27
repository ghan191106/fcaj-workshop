---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Evaluate the integrated phishing detection system.
* Review functional and regression test cases.
* Analyze security, reliability and cost limitations.
* Complete technical documentation and project presentation materials.
* Prepare the final demonstration and handover.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review backend unit tests and test organization <br> - Run local offline tests for link, email and file detectors <br> - Check scoring boundaries and duplicate indicators <br> - Record expected and observed results for review | 30/11/2026 | 30/11/2026 | [Unit tests](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 3 | - Prepare end-to-end test scenarios for all scan types <br> - Review benign and simulated suspicious samples <br> - Check result explanations and confidence levels <br> - Document unexpected results and potential false positives | 01/12/2026 | 01/12/2026 | [Unit tests](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Project README |
| 4 | - Review failure and recovery scenarios <br> - Test or simulate external API errors and rate limits <br> - Review cache serialization issue documented in the README <br> - Check queue retry behavior and error reporting | 02/12/2026 | 02/12/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Backend source |
| 5 | - Complete the project report and architecture explanation <br> - Document AWS services, API operations and scoring logic <br> - Describe security and cost optimization considerations <br> - Record limitations: <br>&emsp; + Rule-based NLP <br>&emsp; + YARA-lite <br>&emsp; + Optional ClamAV <br>&emsp; + Unavailable PDF export | 03/12/2026 | 03/12/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 6 | - Prepare the final presentation and demonstration flow <br> - Review the repository and user guide <br> - Rehearse URL, email and file scan scenarios using safe samples <br> - Summarize project outcomes, limitations and future improvements | 04/12/2026 | 04/12/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |

### Week 12 Expected Achievements:

* Prepare functional, regression and end-to-end evaluation scenarios, including:
  * URL detection testing
  * Email detection testing
  * File detection testing
  * Trust Score classification boundaries
  * Indicator deduplication
  * False-positive analysis
  * Result explanations and confidence levels

* Review known limitations and failure-handling requirements, including:
  * External API errors
  * API rate limits
  * Cache serialization
  * Queue retry behavior
  * Error reporting
  * Rule-based NLP limitations
  * YARA-lite detection
  * Optional ClamAV integration
  * Unavailable PDF export

* Consolidate architecture, detection logic and deployment documentation, including:
  * AWS serverless architecture
  * AWS service responsibilities
  * API operations
  * Detection workflows
  * Trust Score mechanism
  * Security considerations
  * Cost optimization
  * Project limitations

* Prepare final presentation and demonstration materials, including:
  * Project report
  * Architecture explanation
  * Presentation slides
  * User guide
  * URL, email and file scanning demonstrations
  * Project outcomes
  * Future improvements