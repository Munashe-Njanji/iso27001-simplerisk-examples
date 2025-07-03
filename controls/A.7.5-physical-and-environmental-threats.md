# A.7.5 Protecting against physical and environmental threats

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Lightning, fire and floods are real risks.** Rainy seasons and storms damage equipment.
- **Servers often sit in unsuitable rooms.** Under leaking roofs or next to kitchens.
- **Protection can be inspected.** Extinguishers, surge protection, room condition.

## The control

In plain words, A.7.5 asks the organisation to design and put in place protection against physical and environmental threats such as natural disasters and fire. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Protecting against physical and environmental threats |
| Control Long Name | Server room and labs protected from fire, water, heat and power surges |
| Control Number | A.7.5 |
| Control Description | Rooms holding critical IT have fire extinguishers suited to electrical fires, protection from water and heat, and surge and lightning protection. |
| Supplemental Guidance | Server room: CO2 extinguisher, no water pipes above, raised equipment off the floor, air conditioning or ventilation, surge protectors. Labs: surge protection and extinguishers. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Fire, water, heat or lightning damages critical IT |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.5 |
| Affected Assets | Server room, network equipment, labs |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: storms and surges are common, and the server room roof leaks |
| Current Impact | High: loss of servers and network equipment |
| Risk Assessment | If critical IT is not protected from environmental threats, a storm, leak or fire can destroy servers and network equipment. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.5 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (extinguishers, surge protection, roof repair) |
| Mitigation Owner · Team | Bursar · Head of IT, grounds staff |
| Mitigation Percent | 50 |
| Current Solution | Server on the floor; leaking roof; no CO2 extinguisher. |
| Security Requirements | CO2 extinguisher; roof repair; equipment raised; surge protection; temperature check. |
| Security Recommendations | Keep the off-site backup copy (A.8.13) as the final safeguard. |
| Mitigation controls | A.7.5 Protecting against physical and environmental threats |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.5 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly environmental inspection |
| Control Name | Protecting against physical and environmental threats (A.7.5) |
| Tester · Additional Stakeholders | Bursar · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that protections are in place and working. |
| Approximate Time | 1 hour |
| Tags | environmental, fire, power |

**Test Steps**

1. Inspect the server room for leaks, heat and equipment height.
2. Check extinguisher service dates.
3. Check surge protectors are in place on critical equipment.

**Expected Results** (the pass criteria)

- No leaks or overheating.
- Extinguishers within service date.
- Surge protection on all critical equipment.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The inspection checklist.
- Photos of the server room.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Room condition | Weekly glance | IT | Outside SimpleRisk (maintenance log) |
| Termly environmental inspection (the audit) | Every 90 days, raised 14 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year, and after any damage | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
