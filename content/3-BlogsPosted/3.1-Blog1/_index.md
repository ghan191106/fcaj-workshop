---
title: "Blog 1"
date: 2026-10-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS CONTINUUM: BRINGING PENETRATION TESTING INTO EVERY CI/CD DEPLOYMENT

## 1. Introduction

Modern software development requires applications to evolve rapidly. Every new feature, dependency update, and configuration change introduces potential security risks.

Although periodic penetration testing remains an important security practice, it cannot guarantee that subsequent application updates receive the same level of assessment.

AWS Continuum for Penetration Testing addresses this challenge by incorporating AI-assisted security validation into the software delivery process.

![AWS Continuum for Penetration Testing](/images/3-BlogsPosted/blog1.jpg)

*Figure 1. AWS Continuum integration with the CI/CD pipeline.*

## 2. Understanding the Key Concepts

### 2.1. SAST, DAST, and SCA

Three common application security techniques include:

- **Static Application Security Testing (SAST):** Examines code without running the application.
- **Dynamic Application Security Testing (DAST):** Assesses application behavior while it is running.
- **Software Composition Analysis (SCA):** Evaluates third-party components and dependencies for security issues.

These approaches provide complementary information about application security.

### 2.2. Penetration Testing

Penetration testing evaluates the practical exploitability and potential impact of security weaknesses within an authorized environment.

### 2.3. CI/CD Pipeline

Continuous Integration and Continuous Delivery help development teams automate software releases.

A security validation stage can be included to ensure that application changes satisfy organizational requirements.

### 2.4. OpenID Connect (OIDC)

OIDC enables identity federation between a deployment platform and AWS, reducing dependence on permanently stored credentials.

## 3. Limitations of Traditional Security Testing

A security assessment represents the condition of an application at a particular point in time.

As development continues, its results may no longer reflect the current application state.

For example, introducing a new authentication mechanism after a successful assessment may create risks that were not present during the original test.

Repeating an extensive assessment for every minor update may also increase operational overhead.

Continuous, targeted validation offers a way to address this gap.

## 4. How AWS Continuum for Penetration Testing Works

The integration establishes a validation stage between staging and production.

The general workflow is:

1. Developers submit application changes.
2. The pipeline builds and deploys the application to staging.
3. AWS Continuum evaluates the deployed changes.
4. The pipeline receives the security assessment.
5. Production promotion depends on the configured security policy.

Testing is performed within AWS rather than directly on the CI/CD runner.

### 4.1. Security Gate

Organizations can configure the severity of findings that prevent production deployment.

For example, a HIGH threshold rejects HIGH and CRITICAL findings while allowing lower-severity findings to be reported.

### 4.2. Understanding the Pipeline Result

A pipeline failure should be investigated before determining its underlying cause.

A confirmed security finding, an unsupported testing scope, and an operational failure represent different situations and require different responses.

## 5. Change-Based Scoping

The integration compares the current deployment commit (Head) with an earlier accepted commit (Base).

The resulting assessment produces one of three scope decisions.

| Scope Decision | Interpretation |
| --- | --- |
| In Scope | Relevant application changes require security assessment. |
| Scoped Out | No relevant attack-surface modification requires testing. |
| Scope Conflict | Changes are outside the authorized testing boundary. |

This distinction helps teams avoid treating an untested change as evidence of application security.

## 6. Integrating AWS Continuum into CI/CD

### 6.1. Configure the Penetration Test

Prepare the authorized application domain, testing credentials, and network boundaries.

Enable CI/CD integration for the existing test and identify the corresponding Agent Space ID and Penetration Test ID.

The source repository must also be connected to the service.

### 6.2. Configure IAM and OIDC Authentication

Create an IAM identity provider and an appropriately restricted role for the deployment workflow.

Two policies are particularly important:

- **Trust Policy:** Determines which workflow identities may assume the role.
- **Permissions Policy:** Determines which AWS operations the assumed role may perform.

AWS STS provides temporary credentials for the authorized workflow.

### 6.3. Add the Security Gate to the Pipeline

Organize the GitHub Actions workflow into three dependent jobs:

| Job | Responsibility |
| --- | --- |
| deploy | Deploy the application to staging. |
| security-pentest | Request and evaluate the security assessment. |
| deploy-prod | Promote the application after successful validation. |

The production job uses the `needs` dependency to wait for the security job.

A dry run should be performed before relying on the integration. This verifies the authentication, AWS Region, and repository configuration without initiating the penetration test.

## 7. Rolling Out the Gate: Report-only and Block Modes

Introducing a new security control requires balancing security requirements with development continuity.

### 7.1. Report-only Mode

Set `severity-threshold` to `NONE` to collect findings without blocking deployment based on their severity.

This approach allows teams to evaluate the integration before enforcing stricter policies.

### 7.2. Block Mode

Once the team is ready to enforce the security policy, configure an appropriate threshold, such as `HIGH`.

Three settings govern different outcomes:

| Configuration | Responsibility |
| --- | --- |
| severity-threshold | Controls the response to security findings. |
| on-scope-conflict | Controls the response to untested, out-of-scope changes. |
| fail-on-infrastructure-error | Controls the response to operational failures. |

These settings operate independently.

### 7.3. Important Baseline Consideration

Successful report-only runs can update the recorded commit baseline.

Increasing the severity threshold later does not automatically reassess previously accepted changes.

If an earlier range requires reassessment, explicitly configure the relevant `base-commit-sha` and `head-commit-sha` values.

## 8. Practical Security Considerations

Organizations should establish clear responsibilities for reviewing security findings and maintaining the deployment workflow.

Important recommendations include:

- Introduce blocking policies gradually.
- Use short-lived credentials and restrict IAM permissions.
- Investigate changes that exceed the authorized testing scope.
- Require successful validation when security approval is mandatory.
- Restrict unauthorized changes to workflow configurations.
- Pin trusted integration versions.
- Keep sensitive authentication information out of pipeline logs.

These measures help protect the security validation process itself.

## 9. Conclusion

AWS Continuum demonstrates how security assessment can become part of everyday software delivery.

Rather than treating penetration testing exclusively as a separate periodic activity, organizations can incorporate targeted validation into their deployment processes.

This approach supports DevSecOps by connecting development, security, and operational responsibilities.

However, continuous penetration testing should complement existing application security controls, broader security assessments, and human oversight rather than replace them.

## References

1. [AWS Security Blog – Penetration Testing Every Deployment with AWS Continuum](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/)
2. [AWS Documentation – Run Penetration Tests from Your CI/CD Pipeline](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html)
3. [AWS Documentation – GitHub Actions Integration Tutorial](https://docs.aws.amazon.com/securityagent/latest/userguide/sample-cicd-github.html)