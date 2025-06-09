# A.6.1 Screening

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools have a duty of care to children.** Vetting staff is already expected in education.
- **Staff get access to sensitive data and exam materials.** Checks before access lower the risk.
- **The evidence is a file check.** HR records show whether checks were done before the start date.

## The control

In plain words, A.6.1 asks the organisation to carry out background checks on candidates before they join, in line with laws, regulations and ethics, and in proportion to the role and the information they will access. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Screening |
| Control Long Name | Checks completed before staff start |
| Control Number | A.6.1 |
| Control Description | Background checks are completed and recorded before new staff, contractors and volunteers start, in proportion to their role and as the law allows. |
| Supplemental Guidance | Checks include identity, references, qualifications, and the checks required for working with children. Roles with access to exam materials or finance get the full set. Results are recorded as done or not done, with details kept securely by HR. |
| Control Class · Phase · Family · Priority | Administrative · Protect · People · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Unsuitable people are given access to learners, exams or finance |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.1 |
| Affected Assets | Learners, exam materials, finance systems |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: most staff are known, but checks are not consistently recorded |
| Current Impact | Very High: harm to learners or fraud would be severe |
| Risk Assessment | If checks are skipped or not recorded, an unsuitable person could gain access to learners, exam materials or finance, and the school could not show it took reasonable care. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.1 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (check fees and staff time) |
| Mitigation Owner · Team | Headteacher · HR, office |
| Mitigation Percent | 40 |
| Current Solution | References requested but not always followed up; no record of which checks were done. |
| Security Requirements | A checklist per role type; no start date until checks are complete; a single record of checks completed; checks for contractors and volunteers too. |
| Security Recommendations | Restrict the check details to HR and the headteacher. |
| Mitigation controls | A.6.1 Screening |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.1 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly screening file check |
| Control Name | Screening (A.6.1) |
| Tester · Additional Stakeholders | Headteacher · HR |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that checks were completed before each new person started. |
| Approximate Time | 1 hour |
| Tags | screening, hr, safeguarding |

**Test Steps**

1. List everyone who started this term, including contractors and volunteers.
2. For each, check the record of checks completed against their role's checklist.
3. Compare the completion date with the start date.

**Expected Results** (the pass criteria)

- Every new starter has all required checks recorded.
- Every check was completed before the start date.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The starters list.
- The checks record, showing done or not done only, with no personal details.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Pre-start checks | Each new starter | HR | Outside SimpleRisk (HR record) |
| File check (the audit) | Every 90 days, raised 14 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Checklist review | Once a year, or when the law changes | Headteacher and HR | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
