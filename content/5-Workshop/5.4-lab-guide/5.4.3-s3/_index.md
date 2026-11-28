---
title: "Create S3 buckets"
weight: 3
chapter: false
pre: "<b>5.4.3.</b> "
---

Create a general-purpose bucket `phishing-raw-uploads-<ACCOUNT_ID>` in Singapore. Replace the placeholder with your account ID or another globally unique suffix. Disable ACLs and versioning, keep public access blocked, and use SSE-S3 encryption.

In Permissions → CORS, configure the local frontend origin:

```json
[{"AllowedHeaders":["*"],"AllowedMethods":["PUT"],"AllowedOrigins":["http://localhost:8000"],"ExposeHeaders":["ETag"],"MaxAgeSeconds":300}]
```

Optionally create `phishing-audit-logs-<ACCOUNT_ID>` with the same private storage settings. Add lifecycle expiration rules for `uploads/` and `logs/` according to your retention requirements. Do not make uploaded files public.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.3-s3/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
