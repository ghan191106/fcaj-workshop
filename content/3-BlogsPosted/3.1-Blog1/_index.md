---
title: "Blog 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS CONTINUUM: BRINGING PENETRATION TESTING INTO EVERY CI/CD DEPLOYMENT

## 1. Introduction

Frequent software releases require continuous security validation. AWS Continuum introduces penetration testing as part of the deployment workflow.

![AWS Continuum Architecture](/images/3-BlogsPosted/blog1.jpg)

*AWS Continuum Pipeline Gate Architecture.*

## 2. Understanding Security Concepts

### 2.1. SAST, DAST and SCA

- **SAST:** Static analysis of application code.
- **DAST:** Security testing of running applications.
- **SCA:** Security assessment of software dependencies.

### 2.2. Penetration Testing

Authorized testing to evaluate whether security weaknesses are exploitable.

### 2.3. CI/CD Pipeline

Automates software integration, testing and deployment.

### 2.4. OpenID Connect (OIDC)

Provides temporary AWS credentials through identity federation.

## 3. Limitations of Traditional Security Testing

Periodic assessments may miss newly introduced vulnerabilities between releases.

## 4. AWS Continuum Workflow

Changes are deployed to staging, tested and evaluated before production promotion.

### 4.1. Security Gate

A configurable severity threshold determines whether findings prevent deployment.

### 4.2. Pipeline Results

Testing outcomes, scope conflicts and infrastructure errors must be interpreted separately.

## 5. Change-Based Scoping

| Decision | Meaning |
| --- | --- |
| In scope | Security-relevant changes require testing. |
| Scoped out | No relevant attack-surface changes. |
| Scope conflict | Changes exceed the configured scope. |

## 6. CI/CD Integration

### 6.1. Configure the Penetration Test

Define authorized targets and testing scope.

### 6.2. Configure IAM and OIDC

Establish restricted trust and permission policies.

### 6.3. Add the Security Gate

Make production deployment dependent on security validation.

## 7. Deployment Modes

### 7.1. Report-only Mode

Collect findings without blocking deployment.

### 7.2. Block Mode

Prevent deployment according to the configured threshold.

### 7.3. Baseline Considerations

Review commit baselines when transitioning between modes.

## 8. Security Considerations

- Apply least privilege.
- Review untested changes.
- Protect pipeline configurations.

## 9. Conclusion

Continuous penetration testing complements existing application security practices.

## References

## References

1. [AWS Security Blog – Penetration Testing Every Deployment with AWS Continuum](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/)
2. [AWS Documentation – Run Penetration Tests from Your CI/CD Pipeline](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html)
3. [AWS Documentation – GitHub Actions Integration Tutorial](https://docs.aws.amazon.com/securityagent/latest/userguide/sample-cicd-github.html)