# A.8.11 Data masking

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Data is shared for analysis.** Results analysis for the board or a researcher.
- **Names are rarely needed.** Candidate numbers or initials will do.
- **Shared files can be checked.** Easy evidence.

## The control

In plain words, A.8.11 asks the organisation to use data masking in line with its access control policy and business needs. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Data masking |
| Control Long Name | Personal details removed or masked when not needed |
| Control Number | A.8.11 |
| Control Description | Reports and data shared outside the people who need full details use masked or anonymised data. |
| Supplemental Guidance | Results analysis for the board uses aggregate figures. Data for researchers or suppliers removes names. Screenshots for training and portfolios use made-up data. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Personal data is shared when it is not needed |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.11 |
| Affected Assets | Reports, analysis files, screenshots |
| Owner | Data protection lead (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: full spreadsheets shared for simple analysis |
| Current Impact | Medium: unnecessary exposure of learner data |
| Risk Assessment | If data is shared without masking, learner details reach people who only needed totals or trends. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.11 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Data protection lead · exams office |
| Mitigation Percent | 40 |
| Current Solution | Full spreadsheets with names shared for board reports. |
| Security Requirements | Masking guidance; aggregated board reports; made-up data for demos. |
| Security Recommendations | Keep a masked template for common reports. |
| Mitigation controls | A.8.11 Data masking |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.11 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly masking check |
| Control Name | Data masking (A.8.11) |
| Tester · Additional Stakeholders | Data protection lead |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that shared reports are masked where needed. |
| Approximate Time | 30 minutes |
| Tags | masking, privacy |

**Test Steps**

1. Pick three reports shared outside the data owners this term.
2. Check personal details are masked or removed.

**Expected Results** (the pass criteria)

- All three reports are masked or need the details with a recorded reason.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sampled reports with personal details redacted.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Report preparation | Each report | Data owners | Outside SimpleRisk (reports) |
| Termly masking check (the audit) | Every 90 days, raised 14 days ahead | Data protection lead | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Guidance review | Once a year | Data protection lead | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
