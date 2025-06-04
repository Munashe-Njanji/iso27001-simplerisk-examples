# A.5.2 Information security roles and responsibilities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **In small schools, security is everyone's and so nobody's job.** Naming owners fixes that.
- **Data owners sit outside IT.** The exams officer owns exam data and the bursar owns finance data.
- **It is easy to check.** A role list with names and signatures is clear evidence.

## The control

In plain words, A.5.2 asks the organisation to define and allocate information security roles and responsibilities according to its needs. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security roles and responsibilities |
| Control Long Name | Named owners for security and for each data set |
| Control Number | A.5.2 |
| Control Description | Security roles are written down and assigned to named people, including an overall security lead, a data protection lead and an owner for each key data set. |
| Supplemental Guidance | Roles: security lead, data protection lead, incident lead and deputy, and data owners for learner records, exam data, finance and HR. Each role has a short description and a deputy. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Security tasks are missed because nobody owns them |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.2 |
| Affected Assets | All school systems and records |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: the Head of IT is assumed to own everything |
| Current Impact | Medium: reviews, approvals and incident decisions stall when owners are unclear |
| Risk Assessment | If roles are not assigned, decisions about access, data and incidents wait for whoever is available, tasks fall between people, and nobody is accountable when something goes wrong. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.2 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Headteacher · senior leadership |
| Mitigation Percent | 30 |
| Current Solution | Everything security-related goes to the Head of IT by default. |
| Security Requirements | A one-page role list approved by the headteacher; a deputy for each role; roles added to job descriptions. |
| Security Recommendations | Review roles at the start of each school year when staff change. |
| Mitigation controls | A.5.2 Information security roles and responsibilities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.2 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual roles check |
| Control Name | Information security roles and responsibilities (A.5.2) |
| Tester · Additional Stakeholders | Headteacher · deputy head |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that every security role has a current named owner who knows the role. |
| Approximate Time | 1 hour |
| Tags | roles, governance |

**Test Steps**

1. Check the role list against the current staff list.
2. Confirm each named person and deputy still works at the school.
3. Ask each role holder to describe their main duty in one sentence.

**Expected Results** (the pass criteria)

- Every role has a current owner and deputy.
- Every role holder can describe their duty.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The dated role list.
- Role holders' signed acknowledgements.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Role changes | When a role holder leaves or changes post | Headteacher | Outside SimpleRisk (role list) |
| Roles check (the audit) | Every 365 days, raised 30 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Role list review | Start of each school year | Senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
