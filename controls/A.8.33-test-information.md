# A.8.33 Test information

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Real learner data in tests is a common leak.** Copied to laptops, shared in demos.
- **Made-up data works as well.** Generators produce realistic names.
- **Test databases can be checked.** Look for real names.

## The control

In plain words, A.8.33 asks the organisation to select, protect and manage information used for testing. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Test information |
| Control Long Name | Made-up data for testing and demos |
| Control Number | A.8.33 |
| Control Description | Testing, training and demos use made-up or masked data, not real learner or staff records. |
| Supplemental Guidance | A made-up dataset for each school app. Where real data is essential, it is masked (A.8.11), approved and deleted after use. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Real learner data is exposed through testing |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.33 |
| Affected Assets | Test databases, demo files |
| Owner | Data protection lead (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: a copy of live data is used for testing |
| Current Impact | Medium: learner data on developer laptops and in demos |
| Risk Assessment | If real data is used for testing, it spreads to laptops, screenshots and demos with weaker protection. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.33 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 40 |
| Current Solution | Live data copied for testing. |
| Security Requirements | Made-up datasets; approval for any real data; deletion after use. |
| Security Recommendations | Generate made-up data with a script kept in the repository. |
| Mitigation controls | A.8.33 Test information |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.33 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly test data check |
| Control Name | Test information (A.8.33) |
| Tester · Additional Stakeholders | Head of IT · data protection lead |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that test environments hold no real personal data. |
| Approximate Time | 30 minutes |
| Tags | test-data, privacy |

**Test Steps**

1. Sample 20 records in each test database.
2. Compare names with the live learner list.

**Expected Results** (the pass criteria)

- No real learner or staff records found, or each has an approval.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sample check note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Test data preparation | Each test cycle | Developers | Outside SimpleRisk (repository) |
| Termly test data check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
