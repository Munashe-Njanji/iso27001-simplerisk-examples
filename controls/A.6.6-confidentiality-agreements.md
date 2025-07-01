# A.6.6 Confidentiality or non-disclosure agreements

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Exam season brings temporary staff.** Invigilators and helpers see papers.
- **Contractors access systems.** IT support, auditors and suppliers.
- **Signed agreements are simple evidence.** Easy to check against lists.

## The control

In plain words, A.6.6 asks the organisation to identify, document, review and have signed confidentiality agreements that reflect its needs. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Confidentiality or non-disclosure agreements |
| Control Long Name | Invigilators, contractors and volunteers sign confidentiality agreements |
| Control Number | A.6.6 |
| Control Description | Anyone outside the permanent staff who sees exam materials or school data signs a confidentiality agreement first. |
| Supplemental Guidance | Covers invigilators, exam helpers, IT contractors, auditors and volunteers. Agreements are kept with the exam or supplier file and renewed each year for repeat invigilators. |
| Control Class · Phase · Family · Priority | Administrative · Protect · People · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Temporary helpers disclose exam or learner information |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.6 |
| Affected Assets | Exam papers, learner data |
| Owner | Exams officer (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: invigilators sign nothing |
| Current Impact | High: a disclosed exam paper is a major exam incident |
| Risk Assessment | If temporary staff and contractors do not sign confidentiality agreements, exam or learner information may be disclosed with no clear duty to rely on. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.6 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Exams officer · exams office, bursar |
| Mitigation Percent | 40 |
| Current Solution | Invigilators briefed verbally only. |
| Security Requirements | A short agreement; signed before first duty; kept on file. |
| Security Recommendations | Combine with the invigilator briefing. |
| Mitigation controls | A.6.6 Confidentiality or non-disclosure agreements |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.6 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Exam series confidentiality check |
| Control Name | Confidentiality or non-disclosure agreements (A.6.6) |
| Tester · Additional Stakeholders | Exams officer · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that everyone with access signed first. |
| Approximate Time | 30 minutes |
| Tags | nda, exams, invigilators |

**Test Steps**

1. List invigilators and contractors used this term.
2. Check each has a signed agreement dated before their first duty.

**Expected Results** (the pass criteria)

- Every person has an agreement signed before first duty.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The list with agreement dates.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Agreement signing | Before each first duty | Exams office | Outside SimpleRisk (agreements file) |
| Exam series confidentiality check (the audit) | Every 90 days, raised 14 days ahead | Exams officer | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Agreement wording review | Once a year | Exams officer | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
