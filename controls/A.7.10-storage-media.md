# A.7.10 Storage media

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **USB sticks are everywhere in schools.** Staff and learners use them daily.
- **They are easily lost.** A lost stick with mark sheets is a data breach.
- **They spread malware.** Sticks used in internet cafés carry infections back.

## The control

In plain words, A.7.10 asks the organisation to manage storage media through its whole life, from acquisition and use to transport and disposal, in line with its classification scheme. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Storage media |
| Control Long Name | Removable media is controlled, encrypted where needed and wiped before disposal |
| Control Number | A.7.10 |
| Control Description | Removable storage that holds school data is school-issued, encrypted for Confidential data, logged, and wiped or destroyed when no longer needed. |
| Supplemental Guidance | Personal USB sticks are not used for learner or exam data. School sticks for Confidential data are encrypted. External backup drives are labelled and logged. Old media is wiped or destroyed with a record. |
| Control Class · Phase · Family · Priority | Technical · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Data on lost or reused USB drives is exposed |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.10 |
| Affected Assets | USB sticks, external drives, backup drives |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: unencrypted personal sticks hold mark sheets and reports |
| Current Impact | Medium: a lost stick exposes learner data |
| Risk Assessment | If school data is carried on personal, unencrypted media, a lost or reused stick can expose learner and exam data with no way to recover it. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.10 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (a few encrypted sticks) |
| Mitigation Owner · Team | Head of IT · IT, exams office |
| Mitigation Percent | 40 |
| Current Solution | Personal USB sticks used for mark sheets; old drives thrown away. |
| Security Requirements | Encrypted school-issued sticks for Confidential data; a media register; a wipe or destroy record; awareness that school storage is preferred. |
| Security Recommendations | Block unknown USB storage on exams office PCs. |
| Mitigation controls | A.7.10 Storage media |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.10 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly media register check |
| Control Name | Storage media (A.7.10) |
| Tester · Additional Stakeholders | Head of IT · exams officer |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that school media is tracked, encrypted and disposed of properly. |
| Approximate Time | 1 hour |
| Tags | media, usb |

**Test Steps**

1. Check every item in the media register is present.
2. Plug two school sticks into a test PC and confirm they ask for a password.
3. Check the disposal record for this term.
4. Check USB blocking on one exams office PC with an unknown stick.

**Expected Results** (the pass criteria)

- All registered media is present.
- Both sticks are encrypted.
- Every disposal has a wipe or destroy record.
- The unknown stick is blocked.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The media register.
- The disposal record.
- Screenshots of the encryption prompt and the block.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Media issue and return | As media is issued | IT | Outside SimpleRisk (media register) |
| Register check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
