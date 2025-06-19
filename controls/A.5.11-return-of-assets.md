# A.5.11 Return of assets

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Staff leave with school laptops and keys.** Especially at the end of the school year.
- **Data walks out with them.** Mark sheets and exam files on laptops and drives.
- **A leavers checklist is clear evidence.** Signed returns can be sampled.

## The control

In plain words, A.5.11 asks the organisation to make sure staff and other parties return all its assets in their possession when their employment, contract or agreement ends. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Return of assets |
| Control Long Name | Leavers return all school assets and data |
| Control Number | A.5.11 |
| Control Description | Staff, contractors and learners who leave return school devices, keys, badges and data before their last day, and returns are recorded. |
| Supplemental Guidance | The leavers checklist covers laptops, tablets, phones, USB sticks, keys, ID badges and any school data on personal devices. Learners return school-loaned devices at the end of their course. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | School assets and data leave with departing staff |
| Category | Asset management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.11 |
| Affected Assets | Staff laptops, keys, badges, USB sticks |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: returns depend on goodwill at the end of the year |
| Current Impact | Medium: lost equipment and data on unreturned devices |
| Risk Assessment | If leavers keep school devices, keys or data, the school loses equipment and cannot protect the data on it, and former staff may keep physical access. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.11 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Bursar · office, IT |
| Mitigation Percent | 40 |
| Current Solution | No checklist; final pay not linked to returns. |
| Security Requirements | A leavers checklist signed by IT and the office; asset register updated on return; final clearance before last day. |
| Security Recommendations | Link the checklist to the access removal step in A.5.15. |
| Mitigation controls | A.5.11 Return of assets |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.11 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly leavers return check |
| Control Name | Return of assets (A.5.11) |
| Tester · Additional Stakeholders | Bursar · Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that every leaver returned school assets. |
| Approximate Time | 1 hour |
| Tags | leavers, assets |

**Test Steps**

1. List leavers this term.
2. Check each has a signed checklist.
3. Compare their assigned assets in the register with returns.

**Expected Results** (the pass criteria)

- Every leaver has a signed checklist.
- Every assigned asset is returned or recorded as written off with approval.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Signed checklists.
- The asset register extract.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Leaver clearance | Each leaver's last week | Office | Outside SimpleRisk (leavers checklist) |
| Termly leavers return check (the audit) | Every 90 days, raised 14 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Checklist review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
