# A.5.27 Learning from information security incidents

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **The same incidents repeat.** Phishing hits the same office twice.
- **Lessons turn into changes.** Each review should change a control or training.
- **Actions can be tracked.** Open actions show whether lessons stuck.

## The control

In plain words, A.5.27 asks the organisation to use knowledge gained from security incidents to strengthen and improve its controls. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Learning from information security incidents |
| Control Long Name | Each serious incident leads to a recorded lesson and action |
| Control Number | A.5.27 |
| Control Description | After every Medium or High incident, a short review records the cause, the lesson and an action with an owner and due date. |
| Supplemental Guidance | Actions can update a control, a policy, training or a risk in SimpleRisk. Open actions are reviewed each term. |
| Control Class · Phase · Family · Priority | Administrative · Recover · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | The same incidents keep happening |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.27 |
| Affected Assets | All school systems and records |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: incidents are closed without review |
| Current Impact | Medium: repeat incidents cost time and trust |
| Risk Assessment | If incidents are closed without learning from them, the same weaknesses stay in place and similar incidents happen again. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.27 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · incident lead |
| Mitigation Percent | 30 |
| Current Solution | Incidents closed with no review. |
| Security Requirements | A short review template; actions recorded with owner and date; termly follow-up of open actions. |
| Security Recommendations | Add the lessons to the next staff awareness session. |
| Mitigation controls | A.5.27 Learning from information security incidents |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.27 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly lessons follow-up |
| Control Name | Learning from information security incidents (A.5.27) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that incidents led to completed improvements. |
| Approximate Time | 1 hour |
| Tags | lessons, improvement |

**Test Steps**

1. List Medium and High incidents closed this term.
2. Check each has a review with an action.
3. Check the status of all open actions.

**Expected Results** (the pass criteria)

- Every Medium and High incident has a review and action.
- No action is overdue without a new agreed date.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Review notes.
- The action tracker.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Post-incident review | After each Medium or High incident | Incident lead | Outside SimpleRisk (review notes) |
| Termly lessons follow-up (the audit) | Every 90 days, raised 14 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Process review | Once a year | Deputy head | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
