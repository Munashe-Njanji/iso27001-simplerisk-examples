# A.8.23 Web filtering

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools must protect children online.** Filtering harmful content is a safeguarding duty.
- **It blocks malicious sites too.** Many infections start with a bad link.
- **Filters can be tested.** Test sites show whether categories are blocked.

## The control

In plain words, A.8.23 asks the organisation to manage access to external websites to reduce exposure to malicious content. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Web filtering |
| Control Long Name | Filtered internet for learners and staff |
| Control Number | A.8.23 |
| Control Description | Internet access on school networks is filtered to block malicious, illegal and age-inappropriate content, with different settings for learners and staff. |
| Supplemental Guidance | Filtering at the router or through a DNS filtering service. Learner profile blocks adult content, gambling, malware and phishing. Staff profile blocks malware and phishing. Requests to unblock go through IT with a reason. |
| Control Class · Phase · Family · Priority | Technical · Protect · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 60 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Learners reach harmful sites or users reach malicious sites |
| Category | Network security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.23 |
| Affected Assets | School internet connection, learner and staff devices |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | External |
| Risk Scoring Method | Classic |
| Current Likelihood | High: no filtering on the learner Wi-Fi |
| Current Impact | High: harm to learners and malware infections |
| Risk Assessment | Without web filtering, learners can reach harmful content and any user can open malicious sites, creating safeguarding concerns and malware infections. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.23 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (a free or education DNS filter) |
| Mitigation Owner · Team | Head of IT · IT, safeguarding lead |
| Mitigation Percent | 60 |
| Current Solution | No filtering; occasional manual blocks on the router. |
| Security Requirements | A DNS filtering service on all school networks; separate learner and staff profiles; an unblock request route; filter reports reviewed monthly. |
| Security Recommendations | Share filter reports with the safeguarding lead each month. |
| Mitigation controls | A.8.23 Web filtering |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.23 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Monthly web filter test |
| Control Name | Web filtering (A.8.23) |
| Tester · Additional Stakeholders | Head of IT · safeguarding lead |
| Schedule · Test Frequency | Interval · 30 days |
| Audit Lead-In Days | 5 |
| Objective | Show that filtering blocks the agreed categories on each network. |
| Approximate Time | 1 hour |
| Tags | web-filter, safeguarding |

**Test Steps**

1. From the learner Wi-Fi, open the filter provider's test pages for adult content, malware and phishing.
2. From the staff network, open the malware and phishing test pages.
3. Review the month's block report and unblock requests.

**Expected Results** (the pass criteria)

- All learner test categories are blocked.
- Staff malware and phishing tests are blocked.
- Every unblock has a recorded reason.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Screenshots of the block pages.
- The month's filter report.
- The unblock request log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Unblock requests | As they come in | IT | Outside SimpleRisk (request log) |
| Filter test (the audit) | Every 30 days, raised 5 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Category review | Once a year, with the safeguarding lead | Head of IT and safeguarding lead | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
