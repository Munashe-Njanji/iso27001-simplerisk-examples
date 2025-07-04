# A.7.9 Security of assets off-premises

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Laptops go on trips and home visits.** Sports tours and teacher training.
- **Exam scripts travel.** Moving papers between venues.
- **Rules are simple.** Never leave devices in cars, carry papers sealed.

## The control

In plain words, A.7.9 asks the organisation to protect its assets when they are off-site. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Security of assets off-premises |
| Control Long Name | Rules for school equipment and papers away from school |
| Control Number | A.7.9 |
| Control Description | School devices and sensitive papers taken off site are signed out, kept with the person or locked away, and returned on schedule. |
| Supplemental Guidance | Never left in vehicles in view; sign-out for loan devices; sealed bags for exam scripts in transit; reporting a loss within one hour. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | School equipment or papers are lost or stolen off site |
| Category | Asset management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.9 |
| Affected Assets | Laptops, tablets, exam scripts |
| Owner | Bursar (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: devices are taken home and on trips with no rules |
| Current Impact | Medium: loss of equipment and data |
| Risk Assessment | If assets are taken off site without rules, they are more likely to be lost or stolen, with the data on them. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.9 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Bursar · office, exams office |
| Mitigation Percent | 40 |
| Current Solution | No sign-out; devices left in cars. |
| Security Requirements | Off-site rules; a sign-out log for loan devices; sealed transit for scripts; quick loss reporting. |
| Security Recommendations | Remind staff before school trips. |
| Mitigation controls | A.7.9 Security of assets off-premises |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.9 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly off-site sign-out check |
| Control Name | Security of assets off-premises (A.7.9) |
| Tester · Additional Stakeholders | Bursar · exams officer |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that off-site assets are signed out and returned. |
| Approximate Time | 30 minutes |
| Tags | off-premises, assets |

**Test Steps**

1. Check the sign-out log for overdue items.
2. Check this term's script transits used sealed bags.

**Expected Results** (the pass criteria)

- No overdue items without a reason.
- Every transit used sealed bags.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sign-out log.
- The transit record.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Sign-out | Each loan | Office | Outside SimpleRisk (sign-out log) |
| Termly off-site sign-out check (the audit) | Every 90 days, raised 14 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Rules review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
