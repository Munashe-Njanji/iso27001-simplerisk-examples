# A.7.6 Working in secure areas

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Secure areas have special rules.** The exam store and server room.
- **Exam boards set rules for the store.** Two-person access, logs.
- **Behaviour inside matters.** No phones near papers, no lone visitors.

## The control

In plain words, A.7.6 asks the organisation to design and put in place security measures for working in secure areas. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Working in secure areas |
| Control Long Name | Rules for working inside the exam store and server room |
| Control Number | A.7.6 |
| Control Description | People working in secure areas follow set rules: logged entry, no unsupervised visitors, no photography, and two-person handling of exam papers where the exam board requires it. |
| Supplemental Guidance | Rules posted on the door. Phones not used near unopened exam papers. Contractors in the server room always accompanied. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Misconduct in secure areas goes unnoticed |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.6 |
| Affected Assets | Exam store, server room |
| Owner | Exams officer (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: few people enter |
| Current Impact | Very High: compromised exam papers |
| Risk Assessment | If there are no rules for working inside secure areas, exam papers or servers can be tampered with by someone who was allowed in. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.6 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (signs and staff time) |
| Mitigation Owner · Team | Exams officer · Head of IT |
| Mitigation Percent | 40 |
| Current Solution | Informal rules only. |
| Security Requirements | Posted rules; entry log; escort rule; two-person handling of exam papers. |
| Security Recommendations | Brief invigilators and exam office staff on the rules before each series. |
| Mitigation controls | A.7.6 Working in secure areas |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.6 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Exam series secure area check |
| Control Name | Working in secure areas (A.7.6) |
| Tester · Additional Stakeholders | Exams officer · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that secure area rules were followed. |
| Approximate Time | 30 minutes |
| Tags | secure-areas, exams |

**Test Steps**

1. Check rules are posted.
2. Check the entry log for escorts and two-person entries.

**Expected Results** (the pass criteria)

- Rules posted.
- Every entry follows the rules.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Photo of posted rules.
- Entry log extract.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Entry logging | Each entry | Exams office | Outside SimpleRisk (entry log) |
| Exam series secure area check (the audit) | Every 90 days, raised 14 days ahead | Exams officer | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Rules review | Once a year, and when exam board rules change | Exams officer | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
