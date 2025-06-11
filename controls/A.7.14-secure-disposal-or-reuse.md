# A.7.14 Secure disposal or re-use of equipment

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools donate and sell old computers.** Hard drives often still hold staff and learner files.
- **Printers and copiers store documents too.** Their drives are forgotten.
- **A certificate is clear evidence.** Wipe or destruction records can be checked.

## The control

In plain words, A.7.14 asks the organisation to check equipment with storage media so that sensitive data and licensed software are removed or securely overwritten before disposal or re-use. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Secure disposal or re-use of equipment |
| Control Long Name | Drives are wiped or destroyed before equipment leaves |
| Control Number | A.7.14 |
| Control Description | Every device with storage is securely wiped or its drive destroyed before it is disposed of, donated, sold or reassigned, and a record is kept. |
| Supplemental Guidance | Covers PCs, laptops, tablets, phones, printers and copiers with drives, and servers. Wiping uses a recognised tool. Destruction by a provider gives a certificate. Reassigned staff laptops are reset before the next user. |
| Control Class · Phase · Family · Priority | Technical · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Old school devices leave with data still on them |
| Category | Asset management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.14 |
| Affected Assets | Retired PCs, laptops, copiers |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: devices are donated or sold with files deleted but not wiped |
| Current Impact | High: recoverable learner and staff data leaves the school |
| Risk Assessment | If devices are disposed of without a secure wipe, the next owner can recover learner, staff or finance files, causing a data breach the school does not know about. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.14 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (a free wiping tool and staff time) |
| Mitigation Owner · Team | Head of IT · IT, bursar |
| Mitigation Percent | 50 |
| Current Solution | Files deleted before donation; copiers returned to the lessor without checking. |
| Security Requirements | A secure wipe with a recognised tool, or physical destruction; a disposal record with serial number and method; copier drive wipe written into lease returns. |
| Security Recommendations | Link the disposal record to the asset inventory (A.5.9). |
| Mitigation controls | A.7.14 Secure disposal or re-use of equipment |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.14 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly disposal record check |
| Control Name | Secure disposal or re-use of equipment (A.7.14) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that every device that left the school was wiped or destroyed. |
| Approximate Time | 1 hour |
| Tags | disposal, reuse, assets |

**Test Steps**

1. List devices marked as disposed or reassigned in the inventory this term.
2. Match each one to a wipe or destruction record.
3. Boot one device waiting for disposal and confirm no school data is present.

**Expected Results** (the pass criteria)

- Every disposed or reassigned device has a matching record.
- The checked device holds no school data.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The inventory extract.
- Wipe logs or destruction certificates.
- The spot check note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Wipe before disposal | Each device leaving | IT | Outside SimpleRisk (disposal record) |
| Disposal check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Bursar | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
