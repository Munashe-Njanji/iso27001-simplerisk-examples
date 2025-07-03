# A.7.8 Equipment siting and protection

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Where equipment sits matters.** Screens facing windows, printers in corridors.
- **Shared printers leak documents.** Exam and HR prints left uncollected.
- **It is visible.** A walk-round shows problems.

## The control

In plain words, A.7.8 asks the organisation to site equipment securely and protect it. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Equipment siting and protection |
| Control Long Name | Equipment placed to reduce overlooking, damage and theft |
| Control Number | A.7.8 |
| Control Description | Screens showing sensitive data cannot be seen from public areas, printers for sensitive work are in controlled rooms, and portable equipment is secured. |
| Supplemental Guidance | Exams office and bursary screens face away from windows and doors. Sensitive printing goes to printers in controlled rooms or uses secure release. Lab PCs secured with cable locks where theft is a risk. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Sensitive screens or printouts are seen, or equipment stolen |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.8 |
| Affected Assets | Office PCs, printers, lab equipment |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: the shared printer sits in a corridor |
| Current Impact | Medium: exposed printouts or stolen equipment |
| Risk Assessment | If equipment is badly sited, visitors and learners can see sensitive screens or printouts, and equipment is easier to steal. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.8 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (moving equipment, cable locks) |
| Mitigation Owner · Team | Head of IT · IT, bursar |
| Mitigation Percent | 40 |
| Current Solution | Shared corridor printer; bursary screen faces the window. |
| Security Requirements | Move sensitive printing to a controlled room; turn screens; cable locks in labs. |
| Security Recommendations | Use privacy filters on screens at reception. |
| Mitigation controls | A.7.8 Equipment siting and protection |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.8 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly siting walk-round |
| Control Name | Equipment siting and protection (A.7.8) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that equipment is sited and protected as required. |
| Approximate Time | 1 hour |
| Tags | siting, physical |

**Test Steps**

1. Walk office areas and check screen positions.
2. Check the shared printer for uncollected sensitive prints.
3. Check lab cable locks.

**Expected Results** (the pass criteria)

- No sensitive screen visible from public areas.
- No sensitive prints left uncollected.
- Cable locks in place.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The walk-round checklist.
- Photos.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Placement on install | Each new device | IT | Outside SimpleRisk (asset register) |
| Termly siting walk-round (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
