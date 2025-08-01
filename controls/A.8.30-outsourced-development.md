# A.8.30 Outsourced development

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Websites and apps are often built by contractors.** The school still owns the risk.
- **Handover is often weak.** No code, no admin access, no documentation.
- **Contracts set expectations.** Security and ownership terms.

## The control

In plain words, A.8.30 asks the organisation to direct, monitor and review outsourced system development. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Outsourced development |
| Control Long Name | Security and ownership terms for contracted development |
| Control Number | A.8.30 |
| Control Description | Contracted development includes security requirements, school ownership of code and accounts, testing evidence and a proper handover. |
| Supplemental Guidance | Contract terms: requirements (A.8.26), school-owned hosting and domain accounts, code handed over, security test results, support period, admin access transferred at the end. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Contracted systems are insecure or the school loses control of them |
| Category | Third-party management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.30 |
| Affected Assets | School website, contracted apps |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: the website was built by a contractor who holds all accounts |
| Current Impact | Medium: the school cannot fix or move its own website |
| Risk Assessment | If contracted development lacks security and ownership terms, the school may get an insecure system it cannot control, fix or move. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.30 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · bursar |
| Mitigation Percent | 40 |
| Current Solution | Website domain and hosting in the contractor's name. |
| Security Requirements | Standard contract terms; ownership of accounts transferred; handover checklist. |
| Security Recommendations | Recover existing accounts from past contractors. |
| Mitigation controls | A.8.30 Outsourced development |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.30 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual outsourced development check |
| Control Name | Outsourced development (A.8.30) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that contracted systems are owned and controlled by the school. |
| Approximate Time | 30 minutes |
| Tags | outsourcing, development |

**Test Steps**

1. List contracted systems.
2. Check the school holds admin access, code and domain ownership.

**Expected Results** (the pass criteria)

- The school controls every contracted system.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The list with ownership checks.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Contract terms | Each new contract | Bursar | Outside SimpleRisk (contracts) |
| Annual outsourced development check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Terms review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
