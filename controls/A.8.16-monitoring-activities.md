# A.8.16 Monitoring activities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Logs only help if someone watches.** A.8.15 keeps them; this looks at them.
- **Unusual activity is the warning.** Sign-ins at 3 a.m. or from abroad.
- **Alerts can be built in.** Email and cloud consoles offer them.

## The control

In plain words, A.8.16 asks the organisation to monitor networks, systems and applications for unusual behaviour and act on possible incidents. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Monitoring activities |
| Control Long Name | Alerts on unusual activity, reviewed and acted on |
| Control Number | A.8.16 |
| Control Description | Alerts are set up for unusual activity on email, cloud storage, the SIS and the network, and each alert is reviewed and acted on. |
| Supplemental Guidance | Alerts: sign-ins from unusual countries, mass file downloads, new mail-forwarding rules, admin role changes, spikes in network traffic. Reviewed daily by IT. |
| Control Class · Phase · Family · Priority | Technical · Detect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Attacks in progress are not noticed |
| Category | Monitoring |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.16 |
| Affected Assets | Email, cloud storage, SIS, network |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: no alerts configured |
| Current Impact | High: account takeovers run for weeks |
| Risk Assessment | If no one watches for unusual activity, attackers can stay in accounts and systems for weeks before anyone notices. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.16 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (built-in alerts) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 40 |
| Current Solution | Default alerts only, sent to an unread mailbox. |
| Security Requirements | Key alerts set up; alerts to a monitored address; a daily review; links to incident reporting. |
| Security Recommendations | Start with a small set of high-value alerts to avoid alert fatigue. |
| Mitigation controls | A.8.16 Monitoring activities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.16 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly monitoring check |
| Control Name | Monitoring activities (A.8.16) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that alerts fire and are acted on. |
| Approximate Time | 30 minutes |
| Tags | monitoring, alerts |

**Test Steps**

1. Trigger a test alert, such as a new forwarding rule on a test account.
2. Check it arrived and was handled.
3. Review the month's alerts.

**Expected Results** (the pass criteria)

- The test alert arrived and was handled within a day.
- Every alert has an action.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Test notes.
- Alert review note.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Alert triage | Daily | IT | Outside SimpleRisk (admin consoles) |
| Monthly monitoring check (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Alert set review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
