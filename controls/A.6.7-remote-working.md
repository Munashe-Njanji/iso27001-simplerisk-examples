# A.6.7 Remote working

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Teachers mark and plan at home.** Learner data leaves the school on laptops and phones.
- **Home networks and shared devices are uncontrolled.** Family members may use the same computer.
- **Clear rules are easy to check.** Device settings and signed agreements give evidence.

## The control

In plain words, A.6.7 asks the organisation to put security measures in place when people work remotely, to protect information accessed, processed or stored outside its premises. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Remote working |
| Control Long Name | Rules and device settings for working away from school |
| Control Number | A.6.7 |
| Control Description | Staff who work away from school use school accounts and protected devices, keep learner data in school storage, and follow written remote working rules. |
| Supplemental Guidance | No learner data on personal USB sticks or home computers. School laptops encrypted with a screen lock. Printing learner data at home avoided. Public Wi-Fi only with care, through school accounts protected by MFA. |
| Control Class · Phase · Family · Priority | Administrative · Protect · People · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Learner data is exposed when staff work from home |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.7 |
| Affected Assets | Staff laptops, phones, mark sheets |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: staff copy mark sheets to home computers and USB sticks |
| Current Impact | Medium: lost or shared devices expose learner data |
| Risk Assessment | If staff take learner data home on unprotected devices, it can be seen by others, lost or stolen, and the school cannot get it back or wipe it. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.7 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, heads of department |
| Mitigation Percent | 40 |
| Current Solution | Mark sheets copied to personal laptops and USB sticks; no rules. |
| Security Requirements | Written remote working rules; school laptop encryption; access to school storage from home through the cloud with MFA; USB copies of learner data banned. |
| Security Recommendations | Make it easy to work from school storage so copying is not needed. |
| Mitigation controls | A.6.7 Remote working |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.7 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly remote working check |
| Control Name | Remote working (A.6.7) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that staff work remotely within the rules. |
| Approximate Time | 2 hours |
| Tags | remote-working, endpoints |

**Test Steps**

1. Check encryption status on all school laptops from device management, or on 10 by hand.
2. Compare remote working rule acknowledgements with the staff list.
3. Ask five staff how they reach mark sheets from home.

**Expected Results** (the pass criteria)

- All school laptops are encrypted.
- At least 95% of staff have acknowledged the rules.
- At least four of five staff use school storage, not copies.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The encryption report or sample sheet.
- The acknowledgement record.
- Staff check notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Rule acknowledgement | Each new staff member | Office | Outside SimpleRisk (acknowledgement record) |
| Remote working check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Rules review | Once a year | Head of IT and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
