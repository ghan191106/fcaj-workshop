---
title: "Configure API Gateway"
weight: 7
chapter: false
pre: "<b>5.4.7.</b> "
---

In API Gateway, create an HTTP API named `PhishingDetectionAPI`. Add Lambda integrations and define these routes using payload format 2.0:

| Method | Path | Integration |
|---|---|---|
| POST | /scan | IngestLambda |
| GET | /scan/{job_id} | StatusLambda |

Use the `$default` stage with automatic deployment. Enable CORS with origin `http://localhost:8000`, methods GET, POST and OPTIONS, and header `content-type`. Configure throttling (e.g. rate 10, burst 20) for the lab. Copy the Invoke URL without a trailing slash.

The sample API is unauthenticated; do not expose it as a production endpoint. Add authentication and abuse controls before public deployment.

```powershell
$base = "https://<api-id>.execute-api.ap-southeast-1.amazonaws.com"
Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" -Body '{"type":"link","payload":"https://example.com"}'
```

Expect a job identifier or eligible cached result.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.7-api-gateway/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
