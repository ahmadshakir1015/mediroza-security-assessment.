# mediroza-security-assessment.
 This repository organizes the results of the Mediroza General Hospital security assessment. It contains the final report and a structured place for approved, redacted screenshots and supporting evidence.

# Mediroza General Hospital – Security Assessment

**Prepared by:** Ahmad Nura Alhaji  
**Assessment date:** 02/12/2026  
**Target:** `https://medirozahospital.com`  
**Assessment type:** Web Application Security Assessment

> **Confidentiality notice:** This repository is intended only for the authorized assessment recipient and academic review. Do not publish patient information, employee personal information, shareholder details, recovered passwords, session cookies, authentication tokens, or unredacted database contents.

## Project Overview

This repository organizes the results of the Mediroza General Hospital security assessment. It contains the final report and a structured place for approved, redacted screenshots and supporting evidence.

The assessment work was organized into four milestones:

| Milestone | Activity | Summary |
|---|---|---|
| M1 | Reconnaissance and initial assessment | Identified the website, patient portal login page, and publicly available `robots.txt` information. |
| M2 | PDF password assessment | A dictionary-based password-strength assessment reportedly recovered passwords for three supplied PDF reports. Passwords are not included. |
| M3 | Database backup review | Reviewed employee and shareholder records in a database backup supplied for the assessment. This does **not** demonstrate extraction from the live website or production database. |
| M4 | Reporting | Consolidated findings, provisional risk ratings, and remediation recommendations. |

## Key Findings

1. **SQL injection authentication bypass — Critical (provisional):** The assessor reported that the patient login process granted access without a valid password after a test input. This requires validation by the system owner and remediation review.
2. **Weak PDF password protection — High (provisional):** Passwords protecting three supplied PDF reports were reportedly recovered during a dictionary-based password-strength assessment.
3. **Sensitive employee information in supplied backup — High (data-sensitivity observation):** The assessment-provided backup contained sensitive employee record categories.
4. **Shareholder information in supplied backup — High (data-sensitivity observation):** The same supplied backup contained shareholder information.
5. **`robots.txt` directory information — Informational:** Directory names were listed; this alone does not establish unauthorized access or a vulnerability.

### Important Scope Clarification

The employee and shareholder records were reviewed from a **database backup file provided for the assessment**. Do not describe these records as having been extracted from the live hospital website or database.

## Repository Structure

```text
mediroza-security-assessment/
├── README.md
├── .gitignore
├── report/
│   └── Mediroza_Penetration_Testing_Report_Ahmad_Nura_Alhaji.pdf
├── screenshots/
│   └── README.md
└── evidence/
    └── README.md
```

## Screenshot Evidence Guide

Add only screenshots that are relevant, authorized, and safely redacted. Suggested filenames and placement are listed below.

| Filename | Milestone | What the screenshot should demonstrate |
|---|---|---|
| `M1-01-target-scope.png` | M1 | The target website and assessment scope, without exposing private information. |
| `M1-02-robots-txt.png` | M1 | The `robots.txt` entries discussed in the report. |
| `M1-03-patient-login-page.png` | M1 | The patient login page/interface, with personal information and browser secrets excluded. |
| `M2-01-pdf-audit-redacted.png` | M2 | The PDF password-assessment result showing the three test files and outcome, with every recovered password obscured. |
| `M3-01-backup-file-header.png` | M3 | The supplied backup's identifying header and assessment context, with sensitive rows and values hidden. |
| `M3-02-employee-table-redacted.png` | M3 | A redacted view showing only the table/column structure, not employee values. |
| `M3-03-shareholder-table-redacted.png` | M3 | A redacted view showing only the table/column structure, not shareholder values. |
| `M4-01-report-cover.png` | M4 | The final report cover showing the report title, author, and date. |

See [`screenshots/README.md`](screenshots/README.md) before adding images.

## Risk and Remediation Summary

| Finding | Priority | Recommended action |
|---|---|---|
| Authentication bypass | Critical (provisional) | Review the login code, use parameterized queries, strengthen authentication/session handling, and review logs. |
| Weak PDF passwords | High (provisional) | Use strong unique passwords and enforce document access controls. |
| Sensitive employee backup data | High (data sensitivity) | Encrypt backups, restrict access, minimize sensitive data, and apply retention controls. |
| Shareholder backup data | High (data sensitivity) | Restrict access, encrypt backups, and audit access. |
| `robots.txt` directory listing | Informational | Enforce authorization on restricted resources; do not rely on `robots.txt` for access control. |

## How to Add Your Screenshots

1. Capture the relevant evidence from your authorized assessment materials.
2. Redact passwords, tokens, cookies, patient data, names, phone numbers, email addresses, national IDs, salary figures, and any other personal or confidential values.
3. Save each image using the exact suggested filename in the `screenshots/` folder.
4. Check each image at full size before committing it.
5. Do not upload original database dumps, patient PDFs, recovered passwords, or unredacted terminal output.

## Limitations

This repository summarizes the evidence described in the assessment report. The Critical rating for the authentication issue is provisional pending validation of the affected functionality and impact. The supplied database backup review is a data-sensitivity observation and is not evidence of live database compromise.

## Author

**Ahmad Nura Alhaji**  
**Date:** 02/12/2026
