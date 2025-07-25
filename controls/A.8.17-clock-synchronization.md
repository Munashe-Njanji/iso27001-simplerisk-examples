# A.8.17 Clock synchronization

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Logs need correct times.** Otherwise events cannot be matched.
- **Exam evidence depends on times.** When a file was opened or sent.
- **It is a quick setting.** Easy to check.

## The control

In plain words, A.8.17 asks the organisation to synchronise the clocks of its information processing systems to approved time sources. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Clock synchronization |
| Control Long Name | All systems use the same correct time source |
| Control Number | A.8.17 |
| Control Description | Servers, network devices, PCs and cameras take their time from a standard internet time source and use the correct time zone. |
| Supplemental Guidance | Time source set on the router and server; PCs sync from the domain or internet time; CCTV recorder time checked. |
| Control Class · Phase · Family · Priority | Technical · Detect · Technological · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 20 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Wrong clocks make logs and evidence unreliable |
| Category | Monitoring |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.17 |
| Affected Assets | Server, router, PCs, CCTV |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: the CCTV recorder and router drift |
| Current Impact | Low: investigations become harder |
| Risk Assessment | If clocks differ between systems, logs cannot be matched during an investigation and evidence may be questioned. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.17 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT |
| Mitigation Percent | 20 |
| Current Solution | Router and CCTV set by hand. |
| Security Requirements | Time sync on all systems; correct time zone. |
| Security Recommendations | Check after each power cut, since some devices reset. |
| Mitigation controls | A.8.17 Clock synchronization |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.17 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly clock check |
| Control Name | Clock synchronization (A.8.17) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that systems agree on the time. |
| Approximate Time | 15 minutes |
| Tags | time, ntp |

**Test Steps**

1. Compare the time on the server, router, two PCs and the CCTV recorder with a reference.

**Expected Results** (the pass criteria)

- All are within one minute of the reference.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Screenshots or notes of each time.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Sync settings | On setup | IT | Outside SimpleRisk (device settings) |
| Termly clock check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
