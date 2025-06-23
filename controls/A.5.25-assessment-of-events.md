# A.5.25 Assessment and decision on information security events

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Not every report is an incident.** A spam email is not a breach.
- **Triage saves effort.** Clear criteria decide what gets the full response.
- **Decisions are recorded.** The log shows why each report was or was not escalated.

## The control

In plain words, A.5.25 asks the organisation to assess reported security events and decide whether they count as incidents. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Assessment and decision on information security events |
| Control Long Name | Every report is triaged against set criteria |
| Control Number | A.5.25 |
| Control Description | Every reported security event is assessed within one working day against written criteria and recorded as an incident or closed with a reason. |
| Supplemental Guidance | Criteria: personal data involved, exam materials affected, systems unavailable, money involved, or likely to repeat. Severity levels: Low, Medium, High. High events go to the incident lead at once. |
| Control Class · Phase · Family · Priority | Administrative · Detect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Serious events are missed or minor ones overwhelm staff |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.25 |
| Affected Assets | Incident response |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: reports are judged ad hoc |
| Current Impact | Medium: missed incidents grow; false alarms waste time |
| Risk Assessment | Without set criteria, serious events may be dismissed and minor ones treated as crises, delaying the response to real incidents. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.25 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · incident lead |
| Mitigation Percent | 40 |
| Current Solution | Reports judged by whoever receives them. |
| Security Requirements | Written criteria and severity levels; a triage step logged within one working day. |
| Security Recommendations | Review closed events each term for any that should have been escalated. |
| Mitigation controls | A.5.25 Assessment and decision on information security events |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.25 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly event triage review |
| Control Name | Assessment and decision on information security events (A.5.25) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that reports were assessed on time and correctly. |
| Approximate Time | 1 hour |
| Tags | events, triage |

**Test Steps**

1. List all reported events this term.
2. Check each was assessed within one working day.
3. Re-assess five closed events against the criteria.

**Expected Results** (the pass criteria)

- Every event was assessed within one working day.
- All five re-assessments agree with the original decision.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The event log.
- Re-assessment notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Triage | Each report | Incident lead | Outside SimpleRisk (event log) |
| Termly event triage review (the audit) | Every 90 days, raised 14 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Criteria review | Once a year | Deputy head | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
