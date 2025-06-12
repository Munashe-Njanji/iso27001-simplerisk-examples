# A.8.2 Privileged access rights

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Admin accounts are the keys to everything.** One stolen admin login opens every system.
- **Schools often share one admin password.** Former staff and contractors may still know it.
- **The list is short and checkable.** A handful of admin accounts can be reviewed in minutes.

## The control

In plain words, A.8.2 asks the organisation to restrict and manage the allocation and use of privileged access rights. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Privileged access rights |
| Control Long Name | Few, named, separate admin accounts |
| Control Number | A.8.2 |
| Control Description | Admin rights are given only to named people who need them, through separate admin accounts with MFA, and reviewed each term. |
| Supplemental Guidance | Covers email, cloud storage, the student information system, finance, network devices and servers. No shared admin passwords. Contractors get time-limited admin access. Break-glass credentials sealed and stored with the headteacher. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 60 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Admin accounts are misused or taken over |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.2 |
| Affected Assets | Email admin, SIS admin, router and server admin |
| Owner | Head of IT (the Owner's Manager is the headteacher) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: one shared admin password is known by former staff and a contractor |
| Current Impact | Very High: full control of email and learner systems |
| Risk Assessment | If admin rights are shared or not reviewed, a former staff member, contractor or attacker could take full control of school systems and data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.2 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 60 |
| Current Solution | One shared admin password for most systems; IT staff use admin accounts for daily work. |
| Security Requirements | Named admin accounts separate from daily accounts; MFA on all admin accounts; the shared password changed and retired; a termly admin review; sealed break-glass credentials. |
| Security Recommendations | Turn on admin activity alerts in the email admin console. |
| Mitigation controls | A.8.2 Privileged access rights |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.2 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly privileged access review |
| Control Name | Privileged access rights (A.8.2) |
| Tester · Additional Stakeholders | Head of IT · headteacher |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that admin rights are limited, named and protected. |
| Approximate Time | 1 hour |
| Tags | privileged-access, admin |

**Test Steps**

1. List admin accounts on each system.
2. Check each one belongs to a named current person with a recorded need.
3. Check MFA on each admin account.
4. Check the break-glass envelope is sealed and signed.

**Expected Results** (the pass criteria)

- Every admin account is named, current and justified.
- Every admin account has MFA.
- No shared admin accounts in use.
- The break-glass envelope is intact.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The admin account list per system.
- MFA status screenshots.
- The headteacher's signed review.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Admin grants and removals | On request, with approval | Head of IT | Outside SimpleRisk (each system) |
| Privileged review (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT and headteacher | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
