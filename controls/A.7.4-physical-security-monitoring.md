# A.7.4 Physical security monitoring

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Break-ins happen after hours.** Labs and offices hold valuable equipment.
- **Cameras deter and record.** Footage helps police and insurers.
- **Footage is personal data too.** Retention and access need rules.

## The control

In plain words, A.7.4 asks the organisation to monitor its premises continuously for unauthorised physical access. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Physical security monitoring |
| Control Long Name | Monitoring of entrances and secure areas |
| Control Number | A.7.4 |
| Control Description | Entrances and secure areas are monitored by cameras, alarms or guards, and footage is kept and accessed under set rules. |
| Supplemental Guidance | Cameras on main gate, server room door, exam store door and computer labs. Alarm on secure areas after hours. Footage kept for 30 days, viewed only by named staff, with signs telling people cameras are in use. |
| Control Class · Phase · Family · Priority | Physical · Detect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Unauthorised entry is not detected |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.4 |
| Affected Assets | Labs, server room, exam store |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: cameras exist but several are broken |
| Current Impact | High: undetected theft or tampering |
| Risk Assessment | If monitoring is missing or broken, break-ins and tampering go unnoticed and cannot be investigated. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.4 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (camera repairs or an alarm) |
| Mitigation Owner · Team | Bursar · security guard, Head of IT |
| Mitigation Percent | 40 |
| Current Solution | Several cameras broken; footage overwritten after three days. |
| Security Requirements | Working cameras on key points; 30-day retention; an access log for footage; alarm on secure areas. |
| Security Recommendations | Have the guard check camera status daily. |
| Mitigation controls | A.7.4 Physical security monitoring |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.4 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly monitoring check |
| Control Name | Physical security monitoring (A.7.4) |
| Tester · Additional Stakeholders | Bursar · Head of IT |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that cameras and alarms work and footage is kept. |
| Approximate Time | 1 hour |
| Tags | cctv, monitoring |

**Test Steps**

1. Check each camera shows a live picture.
2. Retrieve footage from 25 days ago.
3. Test the secure area alarm.
4. Check the footage access log.

**Expected Results** (the pass criteria)

- All key cameras working.
- 25-day-old footage retrieved.
- Alarm sounds.
- Every footage view is logged.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The check sheet.
- Screenshot of old footage, no faces needed.
- Access log extract.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Camera status check | Daily | Security guard | Outside SimpleRisk (guard log) |
| Monthly monitoring check (the audit) | Every 30 days, raised 5 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Coverage review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
