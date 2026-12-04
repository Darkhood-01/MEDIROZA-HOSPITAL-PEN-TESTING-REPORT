 
<div align="center">

<div align="center">

# 🔐MEDIROZA-HOSPITAL-PEN-TESTING-REPORT
<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ver-Virtualbox%20v7.2-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Kali%20Linux-v2026.2-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Linux-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Network-10.0.0.0%2F24-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-C00000?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Virtualization-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Kali%20Linux-404040?style=flat-square&labelColor=C00000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Waqas%20Karim%20CCIE-C00000?style=flat-square" />
</p>

---

------------------------------------------------------


| Field     |    Details |
| :---    |    :--- |
| W4-PM-FINAL | CYBERSECURITY [NETWORKWALKS] |  
| **🧑‍💻Assessor** | Emmanuel Success Ochuko |
| **🎓Program / Cohort** | Network Walks Cybersecurity Program — Batch B084D |
| **🌍Assessment Date** | November 28, 2026 |
| **🎯Target** | Mediroza General Hospital (`medirozahospital.com`) — Patient Lab Portal & Encrypted Pathology PDFs |
| **🔭Assessment scope**       |Web Application Security, Authentication & Access Control, Cryptographic Weaknesses, and Exposed Backup Artifacts |
| **📡 Authorization Status**    | Authorized / Written Permission Confirmed |
| **🐧Methodology & Phases**      | Reconnaissance & Enumeration, Cryptographic Analysis, Exploitation (Offline Dictionary Attack), Impact & Remediation |
| **🛠️Tooling & Environment**        | Kali Linux 2026.2 (`curl`) on VirtualBox 7.2 (2048 MB RAM), Hash Calculator, Dictionary Password Cracker |
| **📚Modules Referenced**       | WK4_PM (Kali Tooling), W3-PM5 (Report writing), PDF Hash Extraction & Password Cracking |

---
<div align="left">
 
# 1.📋 Executive Summary
   An authorized penetration test was conducted against the Mediroza General Hospital web application ([https://medirozahospital.com](https://medirozahospital.com)). The engagement identified an end-to-end attack chain in which minor reconnaissance and authentication weaknesses led to unauthorized portal access, decryption of sensitive patient laboratory reports, discovery of a legacy backup directory, and exposure of plaintext database records containing staff compensation and shareholder details. 
   
   During a security assessment of the Mediroza General Hospital patient portal (medirozahospital.com), critical vulnerabilities were identified regarding access control and cryptographic password implementation. While pathology laboratory reports hosted on the portal are encrypted as password-protected PDFs, the passwords protecting these files rely on weak, predictable strings (123456 and password). Using offline hash extraction and dictionary attacks, unauthorized access to confidential patient medical records was achieved within seconds.  
   
   Overall, seven vulnerabilities were identified across the application—including three(3) 🔴Critical, two(2) 🟠High, and two 🟡Medium severity issues—demonstrating how chained misconfigurations can compromise both Protected Health Information (PHI) and internal organizational data. 


---
# 🌐 2 Web Server & Directory Probing

Initial enumeration was conducted against the target domain to identify server technologies and exposed configuration files.

* **Command Executed:** `curl https://medirozahospital.com/robot.txt`
* **Server Response:** `404 Not Found`
* **Fingerprinting:** The server response headers and error page footer revealed the application is hosted on a **LiteSpeed Web Server**. *(Note: Standard crawler directives should be checked at `/robots.txt` rather than `/robot.txt`.)*

---

# 📁 3. Portal Exposure ("My lab reports")

Inspection of the portal's "My lab reports" interface revealed direct download access to multiple patients' encrypted pathology reports:

| Patient Name | Lab Reference | Report Date | File Status |
| :--- | :--- | :--- | :--- |
| **S. Dlamini** | `LR-2024-1187` | 2024-11-04 | PDF (encrypted) |
| **P. Reddy** | `LR-2024-1192` | 2024-11-05 | PDF (encrypted) |
| **E. Thompson** | `LR-2024-1205` | 2024-11-06 | PDF (encrypted) |

---
## 💥 4. Vulnerability Analysis & Exploitation

### 🔐 4.1 Weak PDF Encryption & Predictable Passwords

The portal relies on PDF password protection to secure sensitive patient records, instructing users to *"Use the password sent to you by the laboratory to open each file"*.

1. **Cryptographic Profile:** Extraction of the PDF metadata confirmed the files use **PDF Revision R3 / Version V2** with a **128-bit key length**, deriving keys via **MD5 + RC4**.
2. **Hash Extraction:** Using a hash extraction utility (`pdf2john` / Hashcat compatible format), the `$pdf$` hashes were extracted locally from the downloaded files (`patient_report_1.pdf` and the subsequent report):
<details>
<summary>View Extracted PDF Hash (<code>patient_report_1.pdf</code>)</summary>

```text
$pdf$2*3*128*4294967292*1*32*3361663365326235643333353531613238303137316238333238373763353339*32*ef16c52ab8efce2c18c79e9d28895b5928bf4e5e4e758a4164004e56fffa0108*32*c431fab9cc5ef7b59c244b61b745f71ac5ba427b1b9102da468e77127f1e69d6
```

</details>

3. **🔓 Dictionary Attack Execution:** Running a basic dictionary attack against the extracted hashes successfully recovered the plaintext passwords almost instantaneously:
   * **Report 1 (`LR-2024-1187`):** Cracked on attempt 1/100 — Password: `123456`
   * **Report 2 (`LR-2024-1192`):** Cracked on attempt 2/100 — Password: `password`
---



# 📊5. Findings Summary
<div align="left">
 
The table below summarizes all identified vulnerabilities, their affected locations, and their assessed risk ratings.

| ID | Vulnerability | Affected Location | Risk Rating |
| :--- | :--- | :--- | :--- |
| **VULN-01** | Username Enumeration on Login Page | `/patient/login.php` | 🟡 Medium |
| **VULN-02** | SQL Injection Login Bypass | `/patient/login.php` | 🔴 Critical |
| **VULN-03** | Encrypted PDFs Accessible After Login Bypass | `/patient/reports/` | 🟠 High |
| **VULN-04** | Weak PDF Passwords Crackable via Wordlist | `patient_report_*.pdf` | 🟠 High |
| **VULN-05** | Sensitive Metadata Left in Patient PDF Files | `patient_report_3.pdf` | 🟡 Medium |
| **VULN-06** | Forgotten Backup Folder with Directory Listing Enabled | `/old/` | 🔴 Critical |
| **VULN-07** | Confidential Staff Salaries and Shareholder Data in Plain Text | `/old/mediroza_db_backup_2019.sql` | 🔴 Critical |

---

 # ⚔️ 6. Technical Walkthrough & Attack Chain Milestone 

### 🔍 Milestone 1: Reconnaissance & Authentication Bypass

Inspection of `https://medirozahospital.com/robots.txt` revealed `Disallow` directives pointing to hidden or restricted directories, including `/patient/`, `/staff/`, and `/old/`.

Navigating to `/patient/login.php` exposed an authentication form vulnerable to two sequential weaknesses:

* **Username Enumeration:** Submitting a non-existent user (`bob`) returned `"Username not found"`, whereas probing an existing account (`admin`) returned `"Incorrect password"`, confirming valid account names.
* **SQL Injection & Authentication Bypass:** Entering a single quote (`admin'`) triggered a `mysqli_query()` MySQL syntax error, confirming unsanitized input concatenation. Supplying `admin' --` bypassed password validation and granted authenticated access to the patient portal, exposing `patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`.

  ---

  ### 🔐 Milestone 2: Cryptographic Assessment & Password Cracking

All three downloaded PDF reports were password-protected. Extracting the `$pdf$` hashes via the Hash Calculator allowed offline dictionary attacks against the encryption keys:

* **Reports 1 & 2:** Cracked using a common 100-entry built-in wordlist (`123456` and `password`, respectively).
* **Report 3:** Resisted the built-in wordlist, but was cracked using a larger John the Ripper (JTR) wordlist, yielding `!@#$%^&`.
* **Decryption for Analysis:** `qpdf` was used to produce an unlocked copy (`report3_open.pdf`) for further inspection.

---

### 🕵️ Milestone 3: Deep Reconnaissance & Sensitive Data Exposure

Analyzing `report3_open.pdf` with `exiftool` exposed embedded metadata:

* **Author:** `j.malik`
* **Comments:** `"DB backup moved to /old before site migration, do not delete"`

Cross-referencing `/old/` with the earlier `robots.txt` findings and browsing `https://medirozahospital.com/old/` confirmed that directory listing was enabled. This exposed `mediroza_db_backup_2019.sql` for direct download. Parsing the SQL `INSERT` statements for `staff` and `shareholders` revealed staff names, job titles, departments, and monthly salaries alongside shareholder names, share percentages, and share classes. Matching `j.malik` to Jameel Malik in the `staff` table connected the PDF metadata note directly to an IT Systems Administrator account.

---
## 💥 7. Impact & Compromised Data (Proof of Concept)

Decryption of the files resulted in full unauthorized disclosure of Personally Identifiable Information (PII) and Protected Health Information (PHI):

* **Compromised Record 1 (`LR-2024-1187`)**
  * **Patient Name:** Sipho Dlamini
  * **Patient ID:** `MG-P-10231` | **DOB:** 1984-06-12 | **Gender:** Male
  * **Referring Physician:** Dr. Anita Naicker
  * **Clinical Findings:** Whole blood (EDTA) panel showing elevated White Cell Count (`11.8 x10^9/L`, flagged **HIGH**) alongside normal Haemoglobin, Platelet Count, Fasting Glucose, and Creatinine levels.
* **Compromised Record 2 (`LR-2024-1192`)**
  * **Patient Name:** Priya Reddy
  * **Patient ID:** `MG-P-10244` | **DOB:** 1991-02-28 | **Gender:** Female
  * **Referring Physician:** Dr. Johan van der Merwe
  * **Clinical Findings:** Serum lipid panel indicating **HIGH** Total Cholesterol (`6.4 mmol/L`), **HIGH** LDL Cholesterol (`4.1 mmol/L`), and **HIGH** Triglycerides (`1.8 mmol/L`).
    
This breach exposes Mediroza General Hospital to severe regulatory and legal liabilities under data protection frameworks (such as South Africa's **POPIA** — Protection of Personal Information Act) and compromises patient trust.

---

# 🛡️ 8. Remediation  Recommendations

### To secure patient data and mitigate these vulnerabilities at their root causes—spanning authentication, file security, and server configuration, implement the following controls immediately:

* **🔒 Enforce Broken Access Control / IDOR Protections:** Ensure the "My lab reports" portal strictly isolates user sessions so an authenticated patient can only view and download their own records, rather than exposing multiple patients' files on a shared interface.
* **🔑 Eliminate Weak & Default Passwords:** Discontinue the use of static, weak, or common passwords (`123456`, `password`) for encrypting laboratory documents. If file-level encryption is used, generate unique, high-entropy cryptographically random passwords (minimum 12–16 alphanumeric and special characters) per document.
* **🛡️ Upgrade PDF Encryption Standards:** Migrate away from legacy PDF Revision 3 (128-bit RC4/MD5) encryption to modern **AES-256** encryption (PDF 2.0 / Revision 6), which is significantly more resistant to high-speed offline brute-force and dictionary attacks.
* **📲 Implement Multi-Factor Authentication (MFA) & Portal Delivery:** Deliver sensitive medical results strictly within an authenticated, MFA-protected patient portal over TLS rather than relying on downloadable files secured by easily cracked passwords.

* **🔑 Authentication & Input Handling**
  * Replace dynamic SQL string concatenation with parameterized queries or prepared statements across `/patient/login.php` and all backend database calls.
  * Return a generic, uniform error message (e.g., `"Invalid username or password"`) for all failed login attempts to prevent username enumeration.
* **📄 Document & Access Control Security**
  * Enforce strict session authorization and store sensitive medical PDFs outside the publicly accessible web root or behind authenticated access controls.
  * Require strong, unique passwords per file rather than easily guessed or shared defaults.
  * Sanitize document metadata prior to distribution (e.g., `exiftool -all= <filename>.pdf`) so internal notes and author details are not leaked.
* **🖥️ Server & Backup Hardening**
  * Disable directory listing (`Options -Indexes` or equivalent server configuration) across all web directories.
  * Remove legacy database backups such as `mediroza_db_backup_2019.sql` from web-accessible folders and store backups exclusively in secure, access-controlled locations.

  ---
  ### EVIDENCE OF PENETRATION
  
  ```bash
curl [https://medirozahospital.com/robot.txt](https://medirozahospital.com/robot.txt)
```

<details>
<summary>View Raw HTTP 404 Response (LiteSpeed Web Server)</summary>

```html
<!DOCTYPE html>
<html style="height:100%">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
<title> 404 Not Found
</title><style>@media (prefers-color-scheme:dark){body{background-color:#000!important}}</style></head>
<body style="color: #444; margin:0;font: normal 14px/20px Arial, Helvetica, sans-serif; height:100%; background-color: #fff;">
<div style="height:auto; min-height:100%; ">     <div style="text-align: center; width:800px; margin-left: -400px; position:absolute; top: 30%; left:50%;">
        <h1 style="margin:0; font-size:150px; line-height:150px; font-weight:bold;">404</h1>
<h2 style="margin-top:20px;font-size: 30px;">Not Found
</h2>
<p>The resource requested could not be found on this server!</p>
</div></div><div style="color:#f0f0f0; font-size:12px;margin:auto;padding:0px 30px 0px 30px;position:relative;clear:both;height:100px;margin-top:-101px;background-color:#474747;border-top: 1px solid rgba(0,0,0,0.15);box-shadow: 0 1px 0 rgba(255, 255, 255, 0.3) inset;">
<br>Proudly powered by LiteSpeed Web Server<p>Please be advised that LiteSpeed Technologies Inc. is not a web hosting company and, as such, has no control over content found on this site.</p></div></body></html>
```
---

  
# 👤 Author

**Emmanuel success ochuko**\
Cybersecurity intern B084D

LinkedIn: [(https://www.linkedin.com/in/emmanuel-richard-5008a1406/)](https://www.linkedin.com/in/emmanuel-richard-5008a1406/)
---

