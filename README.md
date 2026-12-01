<div align="center">

# 🔐 Week 4 – Web Application Penetration Testing

**NetworkWalks Cybersecurity & Penetration Testing Internship | Batch B084**

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Kali%20Linux-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Burp%20Suite-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Batch%20B084-404040?style=flat-square&labelColor=C00000" />
</p>

---

## 📌 Project overview

This repository documents my Week 4 practical assessment of the Mediroza General Hospital training scenario. The exercise covered domain reconnaissance, DNS investigation, web fingerprinting, HTTP analysis, Burp Suite mapping, authentication testing and document password auditing. The results are based on my supplied Week 4 results document, not a new assessment.

## 🎯 Objectives

- Gather domain and DNS information.
- Identify web technologies and inspect HTTP responses.
- Map application requests and authentication behavior using Burp Suite.
- Evaluate document password protection in the training exercise.
- Document observed outcomes and recommend defensive improvements.

## ⚙️ Tools and environment

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| WHOIS | Registration information |
| WhatWeb | Technology fingerprinting |
| NSLookup | DNS resolution |
| cURL | HTTP response inspection |
| Wafw00f | WAF identification |
| DNSRecon | DNS enumeration |
| Burp Suite | HTTP inspection and application mapping |
| Hash Calculator / Password Cracker | Training document password auditing |

---

## 🔎 Practical results

### 1. WHOIS reconnaissance

Reviewed domain registration, registrar and name-server information. Registration data provides context, not proof of a vulnerability.

![](Whois_medirozahospital.png)

### 2. WHOIS second capture

The second WHOIS capture repeats the first in the supplied document.

![](Whois_medirozahospital.png)

### 3. WhatWeb fingerprinting

Reviewed web technology fingerprints and HTTP response information; LiteSpeed appears in the output.

![](whatweb-medirozahospital.png)

### 4. NSLookup DNS investigation

Reviewed domain resolution and returned address information.

![](nslookup-medirozahospital.png)

### 5. cURL HTTP header analysis

Inspected response headers and redirect behavior to assess transport and web configuration.

![](Curl-I-L-medirozahospital.png)

### 6. Wafw00f detection

Performed a firewall identification check. The output alone does not establish the effectiveness or absence of a WAF.

![](wafw00f-medirozahospital.png)

### 7. DNSRecon enumeration

Reviewed DNS infrastructure and service records. DNS enumeration is not evidence of compromise.

![](dnsrecon-d-medirozahospital.png)

### 8. Burp Suite request inspection

Examined captured HTTP requests to understand application communication.
![](Burpsuite-Patient-Activities.png)

### 9. Burp Suite target mapping

![](Patient-Mediroza-Hospital-Send.png)

### 10. Patient login assessment
![](Patient-Medirozahospital-Logins.png)

### 11. Authentication bypass assessment
![](Patient-Medirozahospital-Login.png)

The source labels the result as authentication bypass and shows the patient portal displaying three pathology report entries after the login assessment (page 4). This indicates a potential authentication control failure. The results document alone does not establish the exact server-side cause.

### 12. Hash calculator and password auditing
![](Patient-Password-Cracked1.png)
![](Patient-Password-Cracked2.png)
![](Unsuccessful-Patient-Password-Cracked3.png)
![](Patient-Password-Cracked3.png)

### 13. Password-protected document identification result: cracked
Pages 4–5 show three password prompts, confirming that the training documents required passwords to open.

The hash calculator interface is shown on page 6. The subsequent captures document two successful password recovery results, one unsuccessful dictionary attempt and additional terminal activity.

| Training document | Observed result | Source page |
|---|---|---|
| 1 | Successful password audit; opened document shown | 6 |
| 2 | Successful password audit; opened document shown | 7 |
| 3 | Unsuccessful dictionary attempt followed by an opened document; exact recovery method not established | 8 |

The two successful results demonstrate the risk of predictable passwords. An unsuccessful dictionary attempt does not establish that a password is strong.

---

## 🛡️ Findings and recommendations

| Observation | Potential impact | Recommended action |
|---|---|---|
| Authentication bypass reported | Unauthorized access to restricted records | Review authentication logic, use parameterized queries where applicable, and enforce server-side authorization |
| Predictable document passwords | Reduced document confidentiality | Use unique randomly generated passwords and secure delivery |
| Technology and HTTP metadata visible | Infrastructure disclosure | Review unnecessary disclosure and security header consistency |
| WAF identification attempt | Protection effectiveness not established | Validate WAF configuration and monitoring independently |

These are qualitative interpretations and recommendations, not independently verified vulnerabilities or calculated CVSS scores. No salary or shareholder exposure is claimed.

## 🚨 Vulnerability Findings and Risk Assessment

The following qualitative ratings are based on the observed training results. They are not calculated CVSS scores. Potential findings require validation before being treated as confirmed vulnerabilities.

| Severity | Color code | Meaning |
|---|---|---|
| ![High](https://img.shields.io/badge/RISK-HIGH-D32F2F) |Significant potential impact |
| ![Medium](https://img.shields.io/badge/RISK-MEDIUM-F59E0B) |Security weakness or control gap requiring review |
| ![Low](https://img.shields.io/badge/RISK-LOW-2E7D32) | Limited impact or hardening opportunity |

### Findings register

| ID | Finding | Risk | Evidence and potential impact | Recommendation |
|---|---|---|---|---|
| W4-01 | Apparent authentication bypass | ![High](https://img.shields.io/badge/HIGH-D32F2F) | Page 4 shows restricted portal access alongside authentication testing. Unauthorized access may result; SQL injection is a suspected, not confirmed, cause. | Review authentication logic, use prepared statements and parameterized queries, and test access controls. |
| W4-02 | Potential unauthorized document exposure | ![High](https://img.shields.io/badge/HIGH-D32F2F) | Pages 4–5 show three protected report entries and password prompts. Access to confidential documents may be possible following authentication failure. | Enforce per-document server-side authorization and audit downloads. |
| W4-03 | Predictable PDF passwords | ![High](https://img.shields.io/badge/HIGH-D32F2F) | Pages 6–7 show two successful password recovery results and opened documents. Page 8 shows an unsuccessful attempt followed by an opened third document. | Use unique, randomly generated passwords, modern encryption and secure password delivery. |
| W4-04 | DMARC monitoring-only policy | ![Medium](https://img.shields.io/badge/MEDIUM-F59E0B) | DNSRecon output shows a monitoring-only policy. Spoofed messages may not be rejected based on DMARC alone. | Validate SPF and DKIM alignment, monitor reports and gradually move to enforcement. |
| W4-05 | HTTP security header consistency | ![Medium](https://img.shields.io/badge/MEDIUM-F59E0B) | cURL and Burp captures show differing response metadata. Some protective headers are present; inconsistent protection is not established. | Review headers across application routes and infrastructure layers; validate HSTS and CSP where appropriate. |
| W4-06 | Technology version disclosure | ![Low](https://img.shields.io/badge/LOW-2E7D32) | WhatWeb and Burp captures reveal technology identifiers. This may assist reconnaissance but does not establish exploitation. | Minimize unnecessary version disclosure and maintain patch management. |

### Risk summary

| Risk | Count |
|---|---:|
| ![High](https://img.shields.io/badge/HIGH-D32F2F) | 3 |
| ![Medium](https://img.shields.io/badge/MEDIUM-F59E0B) | 2 |
| ![Low](https://img.shields.io/badge/LOW-2E7D32) | 1 |
| **Total qualitative findings and review items** | **6** |

### Detailed recommendations and remediation plan

| Priority | Recommended action | Suggested owner | Proposed timeline | Validation criteria |
|---|---|---|---|---|
| P1 | Investigate authentication bypass and correct unsafe query handling | Application development | 24–48 hours | Invalid credentials cannot establish authenticated sessions |
| P1 | Restrict access to confidential documents | Application development / security | 24–48 hours | Users can access only their authorized records |
| P1 | Replace predictable document passwords and review access logs | Information security | 7 days | Unique strong passwords and reviewed download events |
| P2 | Improve email authentication policy | Email administrator | 30 days | Legitimate senders aligned before DMARC enforcement |
| P2 | Review HTTP security headers and WAF configuration | Infrastructure / security | 14–30 days | Consistent appropriate headers and validated WAF controls |
| P3 | Reduce unnecessary technology disclosure and review patches | Infrastructure | 30 days | Unnecessary version metadata removed and patch status reviewed |
| P3 | Conduct authorized remediation retesting | Security assurance | After remediation | Findings closed only with documented verification |

**Assessment limitations:** WAF effectiveness, DNSSEC status, the precise authentication bypass root cause and the third document's password recovery method are not established. Employee salary and shareholder exposure were not verified. The timelines and risk ratings are proposed analyst judgments, not client-approved commitments.

---

## 💡 What I learned

I developed practical skills in domain reconnaissance, DNS enumeration, HTTP analysis, web technology identification, Burp Suite request inspection, application mapping, authentication security, password auditing and evidence-based reporting. I learned that document protection complements, but cannot replace, effective access control.

## 🔐 Ethical use and evidence handling

This project is for authorized educational testing only. The public repository excludes actual PDFs, patient-record screenshots, recovered credentials, hashes and request captures that may contain session information. The original results document remains the private evidence source. Seven original reconnaissance screenshots are included, including the repeated WHOIS capture.

## 👤 Author

**Lamidi Olatunji Micheal Eleshin**  
Cybersecurity & Penetration Testing Intern — NetworkWalks | B084

## 📌 Project information

**Week:** 04 | **Project:** Web Application Penetration Testing | **Source:** Week 4 Result Resport(3).docx

