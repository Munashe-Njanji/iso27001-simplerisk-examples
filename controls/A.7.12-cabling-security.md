# A.7.12 Cabling security

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Exposed cables get damaged.** Chairs, cleaning, rodents.
- **Open network points are a way in.** A free socket in a classroom.
- **A walk-round finds problems.** Easy to check.

## The control

In plain words, A.7.12 asks the organisation to protect power and data cables from interception, interference and damage. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Cabling security |
| Control Long Name | Network and power cables protected and unused ports disabled |
| Control Number | A.7.12 |
| Control Description | Network and power cables are run in trunking or ceilings, protected from damage, and unused network sockets in public areas are disabled. |
| Supplemental Guidance | Cables kept away from walkways. Network cabinet locked. Unused sockets in classrooms and corridors disabled at the switch. Cables labelled at both ends. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Cables are damaged or tapped |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.12 |
| Affected Assets | Network cabling, power cabling, network cabinet |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: loose cables in labs, open cabinet |
| Current Impact | Medium: outages or an unauthorised device on the network |
| Risk Assessment | If cabling is exposed and sockets are live, cables are damaged and anyone can plug a device into the network. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.12 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (trunking and labels) |
| Mitigation Owner · Team | Head of IT · IT, grounds staff |
| Mitigation Percent | 40 |
| Current Solution | Loose cables; unlocked network cabinet; live sockets everywhere. |
| Security Requirements | Trunking; a locked cabinet; unused sockets disabled; labels. |
| Security Recommendations | Map sockets to switch ports to make disabling easy. |
| Mitigation controls | A.7.12 Cabling security |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.12 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual cabling walk-round |
| Control Name | Cabling security (A.7.12) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that cabling is protected and unused ports are off. |
| Approximate Time | 1 hour |
| Tags | cabling, physical |

**Test Steps**

1. Walk labs and corridors looking for exposed cables.
2. Check the cabinet is locked.
3. Plug a test laptop into three unused sockets.

**Expected Results** (the pass criteria)

- No exposed cables in walkways.
- Cabinet locked.
- Unused sockets give no network access.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The walk-round sheet.
- Test notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Cabling repairs | As found | IT | Outside SimpleRisk (maintenance log) |
| Annual cabling walk-round (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
