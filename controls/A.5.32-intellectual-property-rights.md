# A.5.32 Intellectual property rights

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Unlicensed software is common.** Copied installers on lab PCs.
- **Teaching materials have owners.** Textbooks and past papers carry copyright.
- **Licences can be counted.** Installs against licences is a clear check.

## The control

In plain words, A.5.32 asks the organisation to protect intellectual property rights, including using software and materials only within their licence terms. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Intellectual property rights |
| Control Long Name | Software and materials used within licence terms |
| Control Number | A.5.32 |
| Control Description | Software is installed only with a valid licence, and copyrighted teaching and exam materials are used within their terms. |
| Supplemental Guidance | A software licence register; only IT installs software; past papers and textbooks copied only as their terms allow. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | The school uses unlicensed software or materials |
| Category | Compliance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.32 |
| Affected Assets | Lab PCs, staff laptops, teaching materials |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: copied installers are in use |
| Current Impact | Medium: fines, and unlicensed software is often a malware source |
| Risk Assessment | If unlicensed software or materials are used, the school risks fines and reputational harm, and pirated software may carry malware. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.32 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time; licence costs budgeted separately) |
| Mitigation Owner · Team | Head of IT · IT, heads of department |
| Mitigation Percent | 40 |
| Current Solution | Copied installers on several lab PCs; no licence record. |
| Security Requirements | A licence register; installs only by IT; removal of unlicensed software; guidance for staff on copying materials. |
| Security Recommendations | Use free and open-source alternatives where they meet the need. |
| Mitigation controls | A.5.32 Intellectual property rights |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.32 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual licence check |
| Control Name | Intellectual property rights (A.5.32) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that installed software is licensed. |
| Approximate Time | 2 hours |
| Tags | licensing, software |

**Test Steps**

1. Export installed software from five lab PCs and two staff laptops.
2. Compare with the licence register.
3. Check install counts against licence counts for the main products.

**Expected Results** (the pass criteria)

- All software found is licensed or free to use.
- No product exceeds its licence count.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Software exports.
- The licence register.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Licence register updates | Each purchase | IT | Outside SimpleRisk (licence register) |
| Annual licence check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
