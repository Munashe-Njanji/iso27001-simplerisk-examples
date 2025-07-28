# A.8.21 Security of network services

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **The internet provider is part of the security.** Their router, their DNS, their support.
- **Service terms are rarely read.** What security is included?
- **Settings can be checked.** Provider portal and router.

## The control

In plain words, A.8.21 asks the organisation to identify, put in place and monitor security mechanisms, service levels and requirements for network services. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Security of network services |
| Control Long Name | Network services set up and agreed securely |
| Control Number | A.8.21 |
| Control Description | Internet and network services have agreed security features and service levels, and provider-managed equipment is configured securely. |
| Supplemental Guidance | The provider's router admin password changed; remote management by the provider limited; DNS filtering (A.8.23) in place; a support contact and expected fix time recorded. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Network services are insecure or unreliable |
| Category | Network security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.21 |
| Affected Assets | Internet link, provider router, DNS |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: provider router on default settings |
| Current Impact | Medium: exposure of the network or long outages |
| Risk Assessment | If network services are used without agreed security and service levels, the provider's equipment may expose the network and outages may last days. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.21 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · bursar |
| Mitigation Percent | 40 |
| Current Solution | Provider router on defaults; no agreed fix times. |
| Security Requirements | Secure router settings; agreed service levels; recorded support route. |
| Security Recommendations | Compare providers at contract renewal. |
| Mitigation controls | A.8.21 Security of network services |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.21 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual network services review |
| Control Name | Security of network services (A.8.21) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that network services are secured and meet service levels. |
| Approximate Time | 1 hour |
| Tags | network-services, isp |

**Test Steps**

1. Check router settings.
2. Check the agreed service levels and this year's outages against them.

**Expected Results** (the pass criteria)

- Router settings secure.
- Service levels documented and mostly met, or raised with the provider.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Settings screenshots.
- Outage log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Outage logging | Each outage | IT | Outside SimpleRisk (outage log) |
| Annual network services review (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Provider review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
