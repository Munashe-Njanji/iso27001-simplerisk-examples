# A.8.25 Secure development life cycle

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools build more of their own tools.** Report generators, dashboards, sign-up forms.
- **Security added late is expensive.** Plan it from the first version.
- **A simple life cycle is enough.** Plan, build, review, test, release.

## The control

In plain words, A.8.25 asks the organisation to set and apply rules for secure development of software and systems. Here it covers in-house apps (such as a report card generator) and the school website. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Secure development life cycle |
| Control Long Name | A simple secure development process for school apps |
| Control Number | A.8.25 |
| Control Description | School-built apps follow a short development process: requirements including security, code review, testing, and approval before release. |
| Supplemental Guidance | Steps: list data and users; agree security needs (A.8.26); build in a repository (A.8.4); peer review (A.8.28); test (A.8.29); release with sign-off; keep dependencies updated. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | School-built apps are released with security flaws |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.25 |
| Affected Assets | In-house apps, website |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: apps built quickly by one person |
| Current Impact | High: flaws in apps holding learner data |
| Risk Assessment | If apps are built without a secure process, flaws in login, access or data handling reach live use and expose learner data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.25 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 40 |
| Current Solution | Apps built and released by one person with no review. |
| Security Requirements | A one-page development process; a release checklist; sign-off. |
| Security Recommendations | Use a repository template with the checklist built in. |
| Mitigation controls | A.8.25 Secure development life cycle |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.25 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual development process check |
| Control Name | Secure development life cycle (A.8.25) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that releases followed the process. |
| Approximate Time | 1 hour |
| Tags | sdlc, development |

**Test Steps**

1. List releases this year.
2. Check each has a review, a test record and sign-off.

**Expected Results** (the pass criteria)

- Every release followed the process.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Release list.
- Review and test records.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Release checklist | Each release | Developer | Outside SimpleRisk (repository) |
| Annual development process check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Process review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
