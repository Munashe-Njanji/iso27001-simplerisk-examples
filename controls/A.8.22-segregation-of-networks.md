# A.8.22 Segregation of networks

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **A.8.20 separates users; this separates systems.** Servers, cameras and office PCs.
- **Cameras and printers are weak devices.** They should not share a network with finance.
- **Firewall rules are testable.** Try to reach one segment from another.

## The control

In plain words, A.8.22 asks the organisation to separate groups of information services, users and systems in its networks. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Segregation of networks |
| Control Long Name | Servers, office systems and devices in separate network zones |
| Control Number | A.8.22 |
| Control Description | The network is divided into zones, such as servers, office, staff, learners, guests and devices like cameras and printers, with rules controlling traffic between them. |
| Supplemental Guidance | Only needed traffic allowed between zones. Cameras and printers cannot reach the internet or the office zone except where needed. Server zone reachable only on required ports. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | A compromised device reaches critical systems |
| Category | Network security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.22 |
| Affected Assets | Server, office PCs, cameras, printers |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: cameras and printers share the office network |
| Current Impact | High: an attacker moves from a weak device to finance or exam systems |
| Risk Assessment | If systems are not separated, an attacker who takes over a camera or printer can move straight to the server or office PCs. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.22 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (a managed switch or firewall) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 50 |
| Current Solution | One flat network for all devices. |
| Security Requirements | Defined zones; rules between zones; documented network diagram. |
| Security Recommendations | Start by moving cameras and printers to their own zone. |
| Mitigation controls | A.8.22 Segregation of networks |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.22 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual zone separation test |
| Control Name | Segregation of networks (A.8.22) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that zones are separated as designed. |
| Approximate Time | 1 hour |
| Tags | segmentation, firewall |

**Test Steps**

1. From the device zone, try to reach the server and office PCs.
2. From the office zone, check only allowed server ports respond.

**Expected Results** (the pass criteria)

- Blocked traffic is blocked.
- Only allowed ports respond.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Test notes.
- The network diagram.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Rule changes | As needed, through change management | IT | Outside SimpleRisk (firewall) |
| Annual zone separation test (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Design review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
