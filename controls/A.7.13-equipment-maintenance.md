# A.7.13 Equipment maintenance

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Old equipment fails without warning.** Especially in dusty, hot rooms.
- **Maintenance contractors see data.** They need supervision.
- **A service log is clear evidence.** Dates and work done.

## The control

In plain words, A.7.13 asks the organisation to maintain equipment correctly so that information stays available, intact and confidential. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Equipment maintenance |
| Control Long Name | Critical equipment serviced on schedule under supervision |
| Control Number | A.7.13 |
| Control Description | Servers, network equipment, UPS units and copiers are serviced on a schedule, and contractors are supervised when working on equipment holding school data. |
| Supplemental Guidance | A maintenance schedule; a service log; contractors sign in and are accompanied; drives removed or wiped before equipment leaves for repair. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Poorly maintained equipment fails or leaks data during repair |
| Category | Asset management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.13 |
| Affected Assets | Server, switches, UPS, copiers |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: equipment serviced only when it breaks |
| Current Impact | Medium: outages and data on equipment sent for repair |
| Risk Assessment | If equipment is not maintained, it fails unexpectedly, and equipment sent away for repair may carry school data with it. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.13 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time and service fees) |
| Mitigation Owner · Team | Head of IT · IT, bursar |
| Mitigation Percent | 40 |
| Current Solution | Repairs only after breakdown; laptops sent to repair shops with data. |
| Security Requirements | A maintenance schedule; a service log; supervision of contractors; wipe or remove drives before repair. |
| Security Recommendations | Clean dust from lab PCs each holiday. |
| Mitigation controls | A.7.13 Equipment maintenance |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.13 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly maintenance check |
| Control Name | Equipment maintenance (A.7.13) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that maintenance is on schedule and repairs are handled securely. |
| Approximate Time | 30 minutes |
| Tags | maintenance |

**Test Steps**

1. Compare the service log with the schedule.
2. Check this term's repairs for drive handling.

**Expected Results** (the pass criteria)

- No critical item is overdue for service.
- Every repair sent off site had its drive removed or wiped.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The service log.
- Repair records.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Servicing | As scheduled | IT or contractor | Outside SimpleRisk (service log) |
| Termly maintenance check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Schedule review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
