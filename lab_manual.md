# Lab Manual
# Module 1 - Digital Safety and Cyber Ethics

## Lab safety rules

1. Do not test real websites, accounts, networks, or systems unless you have written permission.
2. Do not upload private, confidential, or personal files to public scanning services.
3. Do not click suspicious links from real messages.
4. Do not visit dark web marketplaces or hidden services for curiosity.
5. Do not run malware.
6. Preserve evidence without changing it.
7. Ask your instructor before you are unsure.

## Lab 1 - Personal digital safety inventory

| Item | Detail |
|---|---|
| Time | 25 min |
| Difficulty | Beginner |
| Tools | Worksheet |
| Output | Safety inventory |

### Objective

Identify high-value account types and choose one improvement action.

### Steps

1. List five account types, not usernames.
2. Rate impact: low, medium, high.
3. Mark MFA status.
4. Mark whether the password is unique.
5. Pick one improvement.

### Worksheet

| Account type | Impact | MFA | Unique password | Improvement |
|---|---|---|---|---|
| Email | High |  |  |  |
| Banking | High |  |  |  |
| School/work | High |  |  |  |
| Social media | Medium |  |  |  |
| Shopping | Medium |  |  |  |

### Reflection

Which account is the master key for your digital life? Why?

## Lab 2 - Phishing message triage

| Item | Detail |
|---|---|
| Time | 35 min |
| Difficulty | Beginner |
| Tools | Sample email |
| Output | Security ticket |

### Sample

```text
From: Security Desk <security@mapletech-alert.example>
Subject: Password expires in 10 minutes

Your work password expires in 10 minutes. Confirm now:
http://mapletech-alert.example/login

Failure to act will disable access.
```

### Steps

1. Highlight sender.
2. Highlight requested action.
3. Highlight urgency.
4. Inspect the link text without visiting it.
5. Identify at least four indicators.
6. Write a ticket.

### Ticket template

```text
Title:
Date/time:
Reporter:
Indicators:
Action taken:
Risk rating:
Recommended next step:
```

### Expected indicators

- Urgent deadline.
- Password request.
- Lookalike domain.
- HTTP link.
- Threat of disabled access.

## Lab 3 - VirusTotal report interpretation

| Item | Detail |
|---|---|
| Time | 30 min |
| Difficulty | Beginner |
| Tools | Instructor-provided report or public URL check |
| Output | Interpretation note |

### Safety warning

VirusTotal reports can be shared with the public community and with security partners. Do not upload private files, internal documents, screenshots with personal data, or confidential company files.

### Option A: Use an instructor-provided report

The instructor provides a screenshot or PDF of a benign or sanitized report.

### Option B: Check a known safe public URL

Use a normal public site, such as a government cybersecurity awareness page, to learn the interface. Do not submit private URLs.

### Steps

1. Identify the item type: file, URL, domain, or IP.
2. Note detection ratio.
3. Note scan date.
4. Read community comments only if provided by instructor.
5. Write what the result does and does not prove.

### Output template

```text
Item analyzed:
Type:
Detection result:
What this suggests:
What this does not prove:
Recommended action:
```

## Lab 4 - Windows Security awareness review

| Item | Detail |
|---|---|
| Time | 30 min |
| Difficulty | Beginner |
| Tools | Windows Security or screenshots |
| Output | Device safety note |

### Objective

Locate Windows Security areas that help protect against malware and ransomware.

### Steps

1. Open Windows Security.
2. View Virus and threat protection.
3. Identify current threats status.
4. Locate scan options.
5. Locate protection updates.
6. Locate ransomware protection settings.
7. Do not change settings unless your instructor approves.

### Output template

```text
Protection area reviewed:
Current status:
Update status:
Scan options observed:
Ransomware protection area found: Yes/No
Questions for IT:
```

## Lab 5 - Ransomware readiness checklist

| Item | Detail |
|---|---|
| Time | 30 min |
| Difficulty | Beginner |
| Tools | Checklist |
| Output | Readiness summary |

### Scenario

A small nonprofit wants to reduce ransomware impact.

### Steps

1. Review each control.
2. Assign owner.
3. Assign status.
4. Pick top two gaps.
5. Write a manager summary.

### Checklist

| Control | Owner | Status | Next action |
|---|---|---|---|
| MFA | IT | Unknown | Verify |
| Backups | IT | Unknown | Test restore |
| Updates | IT | Unknown | Review patching |
| Reporting process | Security | Unknown | Publish steps |
| Payment verification | Finance | Unknown | Add callback |
| User training | HR/IT | Unknown | Schedule training |

## Lab 6 - Responsible disclosure report

| Item | Detail |
|---|---|
| Time | 45 min |
| Difficulty | Beginner |
| Tools | Fictional finding |
| Output | Disclosure report |

### Fictional finding

```text
Site: training.mapletech.example
Issue: Reset page reveals valid usernames.
Evidence: Screenshot ID M1-L6-01.
Scope: Training site only.
```

### Steps

1. Confirm the finding is fictional and in scope.
2. Write a short summary.
3. Describe expected and observed behavior.
4. Explain potential impact.
5. Recommend a fix.
6. Add safety note: no real user data accessed.

### Report template

```text
Title:
Summary:
Scope:
Steps to reproduce:
Expected result:
Observed result:
Potential impact:
Evidence:
Safety notes:
Recommendation:
```

## Lab 7 - Boss challenge: Coffee Shop Incident

| Item | Detail |
|---|---|
| Time | 60 min |
| Difficulty | Beginner |
| Tools | Evidence packet |
| Output | Incident note |

### Steps

1. Review evidence A to D.
2. Identify indicators.
3. Rate risk.
4. Decide safe action.
5. Write manager note.
6. Add three recommendations.
7. Add ethics statement.

### Deliverable format

```text
Incident title:
Summary:
Evidence reviewed:
Risks:
Actions taken:
Actions avoided:
Recommendations:
Standards connection:
```

## Source and reference notes

This module uses the original W3Schools cybersecurity syllabus only as a topic outline. The instructional content is original and expands the syllabus into a visual-first, standards-aligned academy module.

Primary references used while designing the module:

- W3Schools Cyber Security Syllabus: https://www.w3schools.com/cybersecurity/cybersecurity_syllabus.php
- NIST Cybersecurity Framework 2.0: https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20
- NIST SP 800-61 Rev. 3: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- CIS Critical Security Controls v8.1: https://www.cisecurity.org/controls/cis-controls-list
- CISA Secure Our World: https://www.cisa.gov/secure-our-world
- CISA Phishing Guidance: https://www.cisa.gov/resources-tools/resources/phishing-guidance-stopping-attack-cycle-phase-one
- CISA StopRansomware: https://www.cisa.gov/stopransomware
- FTC Report Fraud: https://reportfraud.ftc.gov/
- VirusTotal documentation: https://docs.virustotal.com/docs/how-it-works
- Microsoft Windows Security documentation: https://support.microsoft.com/en-US/Windows/Security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app
