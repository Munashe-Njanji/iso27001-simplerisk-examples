# A.6.2 Terms and conditions of employment

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Contracts set expectations from day one.** Security duties belong in them.
- **Exam confidentiality must be enforceable.** It needs to be a contract term.
- **Contracts can be sampled.** Clause checks are quick.

## The control

In plain words, A.6.2 asks the organisation's employment contracts to state the staff's and the organisation's responsibilities for information security. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Terms and conditions of employment |
| Control Long Name | Security duties are in every employment contract |
| Control Number | A.6.2 |
| Control Description | Employment contracts and contractor agreements include duties for information security, data protection and exam confidentiality. |
| Supplemental Guidance | Standard clauses: follow the security policies, protect learner data, keep exam materials confidential, report incidents, return assets. Added to new contracts and at renewal. |
| Control Class · Phase · Family · Priority | Administrative · Protect · People · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Security duties cannot be enforced with staff |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.2 |
| Affected Assets | Staff contracts |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: contracts are silent on security |
| Current Impact | Medium: misconduct is hard to act on |
| Risk Assessment | If contracts do not set security duties, the school has a weak basis for expecting or enforcing them. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.2 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time; legal review if needed) |
| Mitigation Owner · Team | Headteacher · HR |
| Mitigation Percent | 30 |
| Current Solution | Contracts mention confidentiality only in general terms. |
| Security Requirements | Standard security clauses in contracts; acknowledgement at induction. |
| Security Recommendations | Include contractors and volunteers. |
| Mitigation controls | A.6.2 Terms and conditions of employment |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.2 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual contract clause check |
| Control Name | Terms and conditions of employment (A.6.2) |
| Tester · Additional Stakeholders | Headteacher · HR |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that contracts include security duties. |
| Approximate Time | 1 hour |
| Tags | contracts, hr |

**Test Steps**

1. Pick five staff contracts issued this year.
2. Check each for the standard clauses.

**Expected Results** (the pass criteria)

- All five contracts include the clauses.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sample sheet, with no personal details.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| New contracts | Each new hire | HR | Outside SimpleRisk (contracts) |
| Annual contract clause check (the audit) | Every 365 days, raised 30 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Clause review | Once a year | Headteacher | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
