# Supplier Register

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

Excel version, with formulas, drop-down lists and summary sheets: [Supplier Register.xlsx](Supplier%20Register.xlsx). Values below are the workbook's calculated results.

## How to use

- **Purpose:** Lists every supplier that handles school data or supports critical IT, with its security checks and review dates (A.5.19 to A.5.23).
- **How to fill in:** Enter the supplier, the data it holds and the dates of the last questionnaire and contract review. Next review and review status calculate themselves.
- **Rating:** High: holds Confidential data or supports a tier 1 system. Medium: holds Internal data. Low: no school data.
- **Example data:** Suppliers are described by type, not named, for a fictional school. The learning platform gap matches finding F-003.

## Suppliers

| Status as at | 2026-12-19 |
| --- | --- |

| Ref | Supplier (type) | Service | Data held | Classification | Rating | Owner | Contract end | Data protection terms | Security questionnaire | Next review | Review status | Exit plan | Related asset | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUP-01 | SIS vendor | Student information system | Learner records, marks, attendance | Confidential | High | Deputy head | 2028-01-31 | Yes | 2026-02-10 | 2027-02-10 | Due soon | Yes | SW-001 |  |
| SUP-02 | Email and storage provider | Email, documents, video calls | All staff and learner email and files | Confidential | High | Head of IT | 2027-08-31 | Yes | 2026-03-02 | 2027-03-02 | Current | Yes | SW-002 |  |
| SUP-03 | Payroll bureau | Staff payroll | Salaries, bank details | Confidential | High | Bursar | 2027-03-31 | Yes | 2026-01-20 | 2027-01-20 | Due soon | Yes | SW-004 |  |
| SUP-04 | Finance software vendor | Accounts and fees | Fee and payment records | Confidential | High | Bursar | 2027-12-31 | Yes | 2026-04-15 | 2027-04-15 | Current | No | SW-003 | Exit plan due next review |
| SUP-05 | Backup service | Encrypted off-site backups | Copies of tier 1 data | Confidential | High | Head of IT | 2027-06-30 | Yes | 2026-02-01 | 2027-02-01 | Due soon | Yes | SW-010 |  |
| SUP-06 | Learning platform | Assignments and resources | Learner names, work | Internal | Medium | Deputy head | 2027-07-31 | No |  | 2026-12-19 | Not assessed | No | SW-006 | Questionnaire outstanding (finding F-003) |
| SUP-07 | SMS messaging service | Parent notifications | Parent phone numbers | Confidential | Medium | Office | 2027-01-31 | Yes | 2025-11-30 | 2026-11-30 | Overdue | Yes | SW-013 |  |
| SUP-08 | Web host | School website hosting | Public content; contact form messages | Internal | Medium | Office | 2027-09-30 | Yes | 2026-05-20 | 2027-05-20 | Current | Yes | SW-007 |  |
| SUP-09 | Internet provider | Internet connection and router | Network traffic | Internal | High | Head of IT | 2027-04-30 | Yes | 2026-06-01 | 2027-06-01 | Current | Yes | HW-003 | Service levels agreed (A.8.21) |
| SUP-10 | DNS filtering service | Web filtering | Browsing logs | Internal | Medium | Head of IT | 2027-10-31 | Yes | 2026-10-05 | 2027-10-05 | Current | Yes | SW-011 |  |
| SUP-11 | Anti-malware vendor | Endpoint protection | Device telemetry | Internal | Medium | Head of IT | 2027-05-31 | Yes | 2026-05-02 | 2027-05-02 | Current | Yes | SW-012 |  |
| SUP-12 | IT support contractor | On-site support at peak times | Access to systems when supervised | Confidential | High | Head of IT | 2027-02-28 | Yes | 2026-01-15 | 2027-01-15 | Due soon | Yes |  | Signed confidentiality agreement (A.6.6) |
| SUP-13 | Courier | Exam script dispatch | Sealed exam scripts | Confidential | High | Exams officer | 2027-12-31 | No | 2026-03-18 | 2027-03-18 | Current | Yes |  | Contract terms to be added at renewal |
| SUP-14 | Shredding company | Secure paper destruction | Confidential waste | Confidential | Medium | Bursar | 2027-03-31 | Yes | 2026-02-25 | 2027-02-25 | Current | Yes |  | Certificates kept |

## Summary

*Supplier summary*

| Indicator | Value |
| --- | --- |
| Suppliers | 14 |
| High-rated | 8 |
| Without data protection terms | 2 |
| Without an exit plan | 2 |
| Reviews current | 8 |
| Reviews due soon or overdue | 5 |
| Not yet assessed | 1 |
