 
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
| **🎓Program / Cohort** | NetworkWalks Cybersecurity Program — Batch B084D |
| **🌍Assessment Date** | November 28, 2026 |
| **🎯Target** | Mediroza General Hospital (`medirozahospital.com`) — Patient Lab Portal & Encrypted Pathology PDFs |
| **🔭Assement scope**       |Web Application Security, Authentication & Access Control, Cryptographic Weaknesses, and Exposed Backup Artifacts |
| **📡 Authorization Status**    | Authorized / Written Permission Confirmed |
| **🐧Methodology & Phases**      | Reconnaissance & Enumeration, Cryptographic Analysis, Exploitation (Offline Dictionary Attack), Impact & Remediation |
| **🛠️Tooling & Environment**        | Kali Linux 2026.2 (`curl`) on VirtualBox 7.2 (2048 MB RAM), Hash Calculator, Dictionary Password Cracker |
| **📚Modules Referenced**       | WK4_PM (Kali Tooling), W3-PM5 (Report writing), PDF Hash Extraction & Password Cracking |

---

# 1.📋 Executive Summary
   An authorized penetration test was conducted against the Mediroza General Hospital web application ([https://medirozahospital.com](https://medirozahospital.com)). The engagement identified an end-to-end attack chain in which minor reconnaissance and authentication weaknesses led to unauthorized portal access, decryption of sensitive patient laboratory reports, discovery of a legacy backup directory, and exposure of plaintext database records containing staff compensation and shareholder details.   Overall, seven vulnerabilities were identified across the application—including three Critical, two High, and two Medium severity issues—demonstrating how chained misconfigurations can compromise both Protected Health Information (PHI) and internal organizational data.   
