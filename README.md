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

![WHOIS reconnaissance](evidence/01.png)

### 2. WHOIS second capture

The second WHOIS capture repeats the first in the supplied document.

![WHOIS second capture](evidence/02.png)

### 3. WhatWeb fingerprinting

Reviewed web technology fingerprints and HTTP response information; LiteSpeed appears in the output.

![WhatWeb fingerprinting](evidence/03.png)

### 4. NSLookup DNS investigation

Reviewed domain resolution and returned address information.

![NSLookup DNS investigation](evidence/04.png)

### 5. cURL HTTP header analysis

Inspected response headers and redirect behavior to assess transport and web configuration.

![cURL HTTP header analysis](evidence/05.png)

### 6. Wafw00f detection

Performed a firewall identification check. The output alone does not establish the effectiveness or absence of a WAF.

![Wafw00f detection](evidence/06.png)

### 7. DNSRecon enumeration

Reviewed DNS infrastructure and service records. DNS enumeration is not evidence of compromise.

![DNSRecon enumeration](evidence/07.png)

### 8. Burp Suite request inspection

Examined captured HTTP requests to understand application communication.

### 9. Burp Suite target mapping

Reviewed the target site map and request/response information.

### 10. Patient login assessment

Examined the patient login interface and associated traffic.

### 11. Authentication bypass assessment

The source labels the result as authentication bypass and shows the patient portal displaying three pathology report entries after the login assessment (page 4). This indicates a potential authentication control failure. The exact server-side cause is not established by the results document alone.

### 12. Password-protected document identification

Three password prompts are shown on pages 4–5, confirming that the training documents required passwords to open.

### 13. Hash calculator and password auditing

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

## 💡 What I learned

I developed practical skills in domain reconnaissance, DNS enumeration, HTTP analysis, web technology identification, Burp Suite request inspection, application mapping, authentication security, password auditing and evidence-based reporting. I learned that document protection complements, but cannot replace, effective access control.

## 🔐 Ethical use and evidence handling

This project is for authorized educational testing only. The public repository excludes actual PDFs, patient-record screenshots, recovered credentials, hashes and request captures that may contain session information. The original results document remains the private evidence source. Seven original reconnaissance screenshots are included, including the repeated WHOIS capture.

## 👤 Author

**Lamidi Olatunji Micheal Eleshin**  
Cybersecurity & Penetration Testing Intern — NetworkWalks | B084

## 📌 Project information

**Week:** 04 | **Project:** Web Application Penetration Testing | **Source:** Week 4 Result Resport(3).docx

