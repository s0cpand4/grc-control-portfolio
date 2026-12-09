
# NIST CSF 2.0 Risk Assessment & Vulnerability Management Lab

## 📌 Objective
Conduct a security assessment of a Windows Server 2022 home lab using Tenable Nessus Essentials, translating raw technical vulnerabilities into business risks aligned with the NIST Cybersecurity Framework (CSF) 2.0.

## 🛠️ Environment & Frameworks
- **Frameworks Applied:** NIST CSF 2.0, CVSS v3
- **Tools Used:** Tenable Nessus Essentials, Windows Server 2022, VMware
- **Target Asset:** Windows Server (Virtual Machine)

## 📁 Key Artifacts
- `01_Asset_Inventory`: Identified and categorized 3 core lab assets.
- `02_CSF_Assessment`: Scored 5 core controls across NIST functions; identified a 40% maturity gap specifically in patching and MFA.
- `03_Risk_Register`: Logged 4 critical/high risks based on Nessus findings using a Likelihood x Impact scoring matrix.
- `04_Remediation_Evidence`: Successfully patched an outdated application and re-scanned the server to verify the vulnerability was closed.

## 📈 Outcome
Translated 72 raw technical vulnerabilities from an authenticated Nessus scan into 4 actionable business risks. Executed the full GRC lifecycle: Assess -> Identify Risk -> Remediate -> Verify.
