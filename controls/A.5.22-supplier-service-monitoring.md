# A.5.22 Monitoring, review and change management of supplier services

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Supplier service changes without notice.** New features, new terms, new data locations.
- **Outages affect the school.** The SIS or email may go down.
- **Review meetings leave notes.** Simple evidence.

## The control

In plain words, A.5.22 asks the organisation to monitor, review, evaluate and manage changes in suppliers' security practices and service delivery. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Monitoring, review and change management of supplier services |
| Control Long Name | Key suppliers reviewed each year |
| Control Number | A.5.22 |
| Control Description | Key IT suppliers are reviewed once a year for service problems, security incidents and changes to their terms or data handling. |
| Supplemental Guidance | Key suppliers: the SIS vendor, email and storage provider, internet provider, payroll. Review notes cover outages, incidents, contract changes and whether to continue. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Supplier changes or failures go unnoticed |
| Category | Third-party management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.22 |
| Affected Assets | SIS, email, internet, payroll services |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: no reviews; terms change silently |
| Current Impact | Medium: unnoticed changes to data handling or service quality |
| Risk Assessment | If supplier services are not reviewed, changes in terms, data location or reliability go unnoticed until they cause a problem. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.22 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Bursar · Head of IT |
| Mitigation Percent | 30 |
| Current Solution | Suppliers contacted only when something breaks. |
| Security Requirements | A yearly review per key supplier; notes kept; issues raised with the supplier. |
| Security Recommendations | Track outages through the year to bring to the review. |
| Mitigation controls | A.5.22 Monitoring, review and change management of supplier services |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.22 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual supplier service review |
| Control Name | Monitoring, review and change management of supplier services (A.5.22) |
| Tester · Additional Stakeholders | Bursar · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that key suppliers were reviewed. |
| Approximate Time | 2 hours |
| Tags | suppliers, monitoring |

**Test Steps**

1. Check each key supplier has a review note this year.
2. Check issues found have follow-up.

**Expected Results** (the pass criteria)

- Every key supplier reviewed.
- Every issue has a follow-up.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Review notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Outage log | Each outage | IT | Outside SimpleRisk (outage log) |
| Annual supplier service review (the audit) | Every 365 days, raised 30 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Supplier list review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
