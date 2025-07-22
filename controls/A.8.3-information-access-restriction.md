# A.8.3 Information access restriction

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Inside a system, not everyone needs everything.** A teacher needs their classes, not the whole school.
- **Systems support it.** Roles in the SIS limit what each user sees.
- **It is testable.** Sign in as a role and look.

## The control

In plain words, A.8.3 asks the organisation to restrict access to information and application functions in line with its access control policy. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information access restriction |
| Control Long Name | Users see only the data their role needs inside each system |
| Control Number | A.8.3 |
| Control Description | Within the SIS, finance and shared drives, permissions limit each user to the data and functions their role needs. |
| Supplemental Guidance | Teachers see their own classes; heads of department see their department; only the exams office edits entries; only finance sees payments. Shared drive folders restricted by role. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Users can see or change data beyond their role |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.3 |
| Affected Assets | Student information system, finance, shared drives |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | High: all teachers have the same broad SIS role |
| Current Impact | High: changes to marks or exposure of data |
| Risk Assessment | If permissions inside systems are broad, any user can see or change data well beyond their role, including other classes' marks. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.3 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, data owners |
| Mitigation Percent | 50 |
| Current Solution | One broad teacher role in the SIS; open shared drives. |
| Security Requirements | Role-based permissions; restricted shared folders; owner sign-off on roles. |
| Security Recommendations | Test each role after any SIS upgrade. |
| Mitigation controls | A.8.3 Information access restriction |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.3 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly in-system access test |
| Control Name | Information access restriction (A.8.3) |
| Tester · Additional Stakeholders | Head of IT · exams officer |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that roles limit access as designed. |
| Approximate Time | 1 hour |
| Tags | authorisation, roles |

**Test Steps**

1. Sign in with test accounts for teacher, head of department and office roles.
2. Try to open data outside each role.
3. Check shared folder permissions.

**Expected Results** (the pass criteria)

- Each role is blocked from data outside its scope.
- Shared folders match the role design.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Test notes with screenshots.
- Permission exports.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Role changes | As needed | IT | Outside SimpleRisk (each system) |
| Termly in-system access test (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Role design review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
