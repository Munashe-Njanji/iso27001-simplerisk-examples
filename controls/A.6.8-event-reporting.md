# A.6.8 Information security event reporting

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Staff see problems first.** A strange email or a missing laptop.
- **Reporting must be easy.** One address, one number.
- **A blame-free culture gets more reports.** People report early when they are thanked.

## The control

In plain words, A.6.8 asks the organisation to give staff a way to report observed or suspected security events quickly through appropriate channels. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security event reporting |
| Control Long Name | One easy reporting route that staff use |
| Control Number | A.6.8 |
| Control Description | Staff and learners have one simple route to report suspected security events, and reports are acknowledged. |
| Supplemental Guidance | A reporting email address, a phone number and a report-phishing button in email. Posters in staffrooms and labs. Reports acknowledged within one working day. |
| Control Class · Phase · Family · Priority | Administrative · Detect · People · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Problems are noticed but not reported |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.8 |
| Affected Assets | All school systems |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: no clear route, and staff fear blame |
| Current Impact | Medium: incidents found late |
| Risk Assessment | If reporting is unclear or feared, staff stay silent about suspicious emails or lost devices, and incidents are found late. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.8 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 40 |
| Current Solution | Reports go to whoever is nearest. |
| Security Requirements | One reporting address and number; a report button in email; posters; acknowledgement within one day. |
| Security Recommendations | Thank reporters publicly in staff briefings. |
| Mitigation controls | A.6.8 Information security event reporting |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.8 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly reporting route test |
| Control Name | Information security event reporting (A.6.8) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that the route works and staff know it. |
| Approximate Time | 30 minutes |
| Tags | reporting, events |

**Test Steps**

1. Send a test report through each route.
2. Check acknowledgement time.
3. Ask five staff the reporting route.

**Expected Results** (the pass criteria)

- Every test report was acknowledged within one working day.
- At least four of five staff know the route.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Test report records.
- Staff check notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Report handling | Each report | IT | Outside SimpleRisk (event log) |
| Termly reporting route test (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Route review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
