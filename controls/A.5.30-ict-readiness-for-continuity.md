# A.5.30 ICT readiness for business continuity

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Power cuts and outages are regular events.** Schools need to keep teaching and running exams through them.
- **Exam days cannot move.** IT needed on exam day must have a fallback.
- **It builds on backup.** A.8.13 restores data; this keeps services running.

## The control

In plain words, A.5.30 asks the organisation to plan, put in place, maintain and test IT readiness based on its business continuity objectives. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | ICT readiness for business continuity |
| Control Long Name | IT continuity plan for critical services, tested each year |
| Control Number | A.5.30 |
| Control Description | Critical IT services have recovery targets, a fallback for outages, and a continuity plan tested once a year. |
| Supplemental Guidance | Critical services: internet, email, the student information system and exam office systems. Fallbacks include backup power (UPS or generator) for the server and router, a mobile data hotspot, and paper registers. |
| Control Class · Phase · Family · Priority | Technical · Recover · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | A power or internet outage stops critical school services |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.30 |
| Affected Assets | Server, router, internet link, student information system |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | High: power cuts and internet outages happen regularly |
| Current Impact | High: an outage on exam or reporting deadline days can cause missed submissions |
| Risk Assessment | If critical IT has no fallback, a power or internet outage can stop registers, exam office work and deadline submissions, with no plan for how to carry on. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.30 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (UPS, mobile data and staff time) |
| Mitigation Owner · Team | Head of IT · IT, bursar |
| Mitigation Percent | 40 |
| Current Solution | No UPS on the server; no backup internet; no written plan. |
| Security Requirements | UPS on server and router; a backup internet route; a one-page continuity plan per critical service; recovery targets agreed with data owners. |
| Security Recommendations | Keep a printed contact list and paper registers ready for long outages. |
| Mitigation controls | A.5.30 ICT readiness for business continuity |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.30 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual continuity test |
| Control Name | ICT readiness for business continuity (A.5.30) |
| Tester · Additional Stakeholders | Head of IT · exams officer, bursar |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that critical services keep running or recover within targets during an outage. |
| Approximate Time | 3 hours |
| Tags | continuity, resilience |

**Test Steps**

1. Outside school hours, switch off mains power to the server and router and time how long the UPS keeps them running.
2. Disconnect the main internet link and switch to the backup route.
3. Have the exams officer open the exam office system over the backup route.
4. Record times and any problems against the recovery targets.

**Expected Results** (the pass criteria)

- The UPS keeps the server and router running for the target time.
- The backup internet route works within 15 minutes.
- The exam office system is usable over the backup route.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The test record with times.
- Screenshots of service access on the backup route.
- The current continuity plan.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| UPS and backup link checks | Monthly | IT | Outside SimpleRisk (maintenance log) |
| Continuity test (the audit) | Every 365 days, raised 30 days ahead, before the main exam series | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Bursar | Risk Management → Perform Reviews |
| Plan review | Once a year, and after every major outage | Head of IT and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
