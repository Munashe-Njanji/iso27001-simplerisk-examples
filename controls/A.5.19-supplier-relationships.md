# A.5.19 Information security in supplier relationships

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Much of a school's data sits with suppliers.** The student information system, cloud email, payroll and the website are often run by outside companies.
- **Contracts are usually chosen on price.** Security and data protection terms are rarely checked.
- **It shows risk beyond the school's own walls.** A good example of governance that is not only IT.

## The control

In plain words, A.5.19 asks the organisation to manage the security risks that come with using suppliers' products and services, with agreed processes for doing so. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security in supplier relationships |
| Control Long Name | Suppliers handling school data are assessed and contracted |
| Control Number | A.5.19 |
| Control Description | Suppliers who handle school data or systems are listed, assessed before use, and bound by written security and data protection terms. |
| Supplemental Guidance | Covers the student information system vendor, cloud email and storage, payroll, website host and any IT support contractor. Each supplier has an owner, the kind of data it holds, and a review date. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | A supplier mishandles or loses school data |
| Category | Third-party management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.19 |
| Affected Assets | Data held by the SIS vendor, cloud email, payroll and website host |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: suppliers are trusted without checks, but most are established firms |
| Current Impact | High: a supplier breach could expose learner, parent or staff data, and the school stays responsible |
| Risk Assessment | If suppliers are not checked or bound by data protection terms, a breach or poor practice at a supplier could expose school data, and the school may have no contractual way to respond. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.19 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Bursar · finance office, with the Head of IT |
| Mitigation Percent | 40 |
| Current Solution | Contracts signed on price; no security questions asked; no list of which supplier holds which data. |
| Security Requirements | A supplier register; a short security questionnaire before a new supplier starts; data protection terms in every contract that involves personal data; data returned or deleted when a supplier is replaced. |
| Security Recommendations | Start with the suppliers that hold learner data; review each high-rated supplier once a year. |
| Mitigation controls | A.5.19 Information security in supplier relationships |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.19 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual supplier assurance check |
| Control Name | Information security in supplier relationships (A.5.19) |
| Tester · Additional Stakeholders | Bursar · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that every supplier with access to school data is known, checked and contracted. |
| Approximate Time | 4 hours |
| Tags | suppliers, third-party |

**Test Steps**

1. Export the supplier register.
2. Compare it with the last 12 months of payments to find suppliers missing from the register.
3. For each high-rated supplier, check that a questionnaire dated within 12 months is on file.
4. For the same suppliers, check that the contract includes data protection terms.
5. For each supplier that ended this year, check for written confirmation that data was returned or deleted.

**Expected Results** (the pass criteria)

- Every paid supplier with access to school data is on the register.
- Every high-rated supplier has a questionnaire dated within 12 months.
- Every high-rated supplier's contract includes data protection terms.
- Every ended supplier has a return or deletion confirmation.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The supplier register and the payments comparison.
- Completed questionnaires and the relevant contract clauses.
- Return or deletion confirmations.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| New supplier check | Before each new supplier starts | Bursar | Outside SimpleRisk (questionnaire and contract) |
| Supplier assurance (the audit) | Every 365 days, raised 30 days ahead | Bursar, with the Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Bursar and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
