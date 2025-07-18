# A.6.4 Disciplinary process

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Rules need consequences.** Otherwise they are suggestions.
- **Fairness matters.** A known process protects staff and the school.
- **It already exists in HR.** It just needs to mention security.

## The control

In plain words, A.6.4 asks the organisation to formalise and communicate a disciplinary process for staff who breach information security policy. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Disciplinary process |
| Control Long Name | Security breaches handled through the disciplinary process |
| Control Number | A.6.4 |
| Control Description | The staff disciplinary policy covers information security breaches, staff are told about it, and it is applied fairly. |
| Supplemental Guidance | Policy distinguishes honest mistakes (training) from negligence and deliberate misuse. Staff are informed at induction. Learner behaviour policy covers misuse of school IT. |
| Control Class · Phase · Family · Priority | Administrative · Respond · People · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 20 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Serious breaches have no consequences |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.4 |
| Affected Assets | All staff |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: most breaches are mistakes |
| Current Impact | Medium: deliberate misuse goes unchecked |
| Risk Assessment | If the disciplinary process does not cover security, deliberate misuse cannot be handled consistently, and rules lose force. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.4 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Headteacher · HR |
| Mitigation Percent | 20 |
| Current Solution | Disciplinary policy silent on security. |
| Security Requirements | Add security breaches to the disciplinary and learner behaviour policies; tell staff at induction. |
| Security Recommendations | Pair it with a clear message that reporting mistakes early is encouraged. |
| Mitigation controls | A.6.4 Disciplinary process |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.4 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual disciplinary policy check |
| Control Name | Disciplinary process (A.6.4) |
| Tester · Additional Stakeholders | Headteacher · HR |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that the policy covers security and staff know it. |
| Approximate Time | 30 minutes |
| Tags | hr, discipline |

**Test Steps**

1. Check the policy text covers security breaches.
2. Check the induction pack mentions it.

**Expected Results** (the pass criteria)

- The policy covers security breaches.
- The induction pack mentions it.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Policy extract.
- Induction pack extract.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Policy communication | Each joiner | HR | Outside SimpleRisk (induction pack) |
| Annual disciplinary policy check (the audit) | Every 365 days, raised 30 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Policy review | Once a year | Headteacher | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
