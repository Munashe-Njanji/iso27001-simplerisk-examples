# A.7.7 Clear desk and clear screen

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Exam papers and mark sheets are physical.** They sit in offices and staffrooms that learners and visitors pass through.
- **Classroom screens are public.** A teacher's email or the marks system can end up on a projector.
- **It is simple to check.** A walk-through after school gives clear, photographable evidence.

## The control

In plain words, A.7.7 asks the organisation to set and enforce clear desk rules for papers and removable media, and clear screen rules for computers. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Clear desk and clear screen |
| Control Long Name | Sensitive papers are locked away and screens lock when unattended |
| Control Number | A.7.7 |
| Control Description | Sensitive papers and removable media are locked away when not in use, and screens lock when staff step away. |
| Supplemental Guidance | Applies to the exams office, staffroom, offices and classroom PCs connected to projectors. Confidential exam papers are kept in secure storage as the exam board requires. Screens lock after five minutes without use. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Confidential papers or unlocked screens are seen by learners or visitors |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.7 |
| Affected Assets | Exam papers, mark sheets, staff PCs, classroom PCs |
| Owner | Exams officer (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: papers are left on desks and classroom PCs stay signed in |
| Current Impact | High: a compromised exam paper or exposed learner data has serious consequences |
| Risk Assessment | If papers are left out or screens stay unlocked, learners or visitors can see exam materials, marks or personal data, which could compromise an exam series or breach privacy. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.7 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (lockable cabinets and shredding bins) |
| Mitigation Owner · Team | Exams officer · exams office, Head of IT |
| Mitigation Percent | 50 |
| Current Solution | Papers left on desks overnight; classroom PCs stay signed in; teacher email shows on projectors. |
| Security Requirements | Lockable storage in each office; a five-minute screen lock set by policy; exam papers kept in the secure store with an access log; an end-of-day check in the exams office. |
| Security Recommendations | A separate display profile for projectors; shredding bins in the staffroom and offices. |
| Mitigation controls | A.7.7 Clear desk and clear screen |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.7 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly clear desk walk-through |
| Control Name | Clear desk and clear screen (A.7.7) |
| Tester · Additional Stakeholders | Exams officer · Head of IT |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that sensitive papers are locked away and screens lock when unattended. |
| Approximate Time | 1 hour |
| Tags | clear-desk, physical, exams |

**Test Steps**

1. After school, walk the exams office, staffroom, bursary and three classrooms.
2. Count any sensitive papers or removable media left out, and photograph them without capturing personal data.
3. Check five PCs to see whether they are locked or lock within five minutes.
4. Check the secure store's access log for the month.

**Expected Results** (the pass criteria)

- No exam material outside secure storage.
- No more than two other sensitive items found across all areas.
- All five PCs locked or set to lock within five minutes.
- Every opening of the secure store is in the access log.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The dated walk-through checklist.
- Photos of anything found, with no personal data visible.
- A copy of the secure store access log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| End-of-day check | Daily, in the exams office | Exams office staff | Outside SimpleRisk (checklist) |
| Walk-through (the audit) | Every 30 days, raised 5 days ahead, plus before each exam series | Exams officer | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year, and after any exam security incident | Exams officer and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
