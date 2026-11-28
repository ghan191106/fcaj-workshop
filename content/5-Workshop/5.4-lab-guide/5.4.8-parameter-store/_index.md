---
title: "Configure Parameter Store"
weight: 8
chapter: false
pre: "<b>5.4.8.</b> "
---

This step is optional. Open Systems Manager → Parameter Store in Singapore. Create Standard SecureString parameters for credentials you are authorized to use:

- `/phishing/VT_API_KEY`
- `/phishing/GSB_API_KEY`
- `/phishing/ABUSECH_AUTH_KEY`
- `/phishing/VT_BACKUP_API_KEYS` (optional; use only within provider terms)

Use the AWS-managed SSM key or a correctly configured customer key. Grant both worker roles permission to read the required parameters, as described in the IAM section. Set `SSM_PREFIX=/phishing` on both workers and remove duplicate plaintext key environment variables, since the application checks environment variables first. Refresh execution environments after rotating credentials. Never include secret values in screenshots or source control.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.8-parameter-store/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
