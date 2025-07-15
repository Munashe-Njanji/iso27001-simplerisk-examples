# A.5.7 Threat intelligence

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Threats change each month.** New scams target parents and fee payments.
- **Free alerts exist.** National CERTs and vendors publish warnings.
- **Acting on alerts is the point.** A log shows what changed because of them.

## The control

In plain words, A.5.7 asks the organisation to collect and analyse information about security threats to produce threat intelligence. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Threat intelligence |
| Control Long Name | Threat alerts collected, assessed and acted on |
| Control Number | A.5.7 |
| Control Description | The Head of IT subscribes to threat alerts relevant to the school, reviews them monthly and records any action taken. |
| Supplemental Guidance | Sources: the national CERT, vendor security advisories for systems in use, education sector warnings. Relevant alerts lead to staff warnings, patches or rule changes. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 20 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | The school is caught by a threat that was publicly warned about |
| Category | Technical vulnerability management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.7 |
| Affected Assets | All school systems |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: no alerts followed |
| Current Impact | Medium: avoidable incidents |
| Risk Assessment | If the school does not follow threat alerts, it is caught by scams and attacks that others were warned about. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.7 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (free alert sources) |
| Mitigation Owner · Team | Head of IT |
| Mitigation Percent | 20 |
| Current Solution | No alert subscriptions. |
| Security Requirements | Subscriptions to key sources; a monthly review; an action log. |
| Security Recommendations | Forward scam warnings aimed at parents to the office for newsletters. |
| Mitigation controls | A.5.7 Threat intelligence |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.7 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly threat review check |
| Control Name | Threat intelligence (A.5.7) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that alerts were reviewed and acted on. |
| Approximate Time | 30 minutes |
| Tags | threat-intel |

**Test Steps**

1. Check the month's review note.
2. Pick one relevant alert and check the action taken.

**Expected Results** (the pass criteria)

- The monthly note exists.
- The sampled alert has a recorded action or a reason for none.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The review note.
- The action log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Alert reading | Weekly | Head of IT | Outside SimpleRisk (alert log) |
| Monthly threat review check (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Source review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
