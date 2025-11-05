# Guidance for Completing the Risk Register

*Example Academy · ISO/IEC 27001:2022 ISMS toolkit · illustrative data for a fictional school.*

**How to record, score and treat information security risks**

| Document control |  |
| --- | --- |
| Document owner | Head of IT |
| Approved by | Headteacher |
| Version | 1.0 |
| Classification | Internal |
| Review | Once a year |
| Related standards | ISO/IEC 27001:2022 clauses 6.1.2, 8.2; ISO/IEC 27005:2022; ISO 31000:2018 |
| Word version | [Guidance for Completing Risk Register.docx](Guidance%20for%20Completing%20Risk%20Register.docx) |

## 1. Purpose

This guide explains how to complete **Risk Register.xlsx** so every information security risk is described, scored and treated the same way, as required by ISO/IEC 27001:2022 clauses 6.1.2 and 8.2. The approach follows the general principles of ISO 31000 and the guidance in ISO/IEC 27005.

## 2. When to update the register

- Once a year, before the management review.
- When a new system, supplier or major change is introduced.
- After a security incident or a failed control test.
- When an internal or external audit raises a finding.

## 3. Column by column

| Column | What to enter |
| --- | --- |
| Risk ID | R-001 and upwards. Never reuse an ID, even for closed risks |
| Risk description | One sentence: what could happen and to what. Example: Critical school data cannot be restored after loss |
| Asset or process | The asset or process affected, matching the Asset Inventory where possible |
| Threat | What could cause harm, such as ransomware, theft, error or a supplier failure |
| Vulnerability | The weakness the threat would exploit, such as an untested backup |
| Source and category | Where it comes from (People, Process, System, External) and its category |
| Owner | The person accountable for the risk, not necessarily the person doing the work |
| Likelihood and impact | 1 to 5 on the scales in section 4. Pick the level that best fits; do not average |
| Inherent score and level | Calculated by the workbook. Do not overwrite |
| Treatment | Mitigate, Accept, Transfer or Avoid |
| Controls | Annex A control numbers that treat the risk |
| Mitigation % | Expected reduction in impact once controls are working. Most fall between 20% and 80% |
| Residual score and level | Calculated by the workbook from the mitigation percentage |
| Target date and status | When treatment will be complete, and Open, In progress, Treated or Closed |

## 4. Scoring scales

Use the same scales as the risk assessment method. Both scales and the risk bands are repeated on the Scales sheet of the workbook.

| Level | Likelihood | Impact |
| --- | --- | --- |
| 1 Very Low | Not expected in five years | No noticeable effect |
| 2 Low | Could happen in the next few years | Minor delay, fixed the same day |
| 3 Medium | About once a year | Reports or registers delayed by days |
| 4 High | Several times a year | Exam entries or results affected; learner data exposed |
| 5 Very High | Monthly or happening now | Exam series compromised; serious harm; sanctions |

| Score | Level | Who accepts | Action |
| --- | --- | --- | --- |
| 1 to 4 | Low | Risk owner | Accept and review yearly |
| 5 to 9 | Medium | Deputy head | Treat if cheap, otherwise accept and review each term |
| 10 to 16 | High | Headteacher, with a plan | Treat within one term |
| 20 to 25 | Very High | Cannot be accepted | Treat at once and report to the board |

## 5. Good practice

- Describe the risk, not the control. Write 'Learner data is exposed through lost laptops', not 'No encryption'.
- Score the risk as it is today, not as it will be after planned work.
- Record the source of each judgement, such as an incident, an audit or a test result.
- Keep the register in step with SimpleRisk, which holds the working copy and links risks to controls and tests.
- Close a risk only when its treatment is in place and a control test has passed.

## 6. Review and approval

The deputy head reviews the register each term. The headteacher approves residual High risks and the full register at the yearly management review.
