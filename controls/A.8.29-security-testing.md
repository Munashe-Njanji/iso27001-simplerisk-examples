# A.8.29 Security testing in development and acceptance

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Testing shows whether security works.** Not just whether features work.
- **Simple tests catch a lot.** Can a teacher see another class?
- **Test records are evidence.** Before each release.

## The control

In plain words, A.8.29 asks the organisation to define and carry out security testing during development and before acceptance. Here it covers in-house apps (such as a report card generator) and the school website. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Security testing in development and acceptance |
| Control Long Name | Security tests run before each release |
| Control Number | A.8.29 |
| Control Description | Before release, school apps are tested for access control, sign-in, input handling and data exposure, and results are recorded. |
| Supplemental Guidance | Tests: each role sees only its data; sign-in and lockout work; inputs are validated; no personal data in error messages; a free scanner run against the website. |
| Control Class · Phase · Family · Priority | Technical · Detect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Security flaws are released untested |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.29 |
| Affected Assets | In-house apps, website |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: only functional testing |
| Current Impact | High: flaws reach live use |
| Risk Assessment | If apps are not security-tested before release, access and data flaws are discovered by users or attackers instead. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.29 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (free tools and staff time) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 50 |
| Current Solution | Only functional testing. |
| Security Requirements | A security test checklist; a scan before release; results recorded. |
| Security Recommendations | Ask a colleague who did not build the app to run the tests. |
| Mitigation controls | A.8.29 Security testing in development and acceptance |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.29 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Release security test check |
| Control Name | Security testing in development and acceptance (A.8.29) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that releases had security tests. |
| Approximate Time | 30 minutes |
| Tags | testing, acceptance |

**Test Steps**

1. List releases this term.
2. Check each has a security test record.

**Expected Results** (the pass criteria)

- Every release has a completed security test record.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Test records.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Security testing | Each release | Developers | Outside SimpleRisk (test records) |
| Release security test check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Checklist review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
