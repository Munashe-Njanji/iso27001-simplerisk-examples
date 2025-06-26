# A.5.36 Compliance with policies, rules and standards for information security

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Policies only matter if followed.** Managers check their own areas.
- **It ties the other controls together.** A single check across many rules.
- **Findings are concrete.** Each non-compliance gets a fix.

## The control

In plain words, A.5.36 asks the organisation to review regularly that its information security policies, topic policies, rules and standards are being followed. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Compliance with policies, rules and standards for information security |
| Control Long Name | Managers check compliance in their own areas |
| Control Number | A.5.36 |
| Control Description | Each head of department and office lead checks compliance with security rules in their area each term and records any gaps and fixes. |
| Supplemental Guidance | A short checklist per area: clear desk, screen locks, data storage, access, training. Results go to the deputy head. |
| Control Class · Phase · Family · Priority | Administrative · Detect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Security rules are ignored in day-to-day work |
| Category | Compliance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.36 |
| Affected Assets | All departments |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: no one checks whether rules are followed |
| Current Impact | Medium: controls exist on paper only |
| Risk Assessment | If compliance is not checked, rules are quietly ignored, and the school's controls exist only on paper. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.36 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · heads of department, office leads |
| Mitigation Percent | 30 |
| Current Solution | No compliance checks. |
| Security Requirements | A termly checklist per area; a summary to the deputy head; fixes tracked. |
| Security Recommendations | Rotate one area's check to a colleague from another area each term. |
| Mitigation controls | A.5.36 Compliance with policies, rules and standards for information security |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.36 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly compliance self-check |
| Control Name | Compliance with policies, rules and standards for information security (A.5.36) |
| Tester · Additional Stakeholders | Deputy head · heads of department |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that every area checked compliance and fixed gaps. |
| Approximate Time | 2 hours |
| Tags | compliance, self-assessment |

**Test Steps**

1. Collect each area's checklist.
2. Check every area submitted.
3. Check gaps have a fix and owner.

**Expected Results** (the pass criteria)

- Every area submitted its checklist.
- Every gap has a fix with an owner.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Completed checklists.
- The gaps and fixes summary.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Area checks | Each term | Heads of department | Outside SimpleRisk (checklists) |
| Termly compliance self-check (the audit) | Every 90 days, raised 14 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Checklist review | Once a year | Deputy head | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
