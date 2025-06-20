# A.5.17 Authentication information

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Passwords are handed out carelessly.** Written on boards, shared by email, reused.
- **Learners reset passwords often.** The reset process must not leak them.
- **First passwords are a weak point.** Default passwords for new accounts are guessable.

## The control

In plain words, A.5.17 asks the organisation to control how authentication information, such as passwords, is allocated and managed, including advising staff on how to handle it. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Authentication information |
| Control Long Name | Passwords issued, reset and kept safely |
| Control Number | A.5.17 |
| Control Description | New and reset passwords are unique, delivered securely and changed at first sign-in, and staff follow simple password rules. |
| Supplemental Guidance | No common starting password for new accounts. Resets only after identity is checked. Passwords never sent in the same message as the username. Staff are encouraged to use a password manager. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Passwords are guessed or leaked through poor handling |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.17 |
| Affected Assets | Staff and learner accounts |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: new accounts all start with the same password |
| Current Impact | High: one leaked password gives account access |
| Risk Assessment | If passwords are issued or reset carelessly, others can guess or see them and sign in as staff or learners. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.17 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 40 |
| Current Solution | All new accounts start with the same password; resets done over the phone without checks. |
| Security Requirements | Random first passwords; forced change at first sign-in; identity check before reset; passwords sent separately from usernames. |
| Security Recommendations | Offer self-service reset with MFA for staff. |
| Mitigation controls | A.5.17 Authentication information |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.17 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly password handling check |
| Control Name | Authentication information (A.5.17) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that passwords are issued and reset securely. |
| Approximate Time | 1 hour |
| Tags | passwords, authentication |

**Test Steps**

1. Create a test account and check the first password is random and must be changed.
2. Review five recent reset requests for identity checks.
3. Check that the password policy settings match the standard.

**Expected Results** (the pass criteria)

- The test account has a random password and forced change.
- All five resets had an identity check.
- Policy settings match the standard.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Screenshots of the test account.
- The reset log extract.
- Password policy settings.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Password resets | As requested | IT | Outside SimpleRisk (reset log) |
| Termly password handling check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Password rules review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
