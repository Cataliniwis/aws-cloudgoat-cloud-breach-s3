# ☁️ AWS Pentesting: S3 Breach from Exposed Credentials (CloudGoat `cloud_breach_s3`)

[![AWS](https://img.shields.io/badge/AWS-S3_·_IAM_·_STS-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![CloudGoat](https://img.shields.io/badge/Rhino-CloudGoat-8B0000)](https://github.com/RhinoSecurityLabs/cloudgoat)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![OWASP ZAP](https://img.shields.io/badge/OWASP-ZAP-00549E?logo=owasp&logoColor=white)](https://www.zaproxy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

> **Cloud pentesting** lab that starts from **nothing but a public URL** — no credentials, no prior information. The attack thread: AWS credentials **embedded in the client-side JavaScript** → access to a misconfigured **S3 bucket** → reading of sensitive files and a *flag*.

---

## 📋 Table of contents

- [Scenario](#-scenario)
- [Attack chain](#️-attack-chain)
- [Tools](#️-tools)
- [Findings](#-findings)
- [Remediation recommendations](#️-remediation-recommendations)
- [Repository structure](#-repository-structure)
- [Lessons learned](#-lessons-learned)
- [Author](#-author)

---

## 🎯 Scenario

Starting point: an Internet-facing **corporate web application**. The goal was to identify and exploit weaknesses in an **AWS** environment starting from scratch, and to reproduce CloudGoat's `cloud_breach_s3` scenario, which simulates a breach caused by misconfigurations in S3 and in identity management (IAM).

---

## ⚔️ Attack chain

```mermaid
flowchart TD
    A[Public URL<br/>web application] --> B[Client-side inspection<br/>Burp Suite · .js file]
    B --> C[AWS credentials<br/>embedded in the JavaScript]
    C --> D[AWS CLI profile<br/>sts get-caller-identity = valid]
    D --> E[S3 bucket<br/>aws s3 ls = read access]
    E --> F[Recursive enumeration<br/>sensitive files + web shells + PDFs]
    F --> G[File download<br/>reading the flag]
```

| Phase | Action | Result |
|---|---|---|
| 1. Reconnaissance | Review of the site and its JavaScript resources with Burp Suite | A `.js` file with secrets is found |
| 2. Secret exposure | Reading the client-side script | AWS Access Key, Secret Key, bucket name and region |
| 3. Validation | AWS CLI profile + `sts get-caller-identity` | The credentials are valid and operational |
| 4. S3 access | `aws s3 ls` on the bucket | Contents listed (overly permissive IAM) |
| 5. Enumeration | `aws s3 ls --recursive` | Config files, *web shells* (`cmd.php`, `shell.php`), PDFs and `secret.txt` |
| 6. Impact | File download | Reading the *flag* → confidentiality compromised |
| 7. Dynamic analysis | OWASP ZAP as a proxy | HTTP traffic and alerts (forms, password fields, scripts) |

> The scenario also included listing CloudGoat scenarios (`cloudgoat list`), creating `cloud_breach_s3`, and validating the configured AWS profiles (`aws sts get-caller-identity` on each one).

📄 Commands with generic values in [`docs/comandos.md`](./docs/comandos.md).

---

## 🛠️ Tools

| Tool | Use |
|---|---|
| **Burp Suite** | Inspection of client-side resources |
| **AWS CLI v2** | Credential validation and S3 access |
| **CloudGoat** | Deployment of the `cloud_breach_s3` scenario |
| **OWASP ZAP** | Dynamic HTTP traffic analysis |
| **Kali Linux** | Attacker machine |

---

## 🚨 Findings

| # | Finding | Severity | Impact |
|---|---|---|---|
| 1 | **AWS credentials in client-side JavaScript** | 🔴 Critical | Any visitor obtains valid account keys |
| 2 | **Readable S3 bucket** with low-privilege credentials | 🔴 Critical | Leak of internal files, PDFs and *web shells* |
| 3 | **Stored web shells** in the bucket (`cmd.php`, `shell.php`, `readflag.php`) | 🟠 High | Risk of remote command execution if served in production |
| 4 | Lab material and test files left in the environment | 🟡 Medium | Exposure of support information |

---

## 🛡️ Remediation recommendations

- **Never** put credentials in client-side code. Immediately rotate any exposed key.
- Use **IAM roles** and **AWS Secrets Manager** instead of static keys.
- Apply **least privilege** in IAM policies (restrict `s3:ListBucket` and `s3:GetObject` to the minimum needed).
- **Block Public Access** at the account and bucket level; review policies and ACLs.
- **Audit** the buckets (remove web shells and test files) and enable CloudTrail + GuardDuty.

---

## 📁 Repository structure

```
.
├── README.md
├── LICENSE
└── docs/
    └── comandos.md    # Credential validation and S3 enumeration (generic values)
```

---

## 💡 Lessons learned

- ✅ **Client-side code is public by definition.** Any secret that reaches the browser is considered compromised.
- ✅ **A single S3 misconfiguration is enough for a breach**, without exploiting any software.
- ✅ **Reconnaissance → validation → enumeration → impact:** the methodology works even starting from just a URL.
- ✅ **Rotating credentials** is the first step after an exposure; the rest are root-cause measures.

---

## 👩‍💻 Author

**Catalina Rebolledo Rojas** · [@Cataliniwis](https://github.com/Cataliniwis)

*Red Team Diploma* · 2025

---

## 📄 License

This project is distributed under the MIT License. See [LICENSE](./LICENSE).

---

> ⚠️ **Disclaimer:** academic lab (CloudGoat + certification environment) in my own account. Credentials, account IDs, URLs, bucket names and *flags* were omitted or replaced. **Do not apply these techniques to infrastructure without authorization.**
