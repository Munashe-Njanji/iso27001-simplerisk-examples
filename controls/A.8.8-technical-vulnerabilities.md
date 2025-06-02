# A.8.8 Management of technical vulnerabilities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Unpatched systems are an open door.** Many attacks use flaws that were fixed months earlier.
- **Schools often run old equipment.** Donated or long-serving PCs fall off vendor support.
- **Routers and websites are forgotten.** They face the internet and are rarely updated.

## The control

In plain words, A.8.8 asks the organisation to find out about technical vulnerabilities in its systems, judge its exposure, and take appropriate action. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Management of technical vulnerabilities |
| Control Long Name | Security updates applied on time; unsupported systems replaced |
| Control Number | A.8.8 |
| Control Description | Security updates are applied within set timeframes, and devices or software that no longer receive updates are replaced or isolated. |
| Supplemental Guidance | Critical updates within 14 days, others within 30 days. Covers operating systems, browsers, office software, network devices and the school website. Unsupported systems are listed with a replacement date. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Attackers exploit unpatched school systems |
| Category | Technical vulnerability management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.8 |
| Affected Assets | PCs and laptops, router and firewall, school website |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | High: updates are installed when someone notices, and some PCs run unsupported Windows |
| Current Impact | High: an exploited router or website could expose the whole network or deface the school's public face |
| Risk Assessment | If security updates are not applied and unsupported systems stay in use, attackers can exploit known flaws to get into the network, spread malware or take over the website. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.8 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (staff time; replacements budgeted separately) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 50 |
| Current Solution | Updates installed when someone notices; several PCs on unsupported Windows; router firmware never updated. |
| Security Requirements | Automatic updates turned on; a monthly patch day; a list of unsupported devices with a replacement plan; router and firewall firmware checked each term. |
| Security Recommendations | Scan public-facing systems, such as the website, each term with a free vulnerability scanner. |
| Mitigation controls | A.8.8 Management of technical vulnerabilities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.8 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly patch compliance check |
| Control Name | Management of technical vulnerabilities (A.8.8) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that updates are applied on time and unsupported systems are under control. |
| Approximate Time | 2 hours |
| Tags | patching, vulnerabilities |

**Test Steps**

1. Export update status from device management, or check 15 devices by hand.
2. Compare the router and firewall firmware versions with the vendor's latest security release.
3. List devices on unsupported operating systems and compare them with the replacement plan.
4. Check the website's core software and plugins for pending updates.

**Expected Results** (the pass criteria)

- At least 95% of devices have critical updates installed within 14 days of release.
- Router and firewall run the vendor's latest security release.
- Every unsupported device is on the list with a replacement date that has not passed.
- The website's core software and plugins are up to date.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The update status report or the 15-device sample sheet.
- Screenshots of firmware versions.
- The unsupported device list and the website update screen.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Patch day | Monthly | IT | Outside SimpleRisk (device management) |
| Patch check (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control review | Once a year | Head of IT and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
