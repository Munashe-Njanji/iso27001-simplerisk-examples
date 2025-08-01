# A.8.31 Separation of development, test and production environments

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Testing on the live system is risky.** One mistake corrupts real marks.
- **A copy for testing is cheap.** A second database or site.
- **It is easy to show.** Separate environments and access.

## The control

In plain words, A.8.31 asks the organisation to separate and secure development, testing and production environments. Here it covers in-house apps (such as a report card generator) and the school website. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Separation of development, test and production environments |
| Control Long Name | Separate test and live versions of school apps |
| Control Number | A.8.31 |
| Control Description | School apps have separate development or test environments from the live one, with different data and access. |
| Supplemental Guidance | Test environment uses made-up data (A.8.33). Developers do not change live data directly. Releases move from test to live after checks (A.8.29). |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Testing or development changes damage live data |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.31 |
| Affected Assets | In-house apps and their data |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: changes tested on the live system |
| Current Impact | High: corrupted marks or reports |
| Risk Assessment | If testing happens on the live system, a mistake can corrupt real marks, reports or other learner data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.31 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (a second environment) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 40 |
| Current Solution | One environment for everything. |
| Security Requirements | A test environment; made-up data; release process from test to live. |
| Security Recommendations | Label environments clearly so no one confuses them. |
| Mitigation controls | A.8.31 Separation of development, test and production environments |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.31 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly environment check |
| Control Name | Separation of development, test and production environments (A.8.31) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that environments are separated. |
| Approximate Time | 30 minutes |
| Tags | environments |

**Test Steps**

1. Check test and live environments exist for each app.
2. Check test data is made up.
3. Check developer access to live data is limited.

**Expected Results** (the pass criteria)

- Separate environments exist.
- Test data is made up.
- Live data changes go through releases.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Environment list.
- Access settings.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Releases | Each release | Developers | Outside SimpleRisk (repository) |
| Termly environment check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
