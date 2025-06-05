# A.5.12 Classification of information

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Not all school data needs the same care.** A lunch menu and an exam paper are very different.
- **Exam materials already have rules.** Exam boards expect confidential handling, which fits a classification scheme.
- **Labels guide everyday choices.** Staff know at a glance whether they can email or print something.

## The control

In plain words, A.5.12 asks the organisation to classify information according to its security needs, based on confidentiality, integrity, availability and the needs of interested parties. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Classification of information |
| Control Long Name | Three-level classification with handling rules |
| Control Number | A.5.12 |
| Control Description | School information is classified as Public, Internal or Confidential, and each level has simple handling rules. |
| Supplemental Guidance | Confidential: exam papers before release, learner health and safeguarding records, staff files, finance. Internal: marks, timetables, minutes. Public: prospectus, newsletters. Handling rules cover storage, sharing, printing and disposal. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Confidential information is handled like everyday information |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.12 |
| Affected Assets | Exam papers, learner records, staff files, finance records |
| Owner | Data protection lead (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: staff judge sensitivity case by case |
| Current Impact | High: a leaked exam paper or health record has serious consequences |
| Risk Assessment | Without classification, staff may email, print or store confidential information as if it were routine, leading to leaks of exam materials or personal data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.12 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Data protection lead · exams office, office, IT |
| Mitigation Percent | 30 |
| Current Solution | No labels; sensitivity left to each person. |
| Security Requirements | A one-page scheme with three levels; a label in document headers and folder names for Confidential items; handling rules taught in awareness training. |
| Security Recommendations | Set up a Confidential folder structure on the shared drive with restricted access. |
| Mitigation controls | A.5.12 Classification of information |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.12 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly classification sample check |
| Control Name | Classification of information (A.5.12) |
| Tester · Additional Stakeholders | Data protection lead · exams officer |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that confidential information is labelled and handled by the rules. |
| Approximate Time | 2 hours |
| Tags | classification, handling |

**Test Steps**

1. Pick 10 documents from the exams office, bursary and staff files folders.
2. Check each one carries the right label.
3. Check who can open the Confidential folders.
4. Search staff email for attachments labelled Confidential sent outside the school this term.

**Expected Results** (the pass criteria)

- At least 9 of 10 documents carry the right label.
- Only named role holders can open Confidential folders.
- No Confidential attachment left the school without a recorded reason.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sample sheet.
- Folder permission screenshots.
- The email search result.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Labelling | When documents are created | All staff | Outside SimpleRisk (documents) |
| Sample check (the audit) | Every 90 days, raised 14 days ahead | Data protection lead | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Scheme review | Once a year | Data protection lead and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
