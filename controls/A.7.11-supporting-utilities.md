# A.7.11 Supporting utilities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Power is unreliable in many places.** Load-shedding and surges are routine.
- **IT fails when power fails.** Unless there is backup power.
- **Backup power needs testing.** Batteries age and generators need fuel.

## The control

In plain words, A.7.11 asks the organisation to protect information processing facilities from power failures and other disruptions caused by failures in supporting utilities. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Supporting utilities |
| Control Long Name | Backup power for critical IT, maintained and tested |
| Control Number | A.7.11 |
| Control Description | Critical IT has backup power sized to keep it running through typical outages and to shut down safely, and it is maintained and tested. |
| Supplemental Guidance | UPS on server, router and exams office PC; a generator or inverter with solar where possible; fuel or battery checks; safe shutdown if power runs out. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Power cuts stop or damage critical IT |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.11 |
| Affected Assets | Server, router, exams office PC |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | High: power cuts happen weekly |
| Current Impact | High: sudden shutdowns corrupt data and stop work |
| Risk Assessment | If critical IT has no backup power, frequent power cuts stop work and can corrupt data or damage equipment. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.11 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (UPS units, inverter or generator) |
| Mitigation Owner · Team | Bursar · Head of IT |
| Mitigation Percent | 50 |
| Current Solution | No UPS; equipment shuts off at each power cut. |
| Security Requirements | UPS on critical devices; inverter or generator; monthly battery and fuel checks; safe shutdown settings. |
| Security Recommendations | Consider solar with battery storage to cut running costs. |
| Mitigation controls | A.7.11 Supporting utilities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.11 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly backup power test |
| Control Name | Supporting utilities (A.7.11) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that backup power keeps critical IT running. |
| Approximate Time | 30 minutes |
| Tags | power, utilities |

**Test Steps**

1. Switch off mains to the server and router outside school hours.
2. Time how long they stay on.
3. Check generator or inverter status and fuel or charge.

**Expected Results** (the pass criteria)

- Critical IT stays on for at least the target time.
- Fuel or charge is above the minimum.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The test record.
- The maintenance log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Fuel and battery checks | Weekly | Grounds staff | Outside SimpleRisk (maintenance log) |
| Monthly backup power test (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Capacity review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
