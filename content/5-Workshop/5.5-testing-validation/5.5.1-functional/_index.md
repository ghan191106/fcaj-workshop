---
title: "Functional testing"
weight: 1
chapter: false
pre: "<b>5.5.1.</b> "
---

Use the frontend to submit a controlled test URL such as `https://example.com`, the email fixtures in `backend/samples`, and harmless local files. Avoid submitting sensitive documents or visiting unknown URLs manually.

```powershell
Set-Content -Path note.txt -Value 'Workshop test note' -Encoding ascii
Set-Content -Path disguised.pdf -Value 'MZ inert test data, not executable code' -Encoding ascii
```

| Input | Expected classification or behavior |
|---|---|
| example.com | Typically SAFE |
| email_binh_thuong.txt | Typically SAFE |
| email_lua_dao.txt | Typically DANGEROUS |
| note.txt | Typically SAFE |
| disguised.pdf | Extension/signature mismatch finding |

Actual scores and confidence depend on current intelligence and detector behavior. Verify reasons rather than claiming a fixed score. Use the following bounded polling example to test the API directly:

```powershell
$job = Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" -Body '{"type":"link","payload":"https://example.com"}'
for ($i=0; $i -lt 30; $i++) {
  $r = Invoke-RestMethod -Uri "$base/scan/$($job.job_id)"
  if ($r.status -eq 'COMPLETED') { $r.result; break }
  Start-Sleep -Seconds 2
}
```

For a file request, submit its name, PUT the harmless file to the returned `upload_url` using `application/octet-stream`, then poll the job. Capture your own screenshots of actual results.


![Configuration illustration](diagram.svg)

*Figure: Original configuration illustration; not evidence of a completed deployment.*


---
Reference: [Team workshop](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.5-testing-validation/5.5.1-functional/) · [Project repository](https://github.com/thgdoge/AWS-Phishing-Detection).
