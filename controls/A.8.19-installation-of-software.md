# A.8.19 Installation of software on operational systems

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Learners install games and tools.** Lab PCs collect unwanted software.
- **Staff install free utilities.** Some bundle adware or malware.
- **Installed software is visible.** Inventory tools list it.

## The control

In plain words, A.8.19 asks the organisation to manage the installation of software on operational systems securely. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Installation of software on operational systems |
| Control Long Name | Only approved software installed, by IT |
| Control Number | A.8.19 |
| Control Description | Software on school devices is installed only by IT from an approved list, and users do not have rights to install. |
| Supplemental Guidance | An approved software list. Learners and most staff use standard accounts. Requests for new software go to IT. Installs come from official sources only. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Unapproved software brings malware or instability |
| Category | Technical vulnerability management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.19 |
| Affected Assets | Lab PCs, staff laptops |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: learners and staff install software freely |
| Current Impact | Medium: malware, licence breaches and broken PCs |
| Risk Assessment | If anyone can install software, unsafe or unlicensed programs end up on school devices, bringing malware and support problems. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.19 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 50 |
| Current Solution | Learners and staff have admin rights on most PCs. |
| Security Requirements | Standard accounts; an approved list; a request process; official sources only. |
| Security Recommendations | Re-image lab PCs each term (see A.8.9). |
| Mitigation controls | A.8.19 Installation of software on operational systems |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.19 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly installed software check |
| Control Name | Installation of software on operational systems (A.8.19) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that only approved software is installed. |
| Approximate Time | 1 hour |
| Tags | software, installation |

**Test Steps**

1. Export installed software from five lab PCs and three staff laptops.
2. Compare with the approved list.
3. Check that a learner account cannot install software.

**Expected Results** (the pass criteria)

- No unapproved software found, or each item has an approval.
- The learner account is blocked from installing.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Software exports.
- Screenshot of the blocked install.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Software requests | As requested | IT | Outside SimpleRisk (request log) |
| Termly installed software check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Approved list review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
