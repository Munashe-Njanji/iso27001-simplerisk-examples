# A.5.33 Protection of records

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools keep records for years.** Results, registers and finance records have legal retention periods.
- **Records must stay trustworthy.** Results must not be altered after release.
- **Paper archives are fragile.** Damp, pests and fire.

## The control

In plain words, A.5.33 asks the organisation to protect records from loss, destruction, falsification, unauthorised access and unauthorised release. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Protection of records |
| Control Long Name | Key records kept safe, unaltered and for the right time |
| Control Number | A.5.33 |
| Control Description | Results, registers, finance and staff records are stored securely, protected from change, and kept for their required periods. |
| Supplemental Guidance | Released results are locked from editing. Paper archives are kept in a dry, locked room. A retention schedule lists each record type and its period. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Important records are lost, altered or destroyed |
| Category | Records management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.33 |
| Affected Assets | Results history, registers, finance records, staff files |
| Owner | Data protection lead (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: records are kept in mixed places with no schedule |
| Current Impact | High: lost or altered results cannot be proved |
| Risk Assessment | If records are not protected, past results, registers or finance records can be lost or altered, and the school cannot prove its history to learners, auditors or exam boards. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.33 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time and storage) |
| Mitigation Owner · Team | Data protection lead · office, exams office, bursary |
| Mitigation Percent | 40 |
| Current Solution | Records in mixed places; results editable after release; damp archive room. |
| Security Requirements | A retention schedule; locked editing of released results; a secure dry archive; a records index. |
| Security Recommendations | Scan older paper results and store them with the backup set. |
| Mitigation controls | A.5.33 Protection of records |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.33 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual records check |
| Control Name | Protection of records (A.5.33) |
| Tester · Additional Stakeholders | Data protection lead · exams officer |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that records are complete, protected and retained correctly. |
| Approximate Time | 2 hours |
| Tags | records, retention |

**Test Steps**

1. Pick five learners from past years and retrieve their results records.
2. Try to edit a released result as a normal user.
3. Inspect the archive room.

**Expected Results** (the pass criteria)

- All five records found.
- Released results cannot be edited.
- The archive is locked and dry.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The retrieval sheet.
- Screenshot of the edit attempt.
- Archive inspection note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Records filing | As created | Owners | Outside SimpleRisk (records index) |
| Annual records check (the audit) | Every 365 days, raised 30 days ahead | Data protection lead | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Schedule review | Once a year | Data protection lead | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
