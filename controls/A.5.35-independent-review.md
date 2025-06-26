# A.5.35 Independent review of information security

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Owners grade their own work.** An outside view catches what they miss.
- **It does not need to be expensive.** A peer from another school can review.
- **Findings feed the risk register.** Each finding becomes a tracked risk.

## The control

In plain words, A.5.35 asks the organisation to have its approach to information security reviewed independently at planned intervals or when significant changes occur. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Independent review of information security |
| Control Long Name | A yearly review by someone outside the security team |
| Control Number | A.5.35 |
| Control Description | The school's security programme is reviewed once a year by someone independent of the people who run it, and findings are tracked. |
| Supplemental Guidance | Reviewer can be an external consultant, a peer school's IT lead, or the board's audit member. Scope covers policies, risk register and a sample of control tests. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Weaknesses go unnoticed because no one checks independently |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.35 |
| Affected Assets | Security programme |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: only the Head of IT reviews security |
| Current Impact | Medium: blind spots persist |
| Risk Assessment | Without independent review, the people running security mark their own work, and blind spots stay hidden until an incident exposes them. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.35 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (a peer reviewer's time) |
| Mitigation Owner · Team | Headteacher · board |
| Mitigation Percent | 30 |
| Current Solution | No independent review. |
| Security Requirements | A yearly review with set scope; a written report; findings entered as risks or actions. |
| Security Recommendations | Swap reviews with another school. |
| Mitigation controls | A.5.35 Independent review of information security |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.35 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual independent review |
| Control Name | Independent review of information security (A.5.35) |
| Tester · Additional Stakeholders | Headteacher · board chair |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that an independent review took place and findings are tracked. |
| Approximate Time | 1 day |
| Tags | independent-review, audit |

**Test Steps**

1. Confirm the reviewer is independent of the security team.
2. Obtain the report.
3. Check every finding is in SimpleRisk as a risk or action with an owner.

**Expected Results** (the pass criteria)

- An independent review took place in the last 12 months.
- Every finding is tracked.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The review report.
- SimpleRisk risk IDs for findings.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Finding follow-up | Termly | Headteacher | Outside SimpleRisk (action tracker) |
| Annual independent review (the audit) | Every 365 days, raised 30 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Scope review | Once a year | Headteacher and board | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
