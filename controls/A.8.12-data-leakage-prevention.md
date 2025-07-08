# A.8.12 Data leakage prevention

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Data leaks by accident most often.** Wrong recipient, public link, personal email.
- **Email and storage tools can warn.** Many have built-in data loss settings.
- **Alerts show what happened.** Easy to review.

## The control

In plain words, A.8.12 asks the organisation to apply data leakage prevention measures to systems, networks and devices that process sensitive information. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Data leakage prevention |
| Control Long Name | Warnings and blocks on sensitive data leaving the school |
| Control Number | A.8.12 |
| Control Description | Email and cloud storage warn or block when sensitive information is sent outside the school or shared publicly, and alerts are reviewed. |
| Supplemental Guidance | Rules for learner ID numbers, exam entry files and files labelled Confidential. External email warning banner. Public sharing of Confidential folders blocked. |
| Control Class · Phase · Family · Priority | Technical · Detect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Sensitive data leaves the school by mistake |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.12 |
| Affected Assets | Email, cloud storage |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: frequent emailing of spreadsheets to personal accounts |
| Current Impact | High: learner data exposed outside the school |
| Risk Assessment | If nothing warns or blocks staff, learner and exam data is sent to wrong recipients, personal accounts or public links. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.12 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (built-in tools where licensed) |
| Mitigation Owner · Team | Head of IT · IT, data protection lead |
| Mitigation Percent | 40 |
| Current Solution | No rules; no warning banner. |
| Security Requirements | An external email banner; data loss rules for key data types; public sharing blocked for Confidential folders; monthly alert review. |
| Security Recommendations | Start in warn-only mode, then block once rules are tuned. |
| Mitigation controls | A.8.12 Data leakage prevention |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.12 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly leakage alert review |
| Control Name | Data leakage prevention (A.8.12) |
| Tester · Additional Stakeholders | Head of IT · data protection lead |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that leakage rules work and alerts are acted on. |
| Approximate Time | 1 hour |
| Tags | dlp, leakage |

**Test Steps**

1. Send a test email with a dummy learner ID to an outside address.
2. Review the month's alerts and actions.
3. Try to share a Confidential folder publicly.

**Expected Results** (the pass criteria)

- The test email is warned or blocked.
- Every alert has an action.
- Public sharing is blocked.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Screenshots of the test results.
- The alert review note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Alert triage | Daily | IT | Outside SimpleRisk (admin console) |
| Monthly leakage alert review (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Rule review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
