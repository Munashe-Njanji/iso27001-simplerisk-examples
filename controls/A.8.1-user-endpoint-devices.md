# A.8.1 User endpoint devices

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Staff laptops hold the most data.** Mark sheets, reports and email live on them.
- **Devices travel.** They go home, to meetings and on trips.
- **Settings can be checked centrally.** Device management shows encryption, lock and update status.

## The control

In plain words, A.8.1 asks the organisation to protect information stored on, processed by or reachable through user devices. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | User endpoint devices |
| Control Long Name | Staff devices have a secure baseline |
| Control Number | A.8.1 |
| Control Description | School laptops, tablets and phones that reach school data have encryption, a screen lock, current updates and the ability to be wiped remotely. |
| Supplemental Guidance | Baseline: full-disk encryption, a PIN or password with a five-minute lock, automatic updates, anti-malware, and enrolment in device management where available. Personal phones reaching school email need a screen lock. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Lost or stolen staff devices expose school data |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.1 |
| Affected Assets | Staff laptops, tablets, phones with school email |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: devices travel daily and some have no lock |
| Current Impact | High: an unlocked lost laptop gives access to email and learner data |
| Risk Assessment | If staff devices lack encryption and a lock, a lost or stolen device gives whoever finds it access to school email, files and learner data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.1 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (built-in tools and staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 50 |
| Current Solution | Some laptops encrypted; no remote wipe; phones reach email with no lock required. |
| Security Requirements | Encryption on all school laptops; device management enrolment; a screen lock policy; remote wipe for lost devices; a lock required for phones on school email. |
| Security Recommendations | Report lost devices through the incident route within one hour. |
| Mitigation controls | A.8.1 User endpoint devices |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.1 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly device baseline check |
| Control Name | User endpoint devices (A.8.1) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that staff devices meet the baseline. |
| Approximate Time | 2 hours |
| Tags | endpoints, devices |

**Test Steps**

1. Export compliance status from device management, or check 10 devices by hand.
2. Check encryption, screen lock, update status and anti-malware on each.
3. Check that the email system blocks phones without a lock.
4. Test remote wipe on a spare device.

**Expected Results** (the pass criteria)

- At least 95% of devices meet the full baseline.
- Phones without a lock cannot reach school email.
- Remote wipe works.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The compliance export or sample sheet.
- The email device policy screenshot.
- The remote wipe test note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Device setup | Each new or reassigned device | IT | Outside SimpleRisk (device management) |
| Baseline check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Baseline review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
