# A.5.8 Information security in project management

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **New systems arrive through projects.** A new SIS, a new website, a fee payment app.
- **Security is cheapest at the start.** Fixing it later costs more.
- **A checklist step is easy to show.** Project files record it.

## The control

In plain words, A.5.8 asks the organisation to build information security into project management. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security in project management |
| Control Long Name | A security check in every IT-related project |
| Control Number | A.5.8 |
| Control Description | Every project that introduces or changes a system handling school data includes a short security and privacy check before it goes live. |
| Supplemental Guidance | Checklist: what data, who has access, supplier checks (A.5.19), backup (A.8.13), MFA (A.8.5), data protection basis (A.5.34). Sign-off by the Head of IT and data protection lead. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | New systems go live with security gaps |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.8 |
| Affected Assets | New systems and projects |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: projects are run by departments without IT input |
| Current Impact | Medium: gaps built into new systems |
| Risk Assessment | If projects skip security, new systems go live with weak access, no backup or unknown suppliers holding data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.8 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · project owners |
| Mitigation Percent | 30 |
| Current Solution | Departments adopt new systems on their own. |
| Security Requirements | A one-page project security checklist; sign-off before go-live. |
| Security Recommendations | Add the checklist to the purchase approval form. |
| Mitigation controls | A.5.8 Information security in project management |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.8 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual project security check |
| Control Name | Information security in project management (A.5.8) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that projects completed the security check. |
| Approximate Time | 1 hour |
| Tags | projects |

**Test Steps**

1. List IT-related projects this year.
2. Check each has a signed checklist before go-live.

**Expected Results** (the pass criteria)

- Every project has a signed checklist dated before go-live.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Project list.
- Signed checklists.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Project checklist | Each project | Project owner | Outside SimpleRisk (project file) |
| Annual project security check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Checklist review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
