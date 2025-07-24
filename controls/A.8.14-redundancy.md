# A.8.14 Redundancy of information processing facilities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Single points of failure are common.** One router, one internet link.
- **Spares are cheap compared to downtime.** A spare switch on the shelf.
- **Failover can be tested.** Swap and time it.

## The control

In plain words, A.8.14 asks the organisation to build in enough redundancy for its information processing facilities to meet availability needs. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Redundancy of information processing facilities |
| Control Long Name | Spares and backup links for single points of failure |
| Control Number | A.8.14 |
| Control Description | Single points of failure in critical IT have a spare or a backup path, sized to the school's availability needs. |
| Supplemental Guidance | A second internet link or mobile data router; a spare switch and access point; critical services in the cloud where possible. Ties in with A.5.30 continuity. |
| Control Class · Phase · Family · Priority | Technical · Recover · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | A single device failure takes down school IT |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.14 |
| Affected Assets | Router, main switch, internet link |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: one router and one switch serve the whole school |
| Current Impact | High: a full outage until a replacement arrives |
| Risk Assessment | If there is only one router, switch or internet link, any failure stops school IT until a replacement is bought. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.14 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (spares and a second link) |
| Mitigation Owner · Team | Head of IT · bursar |
| Mitigation Percent | 40 |
| Current Solution | No spares; one internet link. |
| Security Requirements | A spare switch and access point; a backup internet route; a list of single points of failure. |
| Security Recommendations | Store spares in a different building from the main equipment. |
| Mitigation controls | A.8.14 Redundancy of information processing facilities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.14 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual redundancy test |
| Control Name | Redundancy of information processing facilities (A.8.14) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that spares and backup paths work. |
| Approximate Time | 2 hours |
| Tags | redundancy, availability |

**Test Steps**

1. List single points of failure and their spares.
2. Swap in the spare switch outside school hours and time it.
3. Fail over to the backup internet link.

**Expected Results** (the pass criteria)

- Every critical item has a spare or backup path.
- The swap and failover work within targets.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The list.
- Test notes with times.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Spare checks | Each term | IT | Outside SimpleRisk (spares list) |
| Annual redundancy test (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Design review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
