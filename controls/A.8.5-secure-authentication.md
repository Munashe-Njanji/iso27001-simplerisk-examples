# A.8.5 Secure authentication

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Email and cloud accounts are the main target.** A stolen password opens everything linked to that account.
- **Multi-factor authentication (MFA) blocks most account takeovers.** It is often free in school email plans.
- **Coverage is measurable.** The email admin console shows who has MFA turned on.

## The control

In plain words, A.8.5 asks the organisation to use secure sign-in methods and procedures, matched to how sensitive the information and systems are. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Secure authentication |
| Control Long Name | Strong passwords and MFA for school systems |
| Control Number | A.8.5 |
| Control Description | Staff sign in to school systems with strong passwords and multi-factor authentication (MFA) where the system supports it. |
| Supplemental Guidance | MFA is required for email, cloud storage, the student information system, finance and every admin account. Passwords favour length over complexity, are not reused across school systems, and accounts lock after repeated failed attempts. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 60 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Staff accounts are taken over through stolen or guessed passwords |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.5 |
| Affected Assets | Staff email, cloud storage, student information system, finance system |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | High: passwords only, often reused, and phishing is constant |
| Current Impact | High: an attacker could read email, send fake messages to parents or reach learner data |
| Risk Assessment | If accounts are protected by passwords alone, a phished or reused password lets an attacker sign in as staff, read and send email, and reach learner and finance data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.5 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (usually included in the email plan) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 60 |
| Current Solution | Passwords only; several staff use the same password everywhere; no MFA. |
| Security Requirements | MFA on email first, then the student information system and finance; MFA mandatory for admin accounts; account lockout after repeated failures; a password manager recommended to staff. |
| Security Recommendations | Use an authenticator app with number matching rather than SMS codes; verify identity in person before resetting MFA. |
| Mitigation controls | A.8.5 Secure authentication |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.5 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly MFA coverage check |
| Control Name | Secure authentication (A.8.5) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that MFA protects staff and admin accounts and that lockout works. |
| Approximate Time | 1 hour |
| Tags | mfa, authentication |

**Test Steps**

1. Export the MFA enrolment report from the email admin console.
2. Check the MFA setting on the student information system and finance system.
3. List all admin accounts and check each one has MFA.
4. Try a test account with wrong passwords to confirm the lockout triggers.

**Expected Results** (the pass criteria)

- Every admin account has MFA.
- At least 95% of staff email accounts have MFA, and the rest have a dated exception.
- The student information system and finance system enforce MFA, or an exception is recorded with a compensating measure.
- Lockout triggers as configured.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The MFA enrolment report, dated within the audit window.
- Screenshots of the MFA settings on each system.
- The lockout test note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| MFA setup for new staff | On each joiner's first day | IT | Outside SimpleRisk (email admin console) |
| MFA coverage check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year, or when a new system is added | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
