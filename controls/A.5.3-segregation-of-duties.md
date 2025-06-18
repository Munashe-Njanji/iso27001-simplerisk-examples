# A.5.3 Segregation of duties

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Small schools concentrate power in a few hands.** One person may collect fees, record them and bank them.
- **Marks need a second pair of eyes.** The person who enters marks should not be the only one who approves them.
- **It is a classic fraud control.** Auditors look for it first in finance.

## The control

In plain words, A.5.3 asks the organisation to separate conflicting duties and areas of responsibility. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Segregation of duties |
| Control Long Name | No single person controls a whole sensitive process |
| Control Number | A.5.3 |
| Control Description | Conflicting duties in finance, marks and exam entries are split between different people, or checked by a second person where staff numbers do not allow a split. |
| Supplemental Guidance | Finance: receiving fees, recording them and reconciling the bank are split. Marks: entry by the teacher, approval by the head of department. Exam entries: prepared by the exams office, checked by a second person before submission. IT: admins do not approve their own access. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | One person can make and hide an error or fraud |
| Category | Fraud |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.3 |
| Affected Assets | Fee receipts, marks, exam entries |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: one office clerk receives, records and banks fees |
| Current Impact | High: fraud or uncorrected errors in fees or marks |
| Risk Assessment | If one person controls a whole process, they can make or hide errors or fraud in fees, marks or exam entries without anyone noticing. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.3 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Bursar · finance office, heads of department, exams office |
| Mitigation Percent | 40 |
| Current Solution | One clerk handles fees end to end; marks approved by the person who entered them. |
| Security Requirements | A duties matrix for finance, marks and exam entries; a second check where a split is not possible; monthly bank reconciliation by someone other than the receipting clerk. |
| Security Recommendations | Rotate duties during leave so cover staff act as a check. |
| Mitigation controls | A.5.3 Segregation of duties |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.3 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly segregation check |
| Control Name | Segregation of duties (A.5.3) |
| Tester · Additional Stakeholders | Bursar · headteacher |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that conflicting duties are split or checked. |
| Approximate Time | 2 hours |
| Tags | segregation, fraud, finance |

**Test Steps**

1. Compare the duties matrix with who actually did each step this term.
2. Pick five fee receipts and trace who received, recorded and reconciled them.
3. Pick five mark sheets and check entry and approval were by different people.
4. Check the last exam entry submission had a second checker.

**Expected Results** (the pass criteria)

- No person both received and reconciled the same fees.
- Every sampled mark sheet has a separate approver.
- The exam entry has a recorded second check.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The duties matrix.
- The sampled receipts and reconciliation.
- Approval records for mark sheets and exam entries.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Duty assignments | Start of each term | Bursar | Outside SimpleRisk (duties matrix) |
| Termly segregation check (the audit) | Every 90 days, raised 14 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Matrix review | Once a year, or when staff change | Bursar and headteacher | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
