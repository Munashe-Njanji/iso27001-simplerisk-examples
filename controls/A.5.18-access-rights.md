# A.5.18 Access rights

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Access grows over time.** Teachers who change roles keep old permissions.
- **Approval matters.** Data owners, not IT, should decide who sees their data.
- **Requests leave a trail.** Approved requests are easy to sample.

## The control

In plain words, A.5.18 asks the organisation to provide, review, change and remove access rights in line with its access control policy and rules. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Access rights |
| Control Long Name | Access granted and changed only with owner approval |
| Control Number | A.5.18 |
| Control Description | Every grant or change of access to a school system is requested, approved by the data owner, carried out by IT and recorded. |
| Supplemental Guidance | Requests name the person, the system, the level of access and the reason. Data owners approve. IT records the change date. Role changes trigger removal of old access. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Access is granted without approval or never removed |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.18 |
| Affected Assets | Student information system, finance, shared drives |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | High: access is granted on verbal requests |
| Current Impact | High: staff see or change data they should not |
| Risk Assessment | If access is granted without approval and not removed on role changes, people build up permissions they should not have. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.18 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, data owners |
| Mitigation Percent | 40 |
| Current Solution | Access granted on verbal requests; no record. |
| Security Requirements | A request form; owner approval; a change record; removal of old access on role change. |
| Security Recommendations | Use groups by role rather than individual permissions. |
| Mitigation controls | A.5.18 Access rights |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.18 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly access request sample |
| Control Name | Access rights (A.5.18) |
| Tester · Additional Stakeholders | Head of IT · data owners |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that access changes were approved and recorded. |
| Approximate Time | 1 hour |
| Tags | access-rights |

**Test Steps**

1. Pick 10 access changes from system logs this term.
2. Match each to an approved request.
3. Check two role changes removed old access.

**Expected Results** (the pass criteria)

- All 10 changes match approved requests.
- Both role changes removed old access.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sample sheet.
- Copies of approved requests.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Access requests | As requested | IT | Outside SimpleRisk (request record) |
| Termly access request sample (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Process review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
