
<div align="center">

# From Vulnerability to Compliance
## Securing Legacy and Cloud Systems at HanTech

### Professional Security Assessment Report — TS Academy Cybersecurity Capstone Project

<br>

![TS Academy](https://img.shields.io/badge/TS%20ACADEMY-CYBERSECURITY-1E88E5?style=for-the-badge)
![Cohort](https://img.shields.io/badge/HAJIME-COHORT-555555?style=for-the-badge)
![Group](https://img.shields.io/badge/GROUP-53-blue?style=for-the-badge)
![Risk](https://img.shields.io/badge/OVERALL%20POSTURE-HIGH%20RISK-red?style=for-the-badge)
![Classification](https://img.shields.io/badge/CLASSIFICATION-AMBER%20%7C%20CONFIDENTIAL-orange?style=for-the-badge)

<br>

![Kali Linux](https://img.shields.io/badge/KALI%20LINUX-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/ASSESSMENT-NMAP-4682B4?style=flat-square)
![OpenVAS](https://img.shields.io/badge/ASSESSMENT-OPENVAS-4CAF50?style=flat-square)
![Exploitation](https://img.shields.io/badge/EXPLOIT--DRIVEN-SEARCHLIGHT-red?style=flat-square)

<br>

![NIST](https://img.shields.io/badge/NIST-NVD-1E88E5?style=flat-square)
![CVE](https://img.shields.io/badge/CVE%20%26%20CVSS-REFERENCE-orange?style=flat-square)

<br>

![Governance](https://img.shields.io/badge/GOVERNANCE-GRC-555555?style=flat-square)
![ISO](https://img.shields.io/badge/ISO%2FIEC-27001-4CAF50?style=flat-square)
![GDPR](https://img.shields.io/badge/COMPLIANCE-GDPR-4682B4?style=flat-square)
![PCI DSS](https://img.shields.io/badge/COMPLIANCE-PCI%20DSS-orange?style=flat-square)
![NDPA](https://img.shields.io/badge/COMPLIANCE-NDPA%202023-00897B?style=flat-square)
<!-- ===================== TYPING SVG ========================= -->

<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=23&duration=2500&pause=1000&color=39FF14&center=true&vCenter=true&width=950&height=50&lines=Enterprise+Vulnerability+Assessment;Network+Reconnaissance+%26+Port+Scanning;Nmap+Service+Enumeration;OpenVAS+Vulnerability+Discovery;DistCC+Remote+Code+Execution;vsftpd+Backdoor+Analysis;SSH+Cryptographic+Hardening;CVSS+Risk+Classification;Governance+Risk+%26+Compliance;ISO+27001+%7C+NIST+%7C+GRC;Cloud+Security+Assessment;From+Vulnerability+to+Compliance"
    alt="HanTech Cybersecurity Assessment"
  />
</p>
<br>

**Prepared For:** HanTech Management

**Prepared By:** Danjuma Yusuf Joseph

**Date:** November 2026 | **Group:** 105 (Hajime Cohort)

---

</div>

## Executive Overview

This project presents a comprehensive cybersecurity assessment of HanTech's simulated corporate infrastructure, focusing on vulnerability identification, technical risk evaluation, security remediation, governance, and regulatory compliance.

The assessment combines network reconnaissance, vulnerability scanning, and security configuration analysis to identify weaknesses that could expose organizational systems to unauthorized access, exploitation, and data compromise.

Using industry-standard security tools, including **Nmap and OpenVAS**, the assessment identified five security vulnerabilities, including two critical remote code execution vulnerabilities and three SSH cryptographic configuration weaknesses.

The project further develops technical remediation strategies and governance recommendations aligned with recognized cybersecurity frameworks.

---

## Assessment Dashboard

| Assessment Metric | Result |
|:---|:---|
| Target Organization | HanTech |
| Target IP Address | `10.0.0.14` |
| Operating System | Linux / Metasploitable 2 |
| Vulnerabilities Identified | **5** |
| Critical Vulnerabilities | **2** |
| Medium Vulnerabilities | **2** |
| Low Vulnerabilities | **1** |
| Primary Assessment Tools | Nmap, OpenVAS |
| Assessment Classification | Confidential |
| Overall Security Posture | **HIGH RISK** |

---

## Table of Contents

- [1. Project Objectives](#1-project-objectives)
- [2. Assessment Scope](#2-assessment-scope)
- [3. Tools and Technologies](#3-tools-and-technologies)
- [4. Assessment Methodology](#4-assessment-methodology)
- [5. Vulnerability Assessment Results](#5-vulnerability-assessment-results)
- [6. Technical Vulnerability Analysis](#6-technical-vulnerability-analysis)
- [7. Risk Assessment](#7-risk-assessment)
- [8. Remediation Strategy](#8-remediation-strategy)
- [9. Governance, Risk and Compliance](#9-governance-risk-and-compliance)
- [10. Cloud Security Assessment](#10-cloud-security-assessment)
- [11. Compliance Considerations](#11-compliance-considerations)
- [12. Conclusion](#12-conclusion)
- [13. Author](#13-author)

---

## 1. Project Objectives

The assessment was conducted to:

- Identify exposed network services and potential security weaknesses.
- Discover known vulnerabilities within the target infrastructure.
- Evaluate vulnerabilities using CVE and CVSS references.
- Determine potential business and operational impacts.
- Recommend appropriate security controls and remediation measures.
- Establish governance and risk management recommendations.
- Examine cloud security responsibilities and compliance requirements.

## 2. Assessment Scope

The assessment focused on the designated laboratory infrastructure.

| Parameter | Details |
|:---|:---|
| Target IP | `10.0.0.14` |
| Platform | Metasploitable 2 |
| Operating System | Linux 2.6.x |
| Assessment Type | Vulnerability Assessment |
| Network Scanning | TCP |
| Scan Start | 17:26:36 UTC |
| Scan End | 18:37:16 UTC |
| Duration | Approximately 70 minutes |

## 3. Tools and Technologies

| Tool | Purpose |
|:---|:---|
| Kali Linux | Security testing environment |
| Nmap | Network discovery and service enumeration |
| OpenVAS | Automated vulnerability assessment |
| Greenbone Vulnerability Manager | Vulnerability management and reporting |

## 4. Assessment Methodology

The assessment followed six structured phases:

| Phase | Description |
|:---|:---|
| Reconnaissance | Identification of the target environment. |
| Network Scanning | Discovery of open ports and network services. |
| Enumeration | Identification of running services and versions. |
| Vulnerability Analysis | Identification of known vulnerabilities and weaknesses. |
| Risk Evaluation | Assessment of severity and potential business impact. |
| Remediation Planning | Development of security controls and recommendations. |

## 5. Vulnerability Assessment Results

The following vulnerabilities were identified during the assessment.

| ID | Vulnerability | CVE / CWE | Port | CVSS | Severity |
|:---:|:---|:---|:---:|:---:|:---:|
| 01 | DistCC Remote Code Execution | CVE-2004-2687 | 3632 | 9.3 | 🔴 Critical |
| 02 | vsftpd 2.3.4 Backdoor | CVE-2011-2523 | 6200 | 9.8 | 🔴 Critical |
| 03 | Weak SSH Host Key Algorithms | CWE-326 | 22 | 5.3 | 🟠 Medium |
| 04 | Weak SSH Key Exchange Algorithms | CWE-326 | 22 | 5.3 | 🟠 Medium |
| 05 | Weak SSH MAC Algorithms | CWE-326 | 22 | 2.6 | 🟢 Low |

## 6. Technical Vulnerability Analysis

### 6.1 DistCC Remote Code Execution

**CVE:** CVE-2004-2687  
**CVSS:** 9.3 — Critical  
**Port:** `3632/TCP`

The DistCC service was identified as vulnerable to unauthenticated remote command execution due to insufficient access restrictions.

**Potential Impact**
- Unauthorized command execution.
- Remote system compromise.
- Unauthorized access to organizational resources.
- Potential lateral movement.

**Remediation**
- Disable DistCC if unnecessary.
- Restrict service access to trusted systems.
- Implement firewall restrictions.
- Review service permissions.

### 6.2 vsftpd 2.3.4 Backdoor

**CVE:** CVE-2011-2523  
**CVSS:** 9.8 — Critical  
**Port:** `6200/TCP`

The assessment identified a compromised vsftpd 2.3.4 package containing a backdoor capable of opening an unauthenticated root-level command shell.

**Potential Impact**
- Complete system compromise.
- Unauthorized root access.
- Data exposure.
- Malware deployment.
- Persistent unauthorized access.

**Remediation**
- Remove the compromised package.
- Install a clean, verified version.
- Verify software integrity.
- Disable FTP if unnecessary.
- Investigate potential compromise.

### 6.3 Weak SSH Host Key Algorithms

**Reference:** CWE-326  
**CVSS:** 5.3 — Medium  
**Port:** `22/TCP`

The SSH server supports the deprecated `ssh-dss` host key algorithm.

**Remediation:** Disable weak host key algorithms and adopt modern alternatives such as Ed25519.

### 6.4 Weak SSH Key Exchange Algorithms

**Reference:** CWE-326  
**CVSS:** 5.3 — Medium  
**Port:** `22/TCP`

Identified algorithms:

- `diffie-hellman-group-exchange-sha1`
- `diffie-hellman-group1-sha1`

**Remediation:** Remove weak SHA-1-based key exchange configurations and implement modern alternatives such as `curve25519-sha256`.

### 6.5 Weak SSH MAC Algorithms

**Reference:** CWE-326  
**CVSS:** 2.6 — Low  
**Port:** `22/TCP`

Identified algorithms:

- `hmac-md5`
- `hmac-md5-96`
- `hmac-sha1-96`
- `umac-64@openssh.com`

**Remediation:** Disable weak MAC algorithms and adopt stronger configurations such as `hmac-sha2-256` and `hmac-sha2-512`.

## 7. Evidence & Technical Findings
<img width="1911" height="1004" alt="1" src="https://github.com/user-attachments/assets/ccdfc09c-e976-44d8-9e02-909fd0c4897d" />
<img width="1908" height="1000" alt="2" src="https://github.com/user-attachments/assets/b0582eef-fe12-44bb-a7c9-38593f38c851" />

### DistCC RCE Vulnerability (CVE-2004-2687) 
<img width="1917" height="772" alt="3" src="https://github.com/user-attachments/assets/f163f499-1c95-4875-a2cd-0210bd05b0b6" />

### vsftpd Compromised Source Packages Backdoor (CVE-2011-2523) 
<img width="1917" height="838" alt="4" src="https://github.com/user-attachments/assets/ded454df-aa19-4642-997f-9337d9d5df9b" />

### Weak Host Key Algorithm(s) (SSH) (No CVE configuration weakness) (CWE-326) 
<img width="1917" height="833" alt="5" src="https://github.com/user-attachments/assets/50e1996f-0e98-449c-9652-ec507fe20592" />

## 8. Risk Assessment

| Vulnerability | Likelihood | Impact | Risk |
|:---|:---:|:---:|:---:|
| DistCC RCE | High | Critical | Critical |
| vsftpd Backdoor | High | Critical | Critical |
| Weak SSH Host Key | Medium | Medium | Medium |
| Weak SSH KEX | Medium | Medium | Medium |
| Weak SSH MAC | Low | Low | Low |

### Risk Treatment Priorities

**Immediate**
- Address the two critical vulnerabilities.
- Remove compromised software.
- Restrict unnecessary network services.

**Short Term**
- Harden SSH cryptographic configurations.
- Implement secure service configurations.

**Continuous**
- Conduct regular vulnerability assessments.
- Maintain patch management procedures.
- Monitor security events.

## 9. Remediation Strategy

The following security controls are recommended:

| Security Domain | Recommended Control |
|:---|:---|
| Network Security | Firewall restrictions and network segmentation |
| Vulnerability Management | Regular vulnerability scanning |
| Patch Management | Timely security updates |
| Access Control | Least-privilege access |
| Cryptography | Strong SSH encryption configurations |
| System Integrity | Verified software packages |
| Security Monitoring | Centralized logging and monitoring |

## 10. Governance, Risk and Compliance

The assessment recommends establishing formal organizational security policies.

| Policy | Purpose |
|:---|:---|
| Vulnerability Management Policy | Establish vulnerability identification and remediation procedures. |
| Patch Management Policy | Define software update and patching requirements. |
| Secure Configuration Policy | Establish secure infrastructure baselines. |
| Access Control Policy | Regulate access to organizational systems. |
| Acceptable Use Policy | Define authorized technology usage. |

### Security Framework Alignment

- NIST Cybersecurity Framework 2.0.
- NIST SP 800-53 Revision 5.
- CIS Critical Security Controls v8.
- ISO/IEC 27001:2022.

## 11. Cloud Security Assessment

The assessment also considered cloud infrastructure security and the shared responsibility model.

### Key Security Controls

- Identity and Access Management (IAM).
- Multi-Factor Authentication (MFA).
- Least-Privilege Access.
- Secure Cloud Configuration.
- Data Encryption.
- Continuous Security Monitoring.

### Potential Cloud Security Threats

- Cloud misconfiguration.
- Unauthorized access.
- Excessive permissions.
- Data exposure.
- Insider threats.
- Distributed Denial-of-Service attacks.

## 12. Compliance Considerations

Relevant regulatory and security frameworks include:

| Framework | Focus |
|:---|:---|
| ISO/IEC 27001 | Information Security Management |
| GDPR | Personal Data Protection |
| PCI DSS | Payment Card Security |
| NDPA 2023 | Nigerian Data Protection |
| NIST | Cybersecurity Risk Management |

---

## 13. Conclusion

The HanTech Security Assessment identified five security vulnerabilities that demonstrate the risks associated with outdated software, insecure services, and weak cryptographic configurations.

The two critical findings present significant security concerns because of their potential for unauthenticated remote exploitation.

The assessment further demonstrates the importance of combining technical vulnerability management with organizational governance, risk management, compliance, and cloud security practices.

Implementing the recommended remediation measures will help strengthen HanTech's security posture, reduce exposure to cyber threats, and establish a more resilient security environment.

---

## 14. Author

<div align="center">

### DANJUMA YUSUF JOSEPH

**Cybersecurity Enthusiast | Cloud Security | Vulnerability Assessment | GRC**

Interested in identifying security weaknesses, understanding emerging cyber threats, and developing practical solutions for securing digital infrastructure.

<br>

[![GitHub](https://img.shields.io/badge/GitHub-XORSHIELD-181717?style=for-the-badge&logo=github)](https://github.com/XORSHIELD)

[![Linkedin](https://img.shields.io/badge/Linkedin-XORSHIELD-181717?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/xorshield)
</div>

---

### References

- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [MITRE CVE](https://www.cve.org/)
- [MITRE CWE](https://cwe.mitre.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [Greenbone OpenVAS](https://www.openvas.org/)
- [Nmap Documentation](https://nmap.org/book/man.html)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)

---

<div align="center">

**HANTECH SECURITY ASSESSMENT**

*Identify. Assess. Remediate. Secure.*

**TS ACADEMY | HAJIME COHORT | GROUP 105**

</div>
