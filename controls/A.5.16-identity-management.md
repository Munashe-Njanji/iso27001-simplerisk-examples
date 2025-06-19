# A.5.16 Identity management

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **One person, one account.** Shared and duplicate accounts hide who did what.
- **Schools have many identities.** Staff, learners, parents, contractors and temporary invigilators.
- **Account lists can be checked.** Duplicates and orphans show up quickly.

## The control

In plain words, A.5.16 asks the organisation to manage the full life cycle of identities. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Identity management |
| Control Long Name | Every account belongs to one known person |
| Control Number | A.5.16 |
| Control Description | Each user has one unique account per system, created from an approved request and linked to a person in the staff or learner records. |
| Supplemental Guidance | Account names follow a standard pattern. Temporary accounts for invigilators and contractors have an end date. Generic accounts exist only where unavoidable, with a named owner. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Accounts cannot be traced to a person |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.16 |
| Affected Assets | Email, student information system, lab PCs |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: duplicate and generic accounts exist from past years |
| Current Impact | Medium: actions cannot be traced and old accounts can be misused |
| Risk Assessment | If accounts are duplicated, shared or orphaned, the school cannot tell who did what, and unused accounts become an easy way in. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.16 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, office |
| Mitigation Percent | 40 |
| Current Solution | Accounts created ad hoc; old learner accounts never removed. |
| Security Requirements | A naming standard; accounts created only from HR or enrolment records; end dates on temporary accounts; a yearly clean-up of learner accounts after leavers. |
| Security Recommendations | Sync accounts from the student information system where possible. |
| Mitigation controls | A.5.16 Identity management |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.16 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly identity reconciliation |
| Control Name | Identity management (A.5.16) |
| Tester · Additional Stakeholders | Head of IT · office |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that every account belongs to one current person. |
| Approximate Time | 2 hours |
| Tags | identity, accounts |

**Test Steps**

1. Export accounts from email and the student information system.
2. Match them to staff and learner records.
3. List generic and temporary accounts with owners and end dates.

**Expected Results** (the pass criteria)

- Every account matches one current person, or a named owner for generic ones.
- No temporary account is past its end date.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The reconciliation sheet.
- The generic and temporary account list.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Account creation | Each joiner | IT | Outside SimpleRisk (each system) |
| Termly identity reconciliation (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Naming standard review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
