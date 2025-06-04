# A.5.10 Acceptable use of information and other associated assets

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools have two user groups.** Staff and learners both use school devices and networks, under different rules.
- **It sets the ground rules for discipline.** Without signed rules, misuse is hard to act on.
- **Signatures make clean evidence.** Signed agreements can be sampled at audit.

## The control

In plain words, A.5.10 asks the organisation to identify, document and put into practice rules for the acceptable use of information and the assets that hold it. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Acceptable use of information and other associated assets |
| Control Long Name | Signed acceptable use rules for staff and learners |
| Control Number | A.5.10 |
| Control Description | Staff and learners sign acceptable use rules for school devices, networks, email and data before they get access. |
| Supplemental Guidance | Separate staff and learner versions in plain language. Learner rules signed by a parent for younger learners. Covers personal use, social media, sharing learner data and reporting problems. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | School devices and networks are misused |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.10 |
| Affected Assets | Lab PCs, staff laptops, school Wi-Fi, email |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: learners and staff have no written rules |
| Current Impact | Medium: misuse can damage equipment, expose data or harm the school's reputation |
| Risk Assessment | Without written and signed rules, staff and learners may use school systems in harmful ways, and the school has a weak basis for acting when they do. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.10 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time and printing) |
| Mitigation Owner · Team | Deputy head · IT, office, form teachers |
| Mitigation Percent | 30 |
| Current Solution | No acceptable use agreement; misuse handled case by case. |
| Security Requirements | Staff and learner agreements; signing at enrolment and staff induction; a record of signatures; a login banner pointing to the rules. |
| Security Recommendations | Review the learner version with the student council so it is understood. |
| Mitigation controls | A.5.10 Acceptable use of information and other associated assets |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.10 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly acceptable use sample check |
| Control Name | Acceptable use of information and other associated assets (A.5.10) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that users signed the rules before they got access. |
| Approximate Time | 1 hour |
| Tags | acceptable-use, people |

**Test Steps**

1. Pick 10 learners and 5 staff at random from the user lists.
2. Check each one has a signed agreement on file.
3. Check that the login banner shows on two lab PCs.

**Expected Results** (the pass criteria)

- All 15 sampled users have a signed agreement.
- The banner shows on both PCs.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sample sheet.
- Copies or scans of the sampled agreements.
- A screenshot of the login banner.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Signing at enrolment and induction | Each new learner and staff member | Office | Outside SimpleRisk (signature record) |
| Sample check (the audit) | Every 90 days, raised 14 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Headteacher | Risk Management → Perform Reviews |
| Rules review | Once a year | Senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
