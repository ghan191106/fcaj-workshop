---
title: "Run the web frontend"
weight: 9
chapter: false
pre: "<b>5.4.9.</b> "
---

Open `frontend/js/config.js` and set `API_BASE` to your API Invoke URL. Preserve the other settings. From the repository root:

```powershell
cd frontend
python -m http.server 8000
```

Visit `http://localhost:8000/index.html`. Use the exact origin configured for CORS. The interface accepts URLs (2048 characters), email content (20,000 characters) and files (10 MB). It polls for results every two seconds. If requests fail, inspect browser Network and Console panels, then check the API and worker logs.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.9-frontend/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
