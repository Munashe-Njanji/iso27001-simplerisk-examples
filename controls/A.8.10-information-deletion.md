# A.8.10 Information deletion

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Data kept too long is a liability.** Old learner files on shared drives.
- **Retention periods are set.** A.5.33 says how long; this says delete after.
- **Deletion leaves a record.** A deletion log shows it was done.

## The control

In plain words, A.8.10 asks the organisation to delete information held in its systems and devices when it is no longer required. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information deletion |
| Control Long Name | Data deleted when its retention period ends |
| Control Number | A.8.10 |
| Control Description | Information past its retention period is deleted from systems, shared drives, email and backups on a set schedule, and deletions are logged. |
| Supplemental Guidance | A yearly deletion day after the retention review. Covers old learner files, former staff files and old exports. Backups age out on their own cycle. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Old personal data is kept and exposed |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.10 |
| Affected Assets | Shared drives, email, old exports |
| Owner | Data protection lead (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | High: nothing is ever deleted |
| Current Impact | Medium: more data exposed in any breach |
| Risk Assessment | If data is never deleted, the school keeps more personal data than it should, breaching data protection law and widening the damage of any breach. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.10 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Data protection lead · IT, office |
| Mitigation Percent | 40 |
| Current Solution | No deletion; files from ten years ago on shared drives. |
| Security Requirements | A deletion schedule linked to the retention schedule; a deletion log; a yearly deletion day. |
| Security Recommendations | Search shared drives for old exports with learner data. |
| Mitigation controls | A.8.10 Information deletion |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.10 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual deletion check |
| Control Name | Information deletion (A.8.10) |
| Tester · Additional Stakeholders | Data protection lead · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that data past retention was deleted. |
| Approximate Time | 2 hours |
| Tags | deletion, retention |

**Test Steps**

1. Check the deletion log for this year.
2. Search shared drives for files older than their retention period.
3. Confirm old backups age out.

**Expected Results** (the pass criteria)

- The deletion day took place and is logged.
- No files past retention found, or each has a hold reason.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The deletion log.
- Search results.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Deletion day | Once a year | Data protection lead | Outside SimpleRisk (deletion log) |
| Annual deletion check (the audit) | Every 365 days, raised 30 days ahead | Data protection lead | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Schedule review | Once a year | Data protection lead | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
