# A.5.23 Information security for use of cloud services

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools run on cloud services.** Email, file storage, the student information system and video calls.
- **Settings decide the security.** The same service is safe or exposed depending on how it is set up.
- **Free sign-ups create shadow IT.** Teachers sign up for apps that hold learner data.

## The control

In plain words, A.5.23 asks the organisation to set processes for acquiring, using, managing and exiting cloud services, in line with its security requirements. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security for use of cloud services |
| Control Long Name | Approved cloud services with secure settings |
| Control Number | A.5.23 |
| Control Description | Only approved cloud services hold school data, each with an owner, secure settings and an exit plan. |
| Supplemental Guidance | Covers email and storage, the student information system, learning platforms and classroom apps. New apps that hold learner data need approval first. Settings checked: sharing limits, MFA, admin accounts, data location and retention. |
| Control Class · Phase · Family · Priority | Technical · Protect · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Learner data ends up in unapproved or poorly set-up cloud apps |
| Category | Third-party management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.23 |
| Affected Assets | Cloud email and storage, learning platform, classroom apps |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | High: teachers sign up for free apps, and storage sharing is open to anyone with the link |
| Current Impact | High: learner data could be exposed publicly or held by unknown companies |
| Risk Assessment | If cloud services are adopted without approval or set up with open sharing, learner and staff data can be exposed or held by providers the school has never checked. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.23 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, heads of department |
| Mitigation Percent | 40 |
| Current Solution | Teachers choose their own apps; file sharing open to anyone with the link. |
| Security Requirements | An approved app list; an approval step for new apps that hold learner data; sharing limited to the school by default; MFA for admin accounts; an exit plan for each core service. |
| Security Recommendations | Review the storage admin console's sharing report each term. |
| Mitigation controls | A.5.23 Information security for use of cloud services |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.23 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly cloud settings check |
| Control Name | Information security for use of cloud services (A.5.23) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that cloud services are approved and securely set up. |
| Approximate Time | 2 hours |
| Tags | cloud, saas |

**Test Steps**

1. Export the list of apps connected to school accounts from the email admin console.
2. Compare it with the approved app list.
3. Check the default sharing setting for school storage.
4. Run the external sharing report and review files shared publicly.

**Expected Results** (the pass criteria)

- Every connected app that holds learner data is approved.
- Default sharing is limited to the school.
- No Confidential file is shared publicly.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The connected apps export and comparison.
- A screenshot of sharing settings.
- The sharing report with actions taken.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| New app requests | As they come in | Head of IT | Outside SimpleRisk (approval record) |
| Settings check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Approved list review | Once a year | Head of IT and heads of department | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
