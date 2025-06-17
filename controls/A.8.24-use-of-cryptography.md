# A.8.24 Use of cryptography

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Encryption protects data when everything else fails.** A stolen laptop is a nuisance, not a breach.
- **It is mostly built in.** Modern systems encrypt with a setting.
- **Keys need managing.** Recovery keys lost means data lost.

## The control

In plain words, A.8.24 asks the organisation to define and put in place rules for using cryptography effectively, including managing cryptographic keys. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Use of cryptography |
| Control Long Name | Encryption at rest and in transit, with managed recovery keys |
| Control Number | A.8.24 |
| Control Description | School data is encrypted on laptops, backup drives and removable media, websites and portals use HTTPS, and recovery keys are stored securely. |
| Supplemental Guidance | Full-disk encryption on laptops; encrypted backups (see A.8.13); encrypted USB sticks for Confidential data (see A.7.10); HTTPS on the school website and portals. Recovery keys stored in device management or a sealed register, not with the device. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Unencrypted data is read after loss or interception |
| Category | Sensitive data management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.24 |
| Affected Assets | Laptops, backup drives, USB sticks, school website |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: some devices and backups are unencrypted |
| Current Impact | High: anyone holding a lost device or drive can read its data |
| Risk Assessment | If devices, backups and connections are not encrypted, lost equipment or intercepted traffic exposes learner and staff data, and lost recovery keys can lock the school out of its own data. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.24 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (built-in tools) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 50 |
| Current Solution | Some laptops encrypted; backup drive unencrypted; recovery keys saved on the same laptops. |
| Security Requirements | Encryption on all laptops and backup drives; HTTPS on all school web services; a recovery key register held apart from devices; a short encryption standard. |
| Security Recommendations | Test a recovery key once a year so the process is known. |
| Mitigation controls | A.8.24 Use of cryptography |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.24 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly encryption check |
| Control Name | Use of cryptography (A.8.24) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that data is encrypted and recovery keys can be found. |
| Approximate Time | 1 hour |
| Tags | encryption, cryptography |

**Test Steps**

1. Check encryption status on all laptops and backup drives.
2. Check the school website and portals load only over HTTPS with a valid certificate.
3. Pick two laptops and find their recovery keys in the register.

**Expected Results** (the pass criteria)

- All laptops and backup drives are encrypted.
- All web services use HTTPS with valid certificates.
- Both recovery keys are found in the register.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The encryption status report.
- Certificate screenshots.
- The key register check note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Encrypt new devices | Each new device | IT | Outside SimpleRisk (device management) |
| Encryption check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Standard review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
