# A.5.6 Contact with special interest groups

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Small IT teams learn from peers.** Other schools face the same problems.
- **Forums share warnings early.** Scams aimed at schools spread fast.
- **Membership is easy to show.** A list of groups and notes from meetings.

## The control

In plain words, A.5.6 asks the organisation to keep contact with special interest groups, security forums and professional associations. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Contact with special interest groups |
| Control Long Name | The Head of IT belongs to security and school IT groups |
| Control Number | A.5.6 |
| Control Description | The Head of IT belongs to at least one school IT network and one security forum, and shares useful information with leadership. |
| Supplemental Guidance | Examples: a local schools IT group, a professional association chapter, a national CERT mailing list, vendor user groups. Useful items are noted and passed on. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 20 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | The school misses warnings and good practice from peers |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.6 |
| Affected Assets | Security programme |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: the Head of IT works in isolation |
| Current Impact | Low: slower response to new threats |
| Risk Assessment | Without contact with peer groups, the school learns about new scams and good practice late, after others have been hit. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.6 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (membership fees if any) |
| Mitigation Owner · Team | Head of IT |
| Mitigation Percent | 20 |
| Current Solution | No memberships. |
| Security Requirements | Join at least two groups; keep a short log of useful items shared. |
| Security Recommendations | Offer to host a local schools IT meeting once a year. |
| Mitigation controls | A.5.6 Contact with special interest groups |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.6 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual group membership check |
| Control Name | Contact with special interest groups (A.5.6) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that the school is connected to peer groups. |
| Approximate Time | 30 minutes |
| Tags | community, peers |

**Test Steps**

1. List current memberships.
2. Check the log of items shared this year.

**Expected Results** (the pass criteria)

- At least two active memberships.
- At least one useful item shared each term.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The membership list.
- The shared items log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Group participation | Ongoing | Head of IT | Outside SimpleRisk (log) |
| Annual group membership check (the audit) | Every 365 days, raised 30 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Headteacher | Risk Management → Perform Reviews |
| Membership review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
