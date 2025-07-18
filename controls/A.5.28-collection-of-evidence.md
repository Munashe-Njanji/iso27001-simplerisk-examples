# A.5.28 Collection of evidence

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Some incidents end in disciplinary or legal action.** Evidence must hold up.
- **Well-meant actions destroy evidence.** Wiping a laptop too early.
- **Simple rules preserve it.** Isolate, record, do not alter.

## The control

In plain words, A.5.28 asks the organisation to have procedures for identifying, collecting, acquiring and preserving evidence about security events. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Collection of evidence |
| Control Long Name | Evidence from incidents preserved properly |
| Control Number | A.5.28 |
| Control Description | Evidence from serious incidents is preserved before systems are cleaned, with a record of who handled it and when. |
| Supplemental Guidance | Steps: isolate the device rather than wiping, export logs, take screenshots with time, keep a handling record, and get specialist help for legal cases. |
| Control Class · Phase · Family · Priority | Administrative · Respond · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Evidence is lost or unusable after an incident |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.28 |
| Affected Assets | Devices, logs, emails |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: serious cases are rare |
| Current Impact | Medium: disciplinary or legal action fails for lack of evidence |
| Risk Assessment | If evidence is not preserved, the school cannot support disciplinary, insurance or legal action after a serious incident. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.28 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · Head of IT |
| Mitigation Percent | 30 |
| Current Solution | Devices cleaned immediately after incidents. |
| Security Requirements | An evidence section in the incident plan; a handling record form. |
| Security Recommendations | Know which outside specialist to call for legal cases. |
| Mitigation controls | A.5.28 Collection of evidence |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.28 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual evidence handling check |
| Control Name | Collection of evidence (A.5.28) |
| Tester · Additional Stakeholders | Deputy head · Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that evidence steps are known and were followed. |
| Approximate Time | 30 minutes |
| Tags | evidence, forensics |

**Test Steps**

1. Check the incident plan includes evidence steps.
2. For any serious incident this year, check the handling record.

**Expected Results** (the pass criteria)

- The plan includes evidence steps.
- Every serious incident has a handling record.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Plan extract.
- Handling records.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Evidence handling | Each serious incident | Incident lead | Outside SimpleRisk (handling record) |
| Annual evidence handling check (the audit) | Every 365 days, raised 30 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Procedure review | Once a year | Deputy head | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
