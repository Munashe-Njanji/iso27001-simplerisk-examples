# A.8.4 Access to source code

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools now build small apps.** Report generators, timetabling scripts, the website.
- **Code can hold secrets.** Passwords and keys get committed by mistake.
- **Repository settings are checkable.** Who has access is visible.

## The control

In plain words, A.8.4 asks the organisation to manage read and write access to source code, development tools and software libraries. Here it applies to in-house apps (such as a report card generator) and the school website. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Access to source code |
| Control Long Name | Code for school apps kept in private repositories with limited access |
| Control Number | A.8.4 |
| Control Description | Source code for school-built apps is kept in private repositories, write access is limited to named developers, and no passwords or keys are stored in code. |
| Supplemental Guidance | Repositories private by default; access reviewed each term; secret scanning turned on where available; the school owns the repository account, not an individual. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | School app code or secrets are exposed or altered |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.4 |
| Affected Assets | In-house apps, website code |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: code sits in a personal account, with a database password in a config file |
| Current Impact | Medium: exposed secrets could open school data |
| Risk Assessment | If source code is in personal or public repositories, or contains secrets, others can read or change it and use the secrets to reach school data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.4 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 40 |
| Current Solution | Code in a personal account; passwords in config files. |
| Security Requirements | A school-owned organisation for repositories; private by default; secrets moved to environment settings; access review. |
| Security Recommendations | Turn on two-factor authentication for every repository account. |
| Mitigation controls | A.8.4 Access to source code |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.4 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly code access review |
| Control Name | Access to source code (A.8.4) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that code access is limited and code holds no secrets. |
| Approximate Time | 30 minutes |
| Tags | source-code, secrets |

**Test Steps**

1. List repositories and their visibility.
2. List users with write access.
3. Run a secret scan.

**Expected Results** (the pass criteria)

- All repositories are private unless meant to be public.
- Only named developers can write.
- No secrets found.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Repository list.
- Access list.
- Scan result.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Access grants | As needed | Head of IT | Outside SimpleRisk (repository settings) |
| Termly code access review (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
