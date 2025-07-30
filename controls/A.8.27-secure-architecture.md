# A.8.27 Secure system architecture and engineering principles

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Good design avoids whole classes of flaws.** Least privilege, defence in depth.
- **Principles guide quick decisions.** Even for small apps.
- **A short document is enough.** Applied to each design.

## The control

In plain words, A.8.27 asks the organisation to set, document and apply principles for engineering secure systems. Here it covers in-house apps (such as a report card generator) and the school website and the school network. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Secure system architecture and engineering principles |
| Control Long Name | Written design principles applied to school systems |
| Control Number | A.8.27 |
| Control Description | A short set of secure design principles is written down and applied when designing apps and changing the network. |
| Supplemental Guidance | Principles: least privilege, deny by default, separate zones (A.8.22), no secrets in code, secure defaults, log important actions, plan for failure. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Systems are designed in ways that are hard to secure |
| Category | Application security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.27 |
| Affected Assets | In-house apps, network design |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: few systems are designed in-house |
| Current Impact | Medium: built-in weaknesses |
| Risk Assessment | Without design principles, systems are built with broad access and weak defaults that are hard to fix later. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.27 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · developers |
| Mitigation Percent | 30 |
| Current Solution | No written principles. |
| Security Requirements | A one-page principles document; reference in design reviews. |
| Security Recommendations | Revisit principles after each major incident. |
| Mitigation controls | A.8.27 Secure system architecture and engineering principles |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.27 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual design principles check |
| Control Name | Secure system architecture and engineering principles (A.8.27) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that principles exist and were applied. |
| Approximate Time | 30 minutes |
| Tags | architecture, design |

**Test Steps**

1. Check the principles document is current.
2. Check one design from this year refers to them.

**Expected Results** (the pass criteria)

- The document is current.
- The sampled design applies the principles.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The principles document.
- Design notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Design reviews | Each new design | Head of IT | Outside SimpleRisk (design notes) |
| Annual design principles check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Principles review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
