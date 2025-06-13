# A.8.9 Configuration management

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Lab PCs drift over time.** Learners change settings and install programs.
- **A standard build saves time.** Rebuilding a PC from a known image is fast.
- **Settings can be compared.** A documented baseline makes checking simple.

## The control

In plain words, A.8.9 asks the organisation to establish, document, put in place, monitor and review security configurations of its hardware, software, services and networks. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Configuration management |
| Control Long Name | Documented secure settings for PCs, router and cloud services |
| Control Number | A.8.9 |
| Control Description | Lab PCs, staff laptops, the router and key cloud services have documented secure settings, and devices are built from a standard image. |
| Supplemental Guidance | Baselines cover: default passwords changed, unused services off, standard user accounts for learners, firewall on, auto-updates on. Changes to baselines are recorded. Lab PCs are re-imaged each term. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Insecure or drifting settings leave systems exposed |
| Category | Technical vulnerability management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.9 |
| Affected Assets | Lab PCs, staff laptops, router, cloud services |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | High: PCs are set up by hand, and the router still has its default admin password |
| Current Impact | Medium: weak settings make malware and misuse easier |
| Risk Assessment | If systems are set up inconsistently and settings drift, default passwords and unnecessary services remain, making attacks and misuse easier. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.9 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT |
| Mitigation Percent | 40 |
| Current Solution | PCs set up by hand; router on default admin password; no record of settings. |
| Security Requirements | Written baselines; a standard PC image; router default password changed; a change log; termly re-imaging of lab PCs. |
| Security Recommendations | Use a free imaging or deployment tool to speed up rebuilds. |
| Mitigation controls | A.8.9 Configuration management |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.9 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly configuration check |
| Control Name | Configuration management (A.8.9) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that systems match their documented baselines. |
| Approximate Time | 2 hours |
| Tags | configuration, hardening |

**Test Steps**

1. Pick five lab PCs and two staff laptops and compare their settings with the baseline.
2. Try the router's default admin password.
3. Check the change log for this term's baseline changes.
4. Check the date lab PCs were last re-imaged.

**Expected Results** (the pass criteria)

- All seven devices match the baseline, or each difference has a recorded reason.
- The default router password does not work.
- Lab PCs were re-imaged this term.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The baseline comparison sheet.
- The router test note.
- The change log extract.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Change log | Each baseline change | IT | Outside SimpleRisk (change log) |
| Configuration check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Baseline review | Once a year, or when a new OS version is adopted | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
