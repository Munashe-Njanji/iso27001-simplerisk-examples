# Performance Measurement and Findings

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

Excel version, with formulas, drop-down lists and summary sheets: [Performance Measurement and Findings.xlsx](Performance%20Measurement%20and%20Findings.xlsx). Values below are the workbook's calculated results.

## How to use

- **Purpose:** Tracks security objectives and measures (clauses 6.2 and 9.1) and logs findings and corrective actions (clause 10.2).
- **Sheets:** Measures: each objective with its target and termly results. Findings: audit findings, incidents and test failures with corrective actions. Summary: counts that calculate themselves.
- **Columns to edit:** Termly results, and every column of the Findings log (shaded). Latest result and status calculate themselves.
- **Direction:** 'At least' means higher is better; 'At most' means lower is better.
- **Example data:** Results are illustrative and match the example management review minutes.

## Measures

| Ref | Objective | Measure | Direction | Target | Term 1 | Term 2 | Term 3 | Latest | Status | Owner | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M-01 | Keep critical data recoverable | Restore tests passed (share of systems) | At least | 1 | 1 | 1 | 1 | 1 | Met | Head of IT | A.8.13 audit |
| M-02 | Stop account takeovers | Staff accounts with MFA | At least | 95% | 82% | 91% | 96% | 96% | Met | Head of IT | A.8.5 audit |
| M-03 | Keep systems patched | Devices with critical updates within 14 days | At least | 95% | 78% | 90% | 95% | 95% | Met | Head of IT | A.8.8 audit |
| M-04 | Build a security-aware staff | Staff trained in the last 12 months | At least | 90% | 40% | 75% | 88% | 88% | Not met | Head of IT | A.6.3 audit |
| M-05 | Reduce phishing clicks | Phishing simulation click rate | At most | 10% | 18% | 12% | 9% | 9% | Met | Head of IT | Simulation reports |
| M-06 | Remove leavers' access on time | Leavers disabled within one working day | At least | 1 | 80% | 1 | 1 | 1 | Met | Head of IT | A.5.15 audit |
| M-07 | Protect exam materials | Exam security incidents | At most | 0 | 0 | 0 | 0 | 0 | Met | Exams officer | Incident log |
| M-08 | Run the control tests | Audits completed by due date | At least | 90% | 70% | 85% | 92% | 92% | Met | Head of IT | SimpleRisk |
| M-09 | Treat risks on time | Treatment actions completed by due date | At least | 85% | 60% | 68% | 72% | 72% | Not met | Deputy head | Risk Register |

## Findings

| Ref | Date raised | Source | Clause or control | Grade | Finding | Root cause | Correction | Corrective action | Owner | Due | Status | Effectiveness check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-001 | Term 1 | Control test | A.8.13 | Minor nonconformity | Finance system could not be restored from the off-site copy within one working day | Off-site job silently excluded the finance database after an update; alerts went to an unread mailbox | Full off-site backup run and restored | Finance database added to the job checklist; alerts redirected; monthly backup coverage check added | Head of IT | Term 1 | Closed | Next restore test passed for all three systems |
| F-002 | Term 2 | Internal audit IA-01 | 5.2 | Minor nonconformity | Policy acknowledgement records missing for 7 staff | Acknowledgement not part of induction checklist | Missing staff acknowledged | Acknowledgement added to induction checklist | Office | Term 2 | Closed | Sample of new joiners checked in Term 3 |
| F-003 | Term 2 | Internal audit IA-01 | A.5.19 | Minor nonconformity | No supplier questionnaire for the new learning platform | Department adopted the app before the approval step existed | Questionnaire completed | Approval step added to purchase form | Bursar | Term 3 | In progress |  |
| F-004 | Term 2 | Complaint | A.5.14 | Observation | A parent received another family's report by email | Manual email with wrong attachment | Recipient asked to delete; family informed | Reports sent through the SIS parent portal instead of email | Deputy head | Term 3 | Closed | No repeat in Term 3 |
| F-005 | Term 3 | Internal audit IA-03 | A.8.8 | Observation | Three lab PCs on an unsupported operating system | Replacement budget not yet approved | PCs moved to an isolated network | Replacement included in next year's budget | Head of IT | Year 2 | Open |  |

## Summary

*Performance summary*

| Indicator | Value |
| --- | --- |
| Measures met | 7 |
| Measures not met | 2 |
| Share of measures met | 78% |
| Open or in-progress findings | 2 |
| Major nonconformities open | 0 |
| Minor nonconformities open | 1 |
| Findings closed | 3 |
