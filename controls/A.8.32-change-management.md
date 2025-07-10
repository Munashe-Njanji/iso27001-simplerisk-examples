# A.8.32 Change management

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Small changes break things.** A router update before exams.
- **Changes need timing.** Not during exam weeks or report deadlines.
- **A change log is easy evidence.** Who changed what, when.

## The control

In plain words, A.8.32 asks the organisation to subject changes to information processing facilities and systems to change management procedures. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Change management |
| Control Long Name | Planned, approved and logged changes to key systems |
| Control Number | A.8.32 |
| Control Description | Changes to key systems are planned, approved, timed to avoid exams and deadlines, logged, and can be rolled back. |
| Supplemental Guidance | Key systems: server, router, student information system, email setup. A change freeze during exam series and report weeks. Emergency changes logged after the fact. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | A poorly planned change causes an outage at a critical time |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.32 |
| Affected Assets | Server, router, SIS |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: changes are made when convenient |
| Current Impact | High: outages during exams or reporting |
| Risk Assessment | If changes are not planned and timed, an update or configuration change can break critical systems during exams or report deadlines. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.32 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 40 |
| Current Solution | Changes made ad hoc with no record. |
| Security Requirements | A change log; approval for significant changes; a freeze calendar; a rollback plan for each change. |
| Security Recommendations | Share the freeze calendar with the exams office. |
| Mitigation controls | A.8.32 Change management |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.32 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly change log review |
| Control Name | Change management (A.8.32) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that changes followed the process. |
| Approximate Time | 30 minutes |
| Tags | change-management |

**Test Steps**

1. Review the change log for the term.
2. Check significant changes had approval and a rollback plan.
3. Check no non-emergency changes happened during freeze periods.

**Expected Results** (the pass criteria)

- Every significant change was approved with a rollback plan.
- No non-emergency change during freezes.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The change log.
- The freeze calendar.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Change logging | Each change | IT | Outside SimpleRisk (change log) |
| Termly change log review (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Process review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
