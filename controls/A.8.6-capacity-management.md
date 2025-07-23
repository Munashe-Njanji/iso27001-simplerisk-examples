# A.8.6 Capacity management

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Storage fills up quietly.** Then backups fail.
- **Bandwidth runs out at peak times.** Online exams and reporting days.
- **Usage graphs show trends.** Easy to check.

## The control

In plain words, A.8.6 asks the organisation to monitor and adjust the use of resources to meet current and expected capacity needs. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Capacity management |
| Control Long Name | Storage, bandwidth and licences monitored against limits |
| Control Number | A.8.6 |
| Control Description | Server storage, backup space, internet bandwidth and cloud licences are monitored, with warnings before limits are reached. |
| Supplemental Guidance | Thresholds: storage and backup warnings at 80%; bandwidth checked before online exams and report deadlines; licence counts compared with users each term. |
| Control Class · Phase · Family · Priority | Technical · Detect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Systems fail because a limit is reached |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.6 |
| Affected Assets | Server storage, backup space, internet link |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: storage near full, no monitoring |
| Current Impact | Medium: failed backups or slow systems at key times |
| Risk Assessment | If capacity is not watched, storage fills, backups fail and the internet slows to a stop at the busiest times. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.6 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 30 |
| Current Solution | Capacity checked only when something breaks. |
| Security Requirements | Monitoring with thresholds; a termly capacity note; upgrades budgeted ahead. |
| Security Recommendations | Archive old data before buying more storage. |
| Mitigation controls | A.8.6 Capacity management |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.6 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly capacity review |
| Control Name | Capacity management (A.8.6) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that capacity is monitored and below thresholds. |
| Approximate Time | 30 minutes |
| Tags | capacity |

**Test Steps**

1. Check storage and backup usage.
2. Check peak bandwidth use.
3. Compare licences with users.

**Expected Results** (the pass criteria)

- Storage and backup below 80% or with an upgrade plan.
- Licences cover users.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Usage screenshots.
- The capacity note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Usage monitoring | Weekly | IT | Outside SimpleRisk (monitoring tool) |
| Termly capacity review (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Thresholds review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
