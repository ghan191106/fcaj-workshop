---
title: "Prepare the source code"
weight: 1
chapter: false
pre: "<b>5.4.1.</b> "
---

From the cloned repository, open the backend folder and run the local checks.

```powershell
cd backend
python -m unittest discover -s tests -t .
python build_zip.py
```

Confirm the final test status is `OK`. Inspect `dist/detect-workers.zip`; the worker modules and shared packages must be at the archive root. Keep `ingest_lambda.py` and `status_lambda.py` for the API functions. Do not upload credentials with the archive.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.1-source/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
