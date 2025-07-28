# A.8.18 Use of privileged utility programs

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Some tools can bypass controls.** Password reset tools, disk editors, remote control apps.
- **Learners find them online.** And bring them on USB sticks.
- **Restricting them is simple.** Standard accounts and app control.

## The control

In plain words, A.8.18 asks the organisation to restrict and tightly control the use of utility programs that can override system and application controls. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Use of privileged utility programs |
| Control Long Name | Powerful utilities available only to IT |
| Control Number | A.8.18 |
| Control Description | Tools that can bypass security, such as password reset, registry and remote control tools, are installed only where needed and usable only by IT staff. |
| Supplemental Guidance | Remote support tools limited to IT accounts with MFA; command-line and registry tools blocked for learners; a list of approved utilities. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Utilities are used to bypass school controls |
| Category | Technical vulnerability management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.18 |
| Affected Assets | Lab PCs, staff laptops |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: learners can run tools from USB sticks |
| Current Impact | Medium: bypassed filters and settings |
| Risk Assessment | If anyone can run powerful utilities, learners or attackers can bypass filters, reset passwords or take remote control of PCs. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.18 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 40 |
| Current Solution | Remote control app installed on all PCs with a shared password. |
| Security Requirements | An approved utilities list; restricted use; remote support only through IT accounts with MFA. |
| Security Recommendations | Log remote support sessions. |
| Mitigation controls | A.8.18 Use of privileged utility programs |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.18 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly utilities check |
| Control Name | Use of privileged utility programs (A.8.18) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that utilities are restricted. |
| Approximate Time | 30 minutes |
| Tags | utilities, hardening |

**Test Steps**

1. Try to open command and registry tools as a learner.
2. Check which accounts can use the remote support tool.

**Expected Results** (the pass criteria)

- Learner accounts are blocked.
- Only IT accounts with MFA can use remote support.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Screenshots of the blocks.
- Remote tool user list.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Approved list upkeep | As needed | IT | Outside SimpleRisk (approved list) |
| Termly utilities check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
