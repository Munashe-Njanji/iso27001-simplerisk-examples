# A.8.34 Protection of information systems during audit testing

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Audits touch live systems.** Scans and tests can disrupt them.
- **Auditors need access.** It should be limited and time-bound.
- **Timing matters.** Not during exams.

## The control

In plain words, A.8.34 asks the organisation to plan and agree audit tests and other assurance activities that involve live systems with management. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Protection of information systems during audit testing |
| Control Long Name | Audit testing planned to avoid disruption |
| Control Number | A.8.34 |
| Control Description | Audits and tests on live systems are agreed in advance, timed away from exams and deadlines, use read-only or time-limited access, and access is removed afterwards. |
| Supplemental Guidance | Covers the independent review (A.5.35), vulnerability scans and supplier audits. Scope and timing approved by the headteacher. Auditor accounts expire. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Audit activity disrupts systems or leaves access behind |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.34 |
| Affected Assets | Live systems |
| Owner | Head of IT (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: audits are infrequent |
| Current Impact | Medium: disruption at a bad time or leftover auditor accounts |
| Risk Assessment | If audit testing is not planned, scans can slow or break live systems at critical times, and auditor accounts may stay open afterwards. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.34 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · headteacher |
| Mitigation Percent | 40 |
| Current Solution | Audits arranged informally. |
| Security Requirements | Approved scope and timing; read-only or time-limited access; access removed after. |
| Security Recommendations | Back up systems before any intrusive test. |
| Mitigation controls | A.8.34 Protection of information systems during audit testing |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.34 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual audit access check |
| Control Name | Protection of information systems during audit testing (A.8.34) |
| Tester · Additional Stakeholders | Head of IT · headteacher |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that audits were planned and access removed. |
| Approximate Time | 30 minutes |
| Tags | audit, assurance |

**Test Steps**

1. List audits and tests this year.
2. Check each had approved scope and timing.
3. Check auditor accounts are removed.

**Expected Results** (the pass criteria)

- Every audit was approved.
- No auditor access remains.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Approvals.
- Account lists.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Audit planning | Before each audit | Head of IT | Outside SimpleRisk (audit plan) |
| Annual audit access check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
