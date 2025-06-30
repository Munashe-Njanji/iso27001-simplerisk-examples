# A.6.5 Responsibilities after termination or change of employment

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Duties do not end on the last day.** Exam confidentiality continues.
- **Leavers know sensitive things.** Unreleased results, internal matters.
- **A signed reminder is evidence.** Collected at exit.

## The control

In plain words, A.6.5 asks the organisation to define, communicate and enforce the security duties that remain after someone leaves or changes role. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Responsibilities after termination or change of employment |
| Control Long Name | Leavers are reminded of their continuing duties |
| Control Number | A.6.5 |
| Control Description | Leavers and staff changing roles are reminded in writing of the duties that continue, such as confidentiality of learner and exam information, and sign to confirm. |
| Supplemental Guidance | Covered in the exit checklist and contract. Role changers are reminded about information from their previous role. |
| Control Class · Phase · Family · Priority | Administrative · Protect · People · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Former staff disclose confidential school information |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.5 |
| Affected Assets | Learner data, exam information |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: most leave on good terms |
| Current Impact | Medium: disclosure of exam or learner information |
| Risk Assessment | If leavers are not reminded of continuing duties, confidential exam or learner information may be disclosed after they go. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.5 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Headteacher · HR |
| Mitigation Percent | 30 |
| Current Solution | No exit reminder. |
| Security Requirements | A continuing duties statement in the exit checklist; signature collected. |
| Security Recommendations | Mention it in the exit conversation. |
| Mitigation controls | A.6.5 Responsibilities after termination or change of employment |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.5 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly exit reminder check |
| Control Name | Responsibilities after termination or change of employment (A.6.5) |
| Tester · Additional Stakeholders | Headteacher · HR |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that leavers signed the reminder. |
| Approximate Time | 30 minutes |
| Tags | leavers, confidentiality |

**Test Steps**

1. List leavers this term.
2. Check each has a signed reminder.

**Expected Results** (the pass criteria)

- Every leaver signed the reminder.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Signed reminders or the exit checklist.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Exit reminders | Each leaver | HR | Outside SimpleRisk (exit checklist) |
| Termly exit reminder check (the audit) | Every 90 days, raised 14 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Statement review | Once a year | Headteacher | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
