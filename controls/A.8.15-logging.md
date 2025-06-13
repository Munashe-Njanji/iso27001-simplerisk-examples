# A.8.15 Logging

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Without logs, incidents cannot be investigated.** Who changed a mark, and when?
- **Cloud services log by default.** The school just needs to keep and look at them.
- **Logs are the evidence for other controls.** Access, admin and incident controls rely on them.

## The control

In plain words, A.8.15 asks the organisation to produce, store, protect and analyse logs that record activities, exceptions, faults and other relevant events. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Logging |
| Control Long Name | Key systems keep logs that are protected and reviewed |
| Control Number | A.8.15 |
| Control Description | Key systems log sign-ins, admin actions and changes to marks and exam entries, logs are kept for at least 12 months, and they are reviewed regularly. |
| Supplemental Guidance | Systems: email and storage admin consoles, the student information system's audit trail, the router and the server. Logs cannot be edited by ordinary users. Unusual sign-ins and mark changes after deadlines are reviewed. |
| Control Class · Phase · Family · Priority | Technical · Detect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Misuse goes unnoticed and cannot be investigated |
| Category | Monitoring |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.15 |
| Affected Assets | Email, SIS audit trail, router, server |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: logs exist but are never looked at, and some are kept only for a week |
| Current Impact | High: unauthorised mark changes or account takeovers could not be traced |
| Risk Assessment | If logs are not kept or reviewed, account takeovers, mark tampering and data leaks go unnoticed, and the school cannot show what happened when asked. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.15 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time; storage if needed) |
| Mitigation Owner · Team | Head of IT · IT, exams officer |
| Mitigation Percent | 40 |
| Current Solution | Default logging; nobody reviews logs; router logs overwrite after a week. |
| Security Requirements | Audit trail turned on in the SIS; log retention of 12 months; a monthly review of admin and unusual sign-in events; a mark-change report after each reporting deadline. |
| Security Recommendations | Turn on email alerts for suspicious sign-ins. |
| Mitigation controls | A.8.15 Logging |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.15 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly log review check |
| Control Name | Logging (A.8.15) |
| Tester · Additional Stakeholders | Head of IT · exams officer |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that logs are kept, protected and reviewed. |
| Approximate Time | 1 hour |
| Tags | logging, monitoring |

**Test Steps**

1. Confirm logs on each key system go back at least 12 months, or to when logging started.
2. Check that the monthly review note exists for last month.
3. Run the SIS mark-change report since the last reporting deadline.
4. Pick one unusual sign-in alert and check it was followed up.

**Expected Results** (the pass criteria)

- Logs are kept for the required period on every key system.
- Last month's review note exists.
- Every mark change after the deadline has an approval.
- The sampled alert was followed up.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Screenshots of log retention settings.
- The review note.
- The mark-change report with approvals.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Alert triage | Daily | IT | Outside SimpleRisk (admin consoles) |
| Log review check (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
