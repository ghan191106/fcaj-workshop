---
title: "Deploy Lambda functions"
weight: 6
chapter: false
pre: "<b>5.4.6.</b> "
---

Create four functions in Lambda using Python 3.12, arm64, and the corresponding existing IAM roles.

| Function | Role | Timeout | Memory |
|---|---|---:|---:|
| IngestLambda | PhishingIngestLambdaRole | 10 s | Default |
| StatusLambda | PhishingStatusLambdaRole | 10 s | Default |
| FastDetectWorker | PhishingFastWorkerRole | 45 s | 512 MB |
| FileDetectWorker | PhishingFileWorkerRole | 90 s | 1024 MB |

For IngestLambda and StatusLambda, paste the matching source file into `lambda_function.py`, deploy and keep handler `lambda_function.lambda_handler`. For the two workers, upload `dist/detect-workers.zip`, set handlers `fast_detect_worker.lambda_handler` and `file_detect_worker.lambda_handler`. Set file worker ephemeral storage to 1024 MB.

## Environment variables

| Key | Value | Function |
|---|---|---|
| JOBS_TABLE | PhishingScanJobs | All |
| CACHE_TABLE | PhishingScanCache | Ingest and workers |
| FAST_QUEUE_NAME | phishing-fast-queue | Ingest |
| FILE_QUEUE_NAME | phishing-file-queue | Ingest |
| RAW_BUCKET | actual upload bucket | Ingest |
| REPORTS_BUCKET | actual audit bucket | Workers, optional |
| VT_UPLOAD_UNKNOWN_FILES | false | File worker |

The last setting deliberately disables uploading unknown file content to a third party. Configure optional credentials in the next section. Add the matching SQS trigger to each worker with batch size 1. Verify the trigger is enabled and inspect CloudWatch logs after a test invocation.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.6-lambda/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
