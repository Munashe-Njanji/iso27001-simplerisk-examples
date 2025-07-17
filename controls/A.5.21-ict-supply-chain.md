# A.5.21 Managing information security in the ICT supply chain

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Cheap equipment can be compromised.** Grey-market routers and refurbished PCs.
- **Donated equipment arrives with unknown history.** It may carry old data or malware.
- **Purchase records are evidence.** Where and how equipment was bought.

## The control

In plain words, A.5.21 asks the organisation to manage security risks in the supply chain for IT products and services. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Managing information security in the ICT supply chain |
| Control Long Name | IT equipment and software bought from trusted sources |
| Control Number | A.5.21 |
| Control Description | IT equipment and software are bought from reputable sources, donated or refurbished devices are wiped and rebuilt before use, and devices get vendor security updates. |
| Supplemental Guidance | Approved suppliers list; no network equipment from unknown sellers; donated devices re-imaged (A.8.9) and checked for support status before use. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Compromised or unsupported equipment enters the school |
| Category | Third-party management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.21 |
| Affected Assets | Routers, PCs, donated devices |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | Low: most equipment comes from known suppliers |
| Current Impact | Medium: compromised network equipment could expose traffic |
| Risk Assessment | If equipment comes from unknown sources or donations without checks, it may carry malware, old data or be out of vendor support. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.21 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · bursar |
| Mitigation Percent | 30 |
| Current Solution | Donations used as received. |
| Security Requirements | An approved suppliers list; donations re-imaged before use; support status checked. |
| Security Recommendations | Decline donations too old to receive security updates. |
| Mitigation controls | A.5.21 Managing information security in the ICT supply chain |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.21 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual supply chain check |
| Control Name | Managing information security in the ICT supply chain (A.5.21) |
| Tester · Additional Stakeholders | Head of IT · bursar |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that new equipment came from trusted sources and was prepared. |
| Approximate Time | 1 hour |
| Tags | supply-chain |

**Test Steps**

1. List equipment added this year.
2. Check source and, for donations, the re-image record.

**Expected Results** (the pass criteria)

- All new equipment came from approved suppliers or was re-imaged.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The equipment list.
- Re-image records.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Purchase approval | Each purchase or donation | Bursar | Outside SimpleRisk (purchase records) |
| Annual supply chain check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Supplier list review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
