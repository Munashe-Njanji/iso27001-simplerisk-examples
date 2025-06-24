# A.5.29 Information security during disruption

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Shortcuts happen in a crisis.** During outages, staff email files to personal accounts.
- **Exam season raises the stakes.** Disruption during exams tempts unsafe workarounds.
- **Plans can say what stays the same.** Security rules that still apply in a crisis.

## The control

In plain words, A.5.29 asks the organisation to plan how to keep information security at an appropriate level during disruption. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security during disruption |
| Control Long Name | Security rules that still apply during disruption |
| Control Number | A.5.29 |
| Control Description | The continuity plan states which security rules stay in force during disruption and gives safe workarounds, so staff do not invent unsafe ones. |
| Supplemental Guidance | Covers outages, building closure and remote teaching. Safe workarounds: school mobile hotspot instead of personal accounts, paper registers locked away, exam materials kept in the secure store. |
| Control Class · Phase · Family · Priority | Administrative · Respond · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Security is dropped during disruptions |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.29 |
| Affected Assets | Learner data, exam materials |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: staff improvise during outages |
| Current Impact | High: data sent to personal accounts or exam papers left unsecured |
| Risk Assessment | If the plan does not cover security during disruption, staff use personal email, unsecured devices or open rooms to keep working, exposing data and exam materials. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.29 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · Head of IT, exams officer |
| Mitigation Percent | 30 |
| Current Solution | Continuity covered only as 'carry on as best you can'. |
| Security Requirements | A section in the continuity plan on security during disruption; approved workarounds; a check after each disruption. |
| Security Recommendations | Include one disruption scenario in the yearly tabletop exercise. |
| Mitigation controls | A.5.29 Information security during disruption |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.29 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Post-disruption security check |
| Control Name | Information security during disruption (A.5.29) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that security held during the year's disruptions. |
| Approximate Time | 1 hour |
| Tags | disruption, continuity |

**Test Steps**

1. List disruptions this year.
2. For each, check whether approved workarounds were used.
3. Check that no learner data was sent to personal accounts during them.

**Expected Results** (the pass criteria)

- Approved workarounds were used for each disruption.
- No learner data went to personal accounts.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The disruption list with notes.
- Email search results.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Workaround use | During each disruption | All staff | Outside SimpleRisk (continuity plan) |
| Post-disruption security check (the audit) | Every 365 days, raised 30 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Plan section review | Once a year | Deputy head | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
