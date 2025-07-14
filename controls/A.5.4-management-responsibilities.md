# A.5.4 Management responsibilities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Staff follow what leaders do.** If leaders skip the rules, so does everyone else.
- **Leaders set time and budget.** Security needs both.
- **Minutes show commitment.** Board and leadership records are clear evidence.

## The control

In plain words, A.5.4 asks management to require all staff to apply information security in line with the organisation's policies and procedures. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Management responsibilities |
| Control Long Name | Leaders require and support security across the school |
| Control Number | A.5.4 |
| Control Description | The headteacher and senior leaders require staff to follow security policies, follow them themselves, and review security at leadership meetings each term. |
| Supplemental Guidance | Security is a standing item at senior leadership meetings each term and at the board once a year. Leaders complete the same training as staff and back the Head of IT when rules are enforced. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Security is treated as an IT matter, not a school priority |
| Category | Governance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.4 |
| Affected Assets | Security programme |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: security is rarely discussed by leadership |
| Current Impact | Medium: controls lack time, budget and backing |
| Risk Assessment | If leaders do not require and support security, staff treat it as optional and controls lack the time and money to work. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.4 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (leadership time) |
| Mitigation Owner · Team | Headteacher · senior leadership |
| Mitigation Percent | 30 |
| Current Solution | Security raised only after incidents. |
| Security Requirements | A termly agenda item; a yearly board report; leaders complete training. |
| Security Recommendations | Share one security metric at each staff briefing. |
| Mitigation controls | A.5.4 Management responsibilities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.4 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly leadership review check |
| Control Name | Management responsibilities (A.5.4) |
| Tester · Additional Stakeholders | Headteacher · board chair |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that leaders review and support security. |
| Approximate Time | 30 minutes |
| Tags | leadership, governance |

**Test Steps**

1. Check senior leadership minutes for the security item.
2. Check leaders' training records.
3. Check the board received a yearly report.

**Expected Results** (the pass criteria)

- Security was discussed at a leadership meeting this term.
- All leaders are trained.
- The yearly board report exists.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Minutes extracts.
- Training records.
- The board report.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Agenda item | Each term | Headteacher | Outside SimpleRisk (minutes) |
| Termly leadership review check (the audit) | Every 90 days, raised 14 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least once a year | Board chair | Risk Management → Perform Reviews |
| Leadership commitment review | Once a year | Board | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
