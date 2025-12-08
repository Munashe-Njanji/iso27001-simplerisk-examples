# Incident Log

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

Excel version, with formulas, drop-down lists and summary sheets: [Incident Log.xlsx](Incident%20Log.xlsx). Values below are the workbook's calculated results.

## How to use

- **Purpose:** Records every reported information security event and incident, how it was handled and what was learned (A.5.24 to A.5.28, A.6.8).
- **How to fill in:** Add one row per report. Days to notify and days to close calculate themselves. Severity follows the incident plan: Low, Medium, High.
- **Notification:** Report a personal data breach to POTRAZ within 24 hours of becoming aware of it, on Form DP3, and tell affected people within 72 hours where the risk is high (SI 155 of 2024, s 17; see the Legal and Regulatory Register). Exam incidents go to the exam board at once.
- **Example data:** Entries are illustrative for a fictional school and match the Findings log in Performance Measurement and Findings.xlsx.

## Incidents

| Ref | Date reported | Reported by | Category | Description | Severity | Personal data affected | Notification needed | Notified to | Date notified | Days to notify | Date contained | Date closed | Days to close | Root cause | Actions and lessons | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| INC-001 | 2026-01-22 | Teacher | Phishing | Staff member entered credentials on a fake sign-in page | Medium | No | No |  |  |  | 2026-01-22 | 2026-01-24 | 2 | No MFA on the account | Password reset; MFA enforced; phishing example shared at briefing | Closed |
| INC-002 | 2026-02-10 | Office | Lost device | Teacher's school laptop left in a taxi | Medium | Yes | No |  |  |  | 2026-02-10 | 2026-02-17 | 7 | Device not secured in transit | Laptop was encrypted, so no notification needed; remote wipe sent; reminder on off-site rules | Closed |
| INC-003 | 2026-03-05 | Head of IT | Malware | USB stick from a learner triggered a malware alert on a lab PC | Low | No | No |  |  |  | 2026-03-05 | 2026-03-05 | 0 | USB autorun on lab PCs | Anti-malware blocked it; USB scanning enforced | Closed |
| INC-004 | 2026-05-14 | Parent | Misdirected information | A parent received another family's report by email | Medium | Yes | Assess | Affected family | 2026-05-15 | 1 | 2026-05-14 | 2026-05-28 | 14 | Manual email with wrong attachment | Recipient deleted it; family informed; reports moved to the SIS parent portal (finding F-004) | Closed |
| INC-005 | 2026-06-03 | Bursar | Fraud attempt | Email asking to change a supplier's bank details | High | No | No |  |  |  | 2026-06-03 | 2026-06-04 | 1 | Spoofed supplier email | Bursar called the supplier on a known number; no payment made; warning sent to office staff | Closed |
| INC-006 | 2026-09-18 | Learner | Account misuse | Learner reported that a classmate knew their password | Low | No | No |  |  |  | 2026-09-18 | 2026-09-19 | 1 | Password shared between friends | Password reset; learner session on passwords | Closed |
| INC-007 | 2026-11-20 | Head of IT | Outage | Six-hour power cut during the November exam series | Medium | No | No |  |  |  | 2026-11-20 |  |  | No UPS on the exam office PC | Paper fallback used; UPS purchase approved at management review | In progress |

## Summary

*Incident summary*

| Indicator | Value |
| --- | --- |
| Incidents logged | 7 |
| High severity | 1 |
| Medium severity | 4 |
| Low severity | 2 |
| Personal data affected | 2 |
| Exam security incidents | 0 |
| Still open or in progress | 1 |
| Average days to close | 4.2 |
