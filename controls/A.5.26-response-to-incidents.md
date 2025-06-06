# A.5.26 Response to information security incidents

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Planning is not the same as doing.** A.5.24 covers the plan; this covers what actually happens.
- **Real incidents leave a record.** The log shows whether each one was contained and closed.
- **Deadlines matter.** Data breaches and exam incidents have reporting deadlines.

## The control

In plain words, A.5.26 asks the organisation to respond to information security incidents in line with its documented procedures. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Response to information security incidents |
| Control Long Name | Incidents are logged, contained, reported and closed |
| Control Number | A.5.26 |
| Control Description | Every reported incident is logged, assessed, contained and closed by the incident lead following the plan, with required notifications made on time. |
| Supplemental Guidance | Each log entry records: when reported, who handled it, severity, actions, notifications (parents, regulator, exam board) and a closing note with lessons learned. |
| Control Class · Phase · Family · Priority | Administrative · Respond · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Incidents are not contained or reported on time |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.26 |
| Affected Assets | All school systems and records |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: incidents are handled informally, and some are never closed |
| Current Impact | High: late containment or missed notifications increase harm and penalties |
| Risk Assessment | If incidents are not handled to the plan, they spread, notifications to the regulator or exam board are missed, and the same problems happen again. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.26 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · incident lead, Head of IT |
| Mitigation Percent | 40 |
| Current Solution | Incidents handled by whoever is around; no log. |
| Security Requirements | An incident log; severity levels; notification deadlines listed in the plan; a closing review for every High incident. |
| Security Recommendations | Share a short anonymised lessons note with staff after serious incidents. |
| Mitigation controls | A.5.26 Response to information security incidents |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.26 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly incident log review |
| Control Name | Response to information security incidents (A.5.26) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that real incidents were handled to the plan. |
| Approximate Time | 1 hour |
| Tags | incident, response |

**Test Steps**

1. Export the incident log for the term.
2. For each incident, check severity, actions and closing note.
3. For each incident that needed a notification, check the date it was made against the deadline.
4. Check that High incidents have a closing review.

**Expected Results** (the pass criteria)

- Every incident is closed with a note, or open with an owner and next step.
- Every required notification was made by its deadline.
- Every High incident has a closing review.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The incident log export.
- Copies of notifications made.
- Closing review notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Incident handling | Each incident | Incident lead | Outside SimpleRisk (incident log) |
| Log review (the audit) | Every 90 days, raised 14 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Headteacher | Risk Management → Perform Reviews |
| Procedure review | Once a year, and after every High incident | Senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
