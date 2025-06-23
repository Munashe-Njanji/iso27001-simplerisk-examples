# A.5.20 Addressing information security within supplier agreements

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Contracts are the only lever with suppliers.** Security terms must be written in.
- **Schools sign suppliers' standard terms.** These rarely protect the school.
- **Clauses can be checked.** A contract review gives clear evidence.

## The control

In plain words, A.5.20 asks the organisation to set and agree relevant security requirements with each supplier, based on the type of supplier relationship. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Addressing information security within supplier agreements |
| Control Long Name | Security terms written into supplier contracts |
| Control Number | A.5.20 |
| Control Description | Contracts with suppliers who handle school data include security and data protection terms: confidentiality, breach notice, data location, return or deletion at the end. |
| Supplemental Guidance | A standard clause set is used for new contracts and added at renewal. Covers breach notification within a set time, sub-processors, and the school's right to ask for evidence. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Supplier contracts give the school no security protection |
| Category | Third-party management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.20 |
| Affected Assets | Contracts with the SIS vendor, cloud services, payroll |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: standard supplier terms are accepted without review |
| Current Impact | High: no remedy or notice if a supplier loses school data |
| Risk Assessment | If contracts have no security terms, the school has no right to breach notice or data return, and no remedy when a supplier fails. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.20 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time; legal review if needed) |
| Mitigation Owner · Team | Bursar · finance office |
| Mitigation Percent | 40 |
| Current Solution | Supplier standard terms signed as offered. |
| Security Requirements | A standard clause set; contract review before signing; clauses added at renewal. |
| Security Recommendations | Start with the supplier holding the most learner data. |
| Mitigation controls | A.5.20 Addressing information security within supplier agreements |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.20 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual supplier contract check |
| Control Name | Addressing information security within supplier agreements (A.5.20) |
| Tester · Additional Stakeholders | Bursar · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that contracts with data-handling suppliers include security terms. |
| Approximate Time | 2 hours |
| Tags | suppliers, contracts |

**Test Steps**

1. List suppliers that handle school data.
2. Check each contract for the standard clauses.
3. List contracts renewing in the next year that still lack them.

**Expected Results** (the pass criteria)

- Every high-rated supplier contract includes the clauses, or has a dated plan to add them at renewal.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The contract check sheet.
- Extracts of the relevant clauses.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Contract review | Before each signing or renewal | Bursar | Outside SimpleRisk (contracts) |
| Annual supplier contract check (the audit) | Every 365 days, raised 30 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Clause set review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
