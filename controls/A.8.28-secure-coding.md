# A.8.28 Secure coding

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Common flaws are well known.** Injection, weak sign-in, exposed data.
- **Free tools catch many.** Linters, dependency scanners.
- **Reviews catch the rest.** A second person reads the code.

## The control

In plain words, A.8.28 asks the organisation to apply secure coding principles to software development. Here it covers in-house apps (such as a report card generator) and the school website. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Secure coding |
| Control Long Name | Code reviewed and scanned for common flaws |
| Control Number | A.8.28 |
| Control Description | Code for school apps follows secure coding guidance, is reviewed by a second person or tool, and dependencies are scanned for known flaws. |
| Supplemental Guidance | Guidance based on the OWASP Top 10. Parameterised database queries; output escaping; framework sign-in rather than home-made; automatic dependency alerts. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Coding flaws expose school app data |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.28 |
| Affected Assets | In-house apps, website |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: no reviews or scanning |
| Current Impact | High: injection or broken access could expose learner data |
| Risk Assessment | If code is not written and checked securely, common flaws such as injection or broken access control can expose learner data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.28 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (free tools and staff time) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 50 |
| Current Solution | No reviews; outdated libraries. |
| Security Requirements | Secure coding guidance; review on every change; dependency alerts on. |
| Security Recommendations | Use a free static analysis tool in the repository. |
| Mitigation controls | A.8.28 Secure coding |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.28 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly secure coding check |
| Control Name | Secure coding (A.8.28) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that changes were reviewed and dependencies are safe. |
| Approximate Time | 30 minutes |
| Tags | secure-coding |

**Test Steps**

1. Pick five merged changes and check each had a review.
2. Check dependency alerts are clear or have a plan.

**Expected Results** (the pass criteria)

- All five changes were reviewed.
- No unresolved high-severity dependency alerts.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Review links.
- Dependency report.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Code review | Each change | Developers | Outside SimpleRisk (repository) |
| Termly secure coding check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Guidance review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
