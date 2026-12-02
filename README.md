# Networkwalks B084 — Week 4
## Black-Box Penetration Test: Mediroza General Hospital

This repository documents my Week 4 hands-on security assessment through **Networkwalks**: an authorised, five-day black-box penetration test of the simulated Mediroza General Hospital web application.

The objective was to identify weaknesses, validate their impact within the approved lab scope, connect evidence across the environment, and provide practical remediation recommendations.

> **Authorisation and scope:** Networkwalks provided written authorisation for testing the designated training target, `https://medirozahospital.com`. Testing was limited to that target. Social engineering, denial-of-service testing, and out-of-scope systems were excluded. This was a controlled educational scenario; never test systems without explicit written permission.

---

## Project overview

| Item | Details |
| --- | --- |
| Programme | Networkwalks Cybersecurity & Ethical Hacking |
| Batch / Week | B084 / Week 4 |
| Scenario | Mediroza General Hospital |
| Assessment | Black-box web application penetration test |
| Duration | 5 days |

## Assessment milestones

1. **Initial access:** Reconnaissance, patient portal investigation, authentication testing, and retrieval of three protected laboratory-report PDFs within the lab.
2. **Document analysis:** PDF hash extraction and password testing using the supplied tools and wordlists.
3. **Further investigation:** PDF metadata analysis, connecting discovered clues to exposed server directories, and identifying a database backup exposure.
4. **Reporting:** Documenting evidence, rating risks, and preparing remediation recommendations.

## Tools used

| Tool | Purpose |
| --- | --- |
| **Burp Suite** | Inspecting web application requests and responses during testing. |
| `curl` | Sending HTTP requests and reviewing accessible resources and responses. |
| `whois`, `nslookup`, `dnsrecon` | Domain and DNS reconnaissance. |
| `whatweb`, `wafw00f` | Web technology fingerprinting and WAF detection. |
| **Networkwalks Hash Calculator** | Extracting password hashes from encrypted PDF files. |
| **Networkwalks Password Cracker** | Testing PDF hashes against available wordlists. |
| **John the Ripper (JTR)** | Using the supplied larger wordlist when the built-in list did not recover the third PDF password. |
| `qpdf` | Producing an unlocked PDF copy for further inspection. |
| `exiftool` | Inspecting document metadata. |

Networkwalks utilities: [Hash Calculator](https://networkwalks.com/hash-calculator/) · [Password Cracker](https://networkwalks.com/password-cracker/)

---

## Findings summary

Seven findings were documented across the patient portal, patient documents, and a legacy server directory.

| # | Finding | Location | Risk |
| --- | --- | --- | --- |
| 1 | Username enumeration through different login error messages | `/patient/login.php` | Medium |
| 2 | SQL injection enabling login bypass | `/patient/login.php` | Critical |
| 3 | Encrypted patient reports accessible after login bypass | `/patient/reports/` | High |
| 4 | Weak, dictionary-based PDF passwords | Patient report PDFs | High |
| 5 | Sensitive information left in PDF metadata | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup directory with directory listing enabled | `/old/` | Critical |
| 7 | Database backup exposed with staff salary and shareholder information | `/old/mediroza_db_backup_2019.sql` | Critical |

### How the findings connected

- The login page returned different messages for an unknown username and an incorrect password, revealing that an account existed.
- Further testing exposed unsafe handling of login input. SQL injection allowed the authentication check to be bypassed in the authorised lab.
- The patient portal then exposed three password-protected PDF reports.
- The Networkwalks Hash Calculator extracted hashes from the PDFs. The Password Cracker recovered the first two passwords using its built-in wordlist.
- The built-in list did not recover the third password. Switching to the supplied JTR wordlist succeeded.
- After unlocking the third PDF, metadata inspection revealed an internal note referring to a database backup in the `/old/` directory.
- The directory was accessible with listing enabled, exposing a database backup containing staff and shareholder information.

**The key lesson:** weaknesses rarely exist in isolation. A login flaw, weak document passwords, overlooked metadata, and an exposed backup directory combined into a path to sensitive information.

---

## Remediation recommendations

| Finding | Recommended action |
| --- | --- |
| Username enumeration | Return a consistent, generic login error so responses do not confirm whether an account exists. |
| SQL injection | Use parameterised queries or prepared statements. Never concatenate untrusted input into database queries. |
| Exposed patient reports | Store sensitive documents outside the public web root and require appropriate authorisation for access. |
| Weak PDF passwords | Use long, unique passwords; avoid common or predictable words. Prefer authenticated document access where possible. |
| Sensitive PDF metadata | Review and remove unnecessary metadata before distributing confidential documents. |
| Public directory listing | Disable directory listing and review server configuration for sensitive paths. |
| Exposed database backup | Remove backups from public directories, store them outside the web root, and enforce strict access controls. Review existing backups for exposure. |

---

## Screenshots and evidence

Create an `images/` directory and add your own redacted screenshots. Replace each placeholder filename below with the matching image. These sections are intentionally left ready for your evidence.

> **Privacy:** Redact passwords, recovered credentials, patient information, staff salary details, shareholder records, session cookies, and other sensitive lab data. Do not commit raw database backups or confidential report contents.

### 1. Reconnaissance and web application testing
<!-- Add: images/01-recon-and-web-testing.png -->
![Reconnaissance and web application testing](images/01-recon-and-web-testing.png)

### 2. Login behaviour and vulnerability validation
<!-- Add: images/02-authentication-testing.png -->
![Authentication testing](images/02-authentication-testing.png)

### 3. PDF hash extraction and password analysis
<!-- Add: images/03-pdf-hash-and-password-analysis.png -->
![PDF hash and password analysis](images/03-pdf-hash-and-password-analysis.png)

### 4. Metadata investigation
<!-- Add: images/04-pdf-metadata-analysis.png -->
![PDF metadata analysis](images/04-pdf-metadata-analysis.png)

### 5. Exposed directory and backup finding
<!-- Add: images/05-exposed-backup-finding.png -->
![Exposed backup finding](images/05-exposed-backup-finding.png)

### 6. Findings and remediation report
<!-- Add: images/06-report-and-remediation.png -->
![Report and remediation](images/06-report-and-remediation.png)

---

## What I learned

- **Reconnaissance matters:** careful observation can reveal useful leads before exploitation begins.
- **Application responses matter:** small differences in login behaviour can disclose information that should remain private.
- **Adaptability matters:** when one wordlist failed, changing to the supplied JTR list helped complete the analysis.
- **Look beyond visible content:** document metadata can contain clues not apparent when simply reading a PDF.
- **Connect the evidence:** a useful assessment explains how weaknesses relate, rather than listing unrelated issues.
- **Make findings actionable:** technical observations should lead to clear risks and practical steps an organisation can take.

## Acknowledgements

Thank you to **Waqas Karim**, our mentor, for his guidance, and to **Networkwalks** for providing a practical environment to learn and apply security assessment techniques.

## Disclaimer

This repository records an authorised educational exercise in a controlled Networkwalks training environment. Testing was limited to the scope provided for the exercise. The methods described are for learning and defensive security purposes only. Always obtain explicit written authorisation before testing any system.
