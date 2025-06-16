# A.8.20 Networks security

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Staff, learners and guests share one network in many schools.** A learner's device can reach the finance PC.
- **Wi-Fi passwords leak quickly.** Once learners know the staff password, everyone does.
- **Separation is a clear, testable design.** A device on the learner Wi-Fi should not reach staff systems.

## The control

In plain words, A.8.20 asks the organisation to secure, manage and control networks and network devices to protect information in systems and applications. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Networks security |
| Control Long Name | Separate networks for staff, learners and guests |
| Control Number | A.8.20 |
| Control Description | Staff, learner and guest networks are separated, Wi-Fi uses strong passwords that change regularly, and network devices are secured and managed. |
| Supplemental Guidance | Separate Wi-Fi networks or VLANs for staff, learners, guests and office systems. Guest network has internet only. Wi-Fi passwords changed each term and when leaked. Router and switch admin limited to IT. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Learner or guest devices reach staff and office systems |
| Category | Network security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.20 |
| Affected Assets | Router, switches, Wi-Fi, office PCs |
| Owner | Head of IT (the Owner's Manager is the bursar) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | High: one flat network, and the Wi-Fi password is widely known |
| Current Impact | High: an infected learner device could reach finance and exam office PCs |
| Risk Assessment | If the network is flat and Wi-Fi passwords are shared, any device on site can reach staff and office systems, letting malware spread or data be intercepted. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.20 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | A middle cost range (a managed switch or access points) |
| Mitigation Owner · Team | Head of IT · IT, bursar |
| Mitigation Percent | 50 |
| Current Solution | One flat network; one Wi-Fi password shared with learners and visitors. |
| Security Requirements | Separate networks for staff, learners, guests and office; guest network internet only; termly Wi-Fi password change; network device admin passwords changed. |
| Security Recommendations | Put the exam office and bursary PCs on wired connections in their own network. |
| Mitigation controls | A.8.20 Networks security |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.20 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly network separation test |
| Control Name | Networks security (A.8.20) |
| Tester · Additional Stakeholders | Head of IT |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that networks are separated and Wi-Fi is controlled. |
| Approximate Time | 1 hour |
| Tags | network, wifi |

**Test Steps**

1. Connect a test laptop to the learner Wi-Fi and try to reach a staff PC and the router admin page.
2. Repeat from the guest Wi-Fi.
3. Check the date the Wi-Fi passwords were last changed.
4. Check router and switch admin access is limited to IT.

**Expected Results** (the pass criteria)

- Learner and guest networks cannot reach staff systems or admin pages.
- Wi-Fi passwords were changed this term.
- Only IT accounts can administer network devices.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The test notes with screenshots.
- The password change record.
- Network device admin user lists.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Wi-Fi password change | Each term, and whenever leaked | IT | Outside SimpleRisk (network devices) |
| Separation test (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Bursar | Risk Management → Perform Reviews |
| Network design review | Once a year, or after a network change | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
