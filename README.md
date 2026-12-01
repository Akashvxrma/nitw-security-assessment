# NITW Security Assessment Archive

> **CONFIDENTIALITY NOTICE**
> This repository contains confidential security assessment artifacts, raw HTTP traces, system configuration disclosures, and supporting evidence related to **National Institute of Technology Warangal (NITW)**. All contents are strictly for authorized internal review, remediation tracking, and security verification. Do not distribute, share externally, or make public.

## Findings & Evidence Index

| # | Finding / Artifact | Affected Component / Target | Severity | Primary Reference |
| --- | --- | --- | --- | --- |
| 1 | SMILE ERP IDOR & Stakeholder Impersonation (`activatesh`) | `https://smile.nitw.ac.in/erp/secure/fw/activatesh` | Unrated (Draft) | [`notes/smile-erp-idor-http-trace.txt`](notes/smile-erp-idor-http-trace.txt) |
| 2 | SMILE ERP Admin Role Allocation Access | `smile.nitw.ac.in/erp/secure/sysadmin/manageUserRole` | Unrated (Draft) | [`evidence/smile-erp-admin-role-allocation.png`](evidence/smile-erp-admin-role-allocation.png) |
| 3 | SMILE ERP Admin Menu Allocation Access | `smile.nitw.ac.in/erp/secure/sysadmin/manageSHMenu` | Unrated (Draft) | [`evidence/smile-erp-admin-menu-allocation.jpg`](evidence/smile-erp-admin-menu-allocation.jpg) |
| 4 | Employee Metadata PII Exposure (930 records) | NITW Employee Records | Unrated (Draft) | [`evidence/smile-erp-employee-metadata-dump.xlsx`](evidence/smile-erp-employee-metadata-dump.xlsx) |
| 5 | Exposed `phpinfo()` Configuration Disclosure | `http://bda2018.nitw.ac.in/dashboard/phpinfo.php` | Unrated (Draft) | [`evidence/bda2018-phpinfo-exposure.pdf`](evidence/bda2018-phpinfo-exposure.pdf) |
| 6 | Cached Domain Credential Dump (`lsadump::cache`) | Host `SELA105` / Domain `BHADRUKA` (`Bhadruka.local`) | Unrated (Draft) | [`evidence/ad-bhadruka-mimikatz-lsadump-cache.jpg`](evidence/ad-bhadruka-mimikatz-lsadump-cache.jpg) |
| 7 | Offline DCC2 Credential Cracking (`hashcat -m 2100`) | `Administrator` (`BHADRUKA` DCC2 hash) | Unrated (Draft) | [`evidence/ad-bhadruka-hashcat-dcc2-cracking.jpg`](evidence/ad-bhadruka-hashcat-dcc2-cracking.jpg) |
| 8 | CS Server Root Shell & Exam Directories (`exam001`–`exam857`) | `cs` server (`/home/exam`) | Unrated (Draft) | [`evidence/cs-server-root-exam-directory.jpg`](evidence/cs-server-root-exam-directory.jpg) |

## Directory Structure

```text
.
├── .gitignore
├── README.md
├── evidence/
│   ├── ad-bhadruka-hashcat-dcc2-cracking.jpg
│   ├── ad-bhadruka-mimikatz-lsadump-cache.jpg
│   ├── bda2018-phpinfo-exposure.pdf
│   ├── cs-server-root-exam-directory.jpg
│   ├── smile-erp-admin-menu-allocation.jpg
│   ├── smile-erp-admin-role-allocation.png
│   └── smile-erp-employee-metadata-dump.xlsx
└── notes/
    └── smile-erp-idor-http-trace.txt
```
