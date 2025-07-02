# A.7.1 Physical security perimeters

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **The school boundary is the first line.** Fences, gates and reception.
- **Secure areas need a defined edge.** Server room, exam store and bursary.
- **It is checked by walking.** A perimeter walk gives clear evidence.

## The control

In plain words, A.7.1 asks the organisation to define and use security perimeters to protect areas that contain information and other associated assets. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Physical security perimeters |
| Control Long Name | Defined perimeters around the site and secure areas |
| Control Number | A.7.1 |
| Control Description | The school boundary and secure areas have defined perimeters with working fences, doors, locks and window bars, checked regularly. |
| Supplemental Guidance | Perimeters: site boundary with controlled gates; buildings locked after hours; secure areas (server room, exam store, bursary) with solid doors, locks and no easy window access. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Intruders enter the site or secure areas |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.1 |
| Affected Assets | Site, server room, exam store, bursary |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: gaps in the fence and weak window bars |
| Current Impact | High: theft of equipment, exam papers or cash |
| Risk Assessment | If perimeters have gaps, intruders can enter the site and secure areas, stealing equipment, exam papers or cash. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.1 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (repairs and locks) |
| Mitigation Owner · Team | Bursar · grounds staff, Head of IT |
| Mitigation Percent | 40 |
| Current Solution | Fence gaps; server room window without bars. |
| Security Requirements | Repair fence gaps; bars on secure area windows; solid doors with good locks; a site perimeter map. |
| Security Recommendations | Light the approach to secure areas at night. |
| Mitigation controls | A.7.1 Physical security perimeters |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.1 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly perimeter walk |
| Control Name | Physical security perimeters (A.7.1) |
| Tester · Additional Stakeholders | Bursar · grounds staff |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that perimeters are intact. |
| Approximate Time | 1 hour |
| Tags | perimeter, physical |

**Test Steps**

1. Walk the site boundary and note any gaps.
2. Check doors, locks and windows of secure areas.
3. Compare with the perimeter map.

**Expected Results** (the pass criteria)

- No unrepaired gaps in the boundary.
- Secure area doors, locks and windows intact.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The dated walk checklist.
- Photos of any issues.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Repairs | As found | Grounds staff | Outside SimpleRisk (maintenance log) |
| Termly perimeter walk (the audit) | Every 90 days, raised 14 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Perimeter review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
