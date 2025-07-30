# A.8.26 Application security requirements

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Security needs should be written down first.** Who logs in, who sees what.
- **Bought apps need them too.** They become the buying criteria.
- **Requirements can be checked.** Against the finished app.

## The control

In plain words, A.8.26 asks the organisation to identify, specify and approve information security requirements when developing or buying applications. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Application security requirements |
| Control Long Name | Security requirements agreed before building or buying an app |
| Control Number | A.8.26 |
| Control Description | Before an app is built or bought, its security requirements are written and approved: sign-in, roles, data protection, logging and backup. |
| Supplemental Guidance | Standard requirements: school sign-in with MFA, role-based access, HTTPS, audit log of changes, backup, data export and deletion. Extra requirements for learner and exam data. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Apps are chosen or built without the security the school needs |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.26 |
| Affected Assets | New apps |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: apps chosen on features alone |
| Current Impact | Medium: apps missing MFA, roles or logs |
| Risk Assessment | If requirements are not set first, the school ends up with apps that lack basic sign-in, access or logging features and cannot be secured later. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.26 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · project owners |
| Mitigation Percent | 40 |
| Current Solution | No written requirements. |
| Security Requirements | A standard requirements list; approval before build or purchase. |
| Security Recommendations | Use the list as a supplier questionnaire. |
| Mitigation controls | A.8.26 Application security requirements |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.26 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual requirements check |
| Control Name | Application security requirements (A.8.26) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that new apps had approved requirements. |
| Approximate Time | 30 minutes |
| Tags | requirements, apps |

**Test Steps**

1. List apps built or bought this year.
2. Check each had approved requirements.

**Expected Results** (the pass criteria)

- Every new app had approved requirements.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Requirements documents.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Requirements | Each new app | Project owner | Outside SimpleRisk (project file) |
| Annual requirements check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| List review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
