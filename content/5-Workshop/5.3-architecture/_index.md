---
title: "Architecture and data flow"
weight: 3
chapter: false
pre: "<b>5.3.</b> "
---

The API acknowledges submissions independently of the detection workload. A job identifier connects the client to its eventual assessment. Lightweight inputs and files are handled by separate workers.

## Processing sequence

1. The ingestion Lambda validates the request and checks for a reusable result.
2. On a cache miss it records a pending job and sends a message to the appropriate queue.
3. For file jobs, the browser uploads directly to private S3 using the signed URL.
4. The worker evaluates indicators and updates the job with its score and explanations.
5. The client polls the status endpoint approximately every two seconds.

Jobs transition from `PENDING` to `PROCESSING` to `COMPLETED`. Analysis errors may complete with `SCAN ERROR`; they are not cacheable. Duplicate SQS messages must be handled safely. CloudWatch records diagnostic logs.

File analysis uses hashes and structural checks; ClamAV requires a separately available executable. PDF report export is not implemented in the current main source.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*



