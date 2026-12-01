<div align="center">

# 🔐 Week 4 – Web Application Penetration Testing

**Black-box vulnerability assessment | Mediroza General Hospital – Fictional Training Scenario**

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/NetworkWalks-B084-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Week-04-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Kali-Linux-404040?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Burp-Suite-E87500?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/OWASP-Web%20Security-C00000?style=flat-square" />
  <img src="https://img.shields.io/badge/PDF-Password%20Auditing-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ethical-Hacking-C00000?style=flat-square" />
  <img src="https://img.shields.io/badge/GitHub-Portfolio-404040?style=flat-square&logo=github" />
</p>

---

## 📌 Project Overview

This repository documents my Week 4 practical assessment during the NetworkWalks Cybersecurity & Penetration Testing Internship. I examined a fictional healthcare application using black-box reconnaissance, web technology fingerprinting, HTTP analysis, application mapping, authentication testing and PDF password auditing.

The exercise documented SQL injection-related authentication bypass and subsequent access to the patient portal. Three protected pathology reports were displayed after document access testing. Two password recovery successes were explicitly recorded; the exact recovery method for the third report remains unverified.

**Overall risk:** Critical (qualitative training assessment). Confidentiality was the principal concern; integrity and availability compromise were not demonstrated.

## 🎯 Objectives

- Establish domain registration and DNS context.
- Identify observable application and server technologies.
- Inspect HTTP responses, redirects and security headers.
- Evaluate WAF identification results.
- Map application routes and assess authentication controls.
- Evaluate document password protection in the assigned exercise.
- Classify findings, document evidence and recommend remediation.

## ⚙️ Assessment Environment

| Component | Configuration |
|---|---|
| Security OS | Kali Linux |
| Hypervisor | VMware (as stated in the Week 4 report) |
| Network | NAT |
| Assessment | Black-box web application testing |
| Target | Mediroza General Hospital (fictional training scenario) |
| Program | NetworkWalks Cybersecurity & Penetration Testing |
| Batch | B084 |
| Report date | December 1, 2026 |

## 🛡️ Scope and Ethical Use

Only the assigned training application was in scope. Third-party mail and hosting infrastructure was excluded. The source report states that the tutor approved the exercise screenshots. This public portfolio edition summarizes results without publishing authentication secrets, recovered passwords, hashes or patient-level records. Original detailed evidence belongs in the tutor submission.

## 🧰 Tools Used

| Tool | Purpose |
|---|---|
| WHOIS | Domain registration review |
| WhatWeb | Web technology fingerprinting |
| NSLookup | DNS resolution |
| cURL | HTTP header and redirect inspection |
| Wafw00f | WAF identification |
| DNSRecon | DNS record enumeration |
| Burp Suite | Application mapping and request/response analysis |
| NetworkWalks Hash Calculator | PDF hash analysis |
| NetworkWalks Password Cracker | Training password auditing |
| PDF reader | Document access verification |

---

# 🪜 M1 – Reconnaissance and Application Mapping

## Step 1. WHOIS domain registration

Registration and registrar context was established through two captures.

![E-01 – WHOIS domain registration](evidence/E-01.jpeg)

*Evidence E-01.*

![E-02 – WHOIS domain registration](evidence/E-02.jpeg)

*Evidence E-02.*

---

## Step 2. WhatWeb fingerprinting

LiteSpeed was identified; one HTTPS fingerprinting request returned HTTP 403.

![E-03 – WhatWeb fingerprinting](evidence/E-03.jpeg)

*Evidence E-03.*

---

## Step 3. DNS resolution

A, MX, TXT and NS records were reviewed for infrastructure context.

![E-04 – DNS resolution](evidence/E-04.jpeg)

*Evidence E-04.*

---

## Step 4. HTTP headers and redirects

HTTP redirected to HTTPS. Some recommended headers were absent in one capture while other captures showed defensive headers. Consistency requires review.

![E-05 – HTTP headers and redirects](evidence/E-05.jpeg)

*Evidence E-05.*

---

## Step 5. WAF identification

Results varied between runs. WAF presence and effectiveness remain inconclusive.

![E-06 – WAF identification](evidence/E-06.jpeg)

*Evidence E-06.*

---

## Step 6. DNS enumeration

Mail and service records were observed for context only. Third-party systems were not tested.

![E-07 – DNS enumeration](evidence/E-07.jpeg)

*Evidence E-07.*

---

## Step 7. Burp Suite site mapping

Public routes and patient/staff login areas were mapped.

![E-08 – Burp Suite site mapping](evidence/E-08.jpeg)

*Evidence E-08.*

---

## Step 8. Authentication assessment

The source documents a database error during input testing and a subsequent redirect without a valid password. Three pathology reports became visible in the portal. This supports F-01; it is not a separate IDOR finding. Detailed evidence E-09–E-12 and R-08–R-11 remains in the tutor report.

---

# 🔑 M2 – PDF Password Auditing and Data Extraction

Three downloaded training documents presented password prompts. The exercise used the NetworkWalks Hash Calculator and Password Cracker to assess document protection. Two explicit recovery successes demonstrated predictable passwords. A separate dictionary attempt failed; this does not establish strong encryption. All three reports were subsequently displayed.

![Protected PDF 2](evidence/R-13.jpeg)

![Protected PDF 3](evidence/R-14.jpeg)

| Document | Evidence in tutor report | Outcome |
|---|---|---|
| Report 1 | R-12, R-16, R-17 | Recovery success and opened report shown |
| Report 2 | R-13, R-18, R-19 | Recovery success and opened report shown |
| Report 3 | R-14, R-20–R-22 | Opened report shown; exact recovery method unverified |

# 📊 M3 – Critical Organizational Data Exposure

Employee salary and shareholder information were not verified by the supplied evidence. No independent IDOR or server-side data extraction is claimed.

# 📝 M4 – Professional Penetration Testing Report

## Vulnerability Findings and Risk Assessment

| ID | Severity | Finding | Potential impact |
|---|---|---|---|
| F-01 | 🔴 Critical | SQL injection-related authentication bypass | Unauthorized access to patient records |
| F-02 | 🟠 High | Weak PDF passwords | Reduced document confidentiality |
| F-03 | 🟡 Medium | DMARC monitoring-only policy | Spoofing protection requires review |
| F-04 | 🔵 Low | Technology disclosure and inconsistent security headers | Increased information exposure and hardening gaps |

Severity is qualitative, not a calculated CVSS score. The root cause of F-01 should be confirmed by code review. WAF detection is inconclusive.

## 🔧 Remediation and Retesting

| Priority | Recommended action | Verification |
|---|---|---|
| Immediate | Parameterized database queries | Invalid credentials cannot establish a session |
| Immediate | Server-side authorization on every record and download | Unauthorized requests are denied |
| High | Unique randomly generated document passwords and secure distribution | Document protection validated |
| High | Strong session handling, monitoring and appropriate MFA | Authentication controls retested |
| Medium | Consistent security headers and reduced version disclosure | Review responses across routes |
| Medium | Validate SPF, DKIM and DMARC before enforcement | Confirm legitimate mail alignment |

## 📋 Milestone Results

| Milestone | Status |
|---|---|
| M1 – Reconnaissance and initial access | Documented |
| M2 – PDF password auditing | Three opened reports; two explicit recovery successes |
| M3 – Salary and shareholder exposure | Not verified |
| M4 – Professional report | Prepared |

## 🐞 Challenges and Lessons

- Inconsistent WAF identification and HTTP responses required cautious interpretation.
- An unsuccessful dictionary attempt demonstrated the limits of a selected candidate list.
- The third opened document did not establish its exact recovery method.
- Portal access following authentication bypass must not be double-counted as an independent IDOR finding.

## 🏥 Healthcare Security and Compliance

The exercise illustrates confidentiality, least privilege, defense in depth and secure development. Relevant frameworks include OWASP, ISO/IEC 27001, NIST CSF and CIS Controls. HIPAA and POPIA applicability depends on actual jurisdiction and operations; no compliance violation is established.

## 💡 What I Learned

Through this project, I developed practical skills in domain reconnaissance, DNS enumeration, HTTP analysis, Burp Suite application mapping, authentication testing, PDF password auditing, evidence interpretation, risk classification and remediation reporting. I learned that document encryption cannot substitute for robust application authorization and that professional reporting must distinguish verified outcomes from assumptions.

## 📁 Evidence Register

The source report contains E-01–E-12 and R-01–R-22. Selected original screenshots are included in `evidence/`; the remaining screenshots are referenced by ID in the narrative and retained in the private tutor report. Repeated captures are not treated as additional findings. No new testing was conducted for this README.

## 🔗 Tools & Resources

- [Kali Linux](https://www.kali.org/)
- [Burp Suite](https://portswigger.net/burp)
- [OWASP](https://owasp.org/)
- [NetworkWalks](https://networkwalks.com/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

## 🏁 Conclusion

The Week 4 exercise demonstrated how authentication weaknesses and predictable document passwords can combine to expose confidential information. The priority is to correct unsafe query handling, enforce authorization, strengthen document protection and verify remediation through controlled retesting.

---

## 👤 Author

**Lamidi Olatunji Micheal Eleshin**  
Cybersecurity & Penetration Testing Intern | NetworkWalks | Batch B084

**Program:** Cybersecurity & Penetration Testing | **Week:** 04 | **Project:** Web Application Penetration Testing | **Repository:** GitHub

# Week-4-Final-Report
