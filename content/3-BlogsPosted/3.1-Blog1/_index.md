---
title: "Blog 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS CONTINUUM: INTEGRATING PENETRATION TESTING INTO CI/CD PIPELINES

Traditional penetration testing is typically performed periodically, leaving potential security gaps between software releases. AWS Continuum for Penetration Testing introduces an automated approach that integrates security validation directly into CI/CD pipelines.

### Key Points to Know

* Automates penetration testing using AI-powered agents.
* Integrates security gates into CI/CD pipelines to prevent vulnerable code from reaching production.
* Uses scoped penetration testing to focus on changes between the current and previously approved commits.
* Classifies scope decisions into In Scope, Scoped Out, and Scope Conflict.
* Supports OIDC authentication to avoid storing long-term AWS access keys.
* Supports Report-only and Block modes for gradual security enforcement.
* Helps distinguish potentially vulnerable patterns from validated exploitable findings.

### Key Takeaways

Security testing should be integrated throughout the software development lifecycle rather than performed only before major releases.

Scoped penetration testing helps balance security requirements with development efficiency, while temporary credentials and appropriate access controls improve pipeline security.

### Illustration

![AWS Continuum Pipeline Gate Architecture](/images/3-BlogsPosted/blog1.png)

*Figure 1. AWS Continuum Pipeline Gate Architecture.*

### Published Blog

<!-- Insert Facebook post URL here -->

### References

* AWS Security Blog - AWS Continuum for Penetration Testing.
* AWS Documentation - Performing Penetration Testing.