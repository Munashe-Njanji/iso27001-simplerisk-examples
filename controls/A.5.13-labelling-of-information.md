# A.5.13 Labelling of information

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Classification only works if people can see it.** A.5.12 sets levels; labels show them.
- **Exam materials already carry markings.** Extend the habit to other documents.
- **Labels are visible.** Sampling documents is quick.

## The control

In plain words, A.5.13 asks the organisation to develop and apply procedures for labelling information in line with its classification scheme. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Labelling of information |
| Control Long Name | Confidential information carries a visible label |
| Control Number | A.5.13 |
| Control Description | Documents, folders and emails classified as Confidential carry a visible label, using templates and folder names. |
| Supplemental Guidance | Templates with a Confidential header for exam, HR and finance documents. Folder names prefixed Confidential. Email subject tag for Confidential messages. Printed exam materials follow exam board markings. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Confidential information is not recognised as such |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.13 |
| Affected Assets | Documents, folders, emails |
| Owner | Data protection lead (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: labels are rarely used |
| Current Impact | Medium: mishandling of confidential documents |
| Risk Assessment | If confidential information is not labelled, staff cannot tell it apart from routine information and handle it carelessly. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.13 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Data protection lead · office, exams office |
| Mitigation Percent | 30 |
| Current Solution | No templates or labels. |
| Security Requirements | Labelled templates; folder naming; an email subject tag. |
| Security Recommendations | Use the email system's built-in sensitivity labels if available. |
| Mitigation controls | A.5.13 Labelling of information |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.13 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly labelling sample |
| Control Name | Labelling of information (A.5.13) |
| Tester · Additional Stakeholders | Data protection lead |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that confidential items are labelled. |
| Approximate Time | 30 minutes |
| Tags | labelling |

**Test Steps**

1. Pick 10 confidential documents.
2. Check each has a label.

**Expected Results** (the pass criteria)

- At least 9 of 10 are labelled.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The sample sheet.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Labelling | When created | All staff | Outside SimpleRisk (documents) |
| Termly labelling sample (the audit) | Every 90 days, raised 14 days ahead | Data protection lead | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Template review | Once a year | Data protection lead | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
