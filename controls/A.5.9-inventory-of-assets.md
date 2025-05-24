# A.5.9 Inventory of information and other associated assets

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **You can't protect what you haven't listed.** Every other control in this set (malware, patching, backup) needs to know which devices and systems exist.
- **Schools lose track of equipment quickly.** Laptops, tablets and lab PCs move between rooms, and staff leave with devices.
- **It covers information as well as hardware.** Marks, exam entries, finance and HR records are assets with owners too.

## The control

In plain words, A.5.9 asks the organisation to keep an inventory of its information and the assets that hold it, each with an owner, and to keep that inventory up to date. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Inventory of information and other associated assets |
| Control Long Name | School assets are listed with an owner and kept current |
| Control Number | A.5.9 |
| Control Description | All IT equipment, systems and key information sets are recorded in one inventory with a named owner, location and status, and the inventory is kept current. |
| Supplemental Guidance | Include devices, software, cloud services and information sets such as marks, exam entries, finance and HR records. Disposals and transfers are recorded in the same week they happen. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Lost or untracked devices and data go unnoticed |
| Category | Asset management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.9 |
| Affected Assets | Staff laptops, lab PCs, tablets, cloud accounts |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | High: equipment moves between rooms, staff leave with devices, and the list is only checked once a year |
| Current Impact | Medium: lost devices cost money and some hold learner data |
| Risk Assessment | If devices and data sets are not tracked, losses and thefts go unnoticed, devices miss security updates, and data on them is not protected or wiped. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.9 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (asset tags and staff time) |
| Mitigation Owner · Team | Head of IT · IT, with the bursar |
| Mitigation Percent | 40 |
| Current Solution | A spreadsheet updated once a year at stocktake. |
| Security Requirements | One register with owner, location, serial number and status for every device and system; asset tags on hardware; a sign-out record for staff devices; disposals approved by the bursar. |
| Security Recommendations | Reconcile the register against the device management or network list each month; add device return to the staff leavers checklist. |
| Mitigation controls | A.5.9 Inventory of information and other associated assets |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.9 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly inventory spot check |
| Control Name | Inventory of information and other associated assets (A.5.9) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that the register matches what is really in the school. |
| Approximate Time | 2 hours |
| Tags | assets, inventory |

**Test Steps**

1. Export the register and pick 20 entries at random.
2. Find each of the 20 at its recorded location and note any that are missing or elsewhere.
3. Walk three rooms, pick 10 devices you find, and check that each one is in the register.
4. Check that every disposal recorded this term has the bursar's approval.
5. Check that every staff leaver this term returned their devices or has them recorded as transferred.

**Expected Results** (the pass criteria)

- At least 19 of the 20 sampled entries are found at their recorded location.
- All 10 devices found in rooms are in the register.
- Every disposal this term has the bursar's approval.
- Every leaver's devices are returned or recorded.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The register export, dated within the audit window.
- The completed sample sheet, signed by the tester.
- Disposal approvals and the leavers checklist for the term.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Register updates | As changes happen, within the same week | IT | Outside SimpleRisk (the register) |
| Spot check (the audit) | Every 90 days, raised 14 days ahead | Head of IT, with the bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Bursar | Risk Management → Perform Reviews |
| Control review | Once a year, or after a major purchase or move | Head of IT and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
