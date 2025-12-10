# A.5.31 Legal, statutory, regulatory and contractual requirements

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools answer to several rulebooks.** Data protection law, exam board rules, education regulations, contracts.
- **Rules change.** A register keeps track of what applies.
- **It is the basis for compliance work.** Other controls trace back to these requirements.

## The control

In plain words, A.5.31 asks the organisation to identify, document and keep up to date the legal, statutory, regulatory and contractual requirements that apply to information security. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Legal, statutory, regulatory and contractual requirements |
| Control Long Name | A register of the rules that apply to school information |
| Control Number | A.5.31 |
| Control Description | The school keeps a register of laws, regulations, exam board rules and contracts that set information security requirements, with an owner for each. |
| Supplemental Guidance | Entries: data protection law (in Zimbabwe, the Cyber and Data Protection Act [Chapter 12:07] and SI 155 of 2024), exam board instructions for conducting exams, education ministry requirements, key supplier contracts. Each lists the main requirements and the controls that meet them. |
| Control Class · Phase · Family · Priority | Administrative · Identify · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | The school breaks a rule it did not know applied |
| Category | Compliance |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.31 |
| Affected Assets | All school information |
| Owner | Headteacher (the Owner's Manager is the board chair) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: requirements are known informally |
| Current Impact | High: penalties, exam centre sanctions or contract breaches |
| Risk Assessment | If the school does not track its legal and contractual requirements, it may breach them without knowing, facing penalties or exam board sanctions. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.31 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Headteacher · data protection lead, exams officer, bursar |
| Mitigation Percent | 30 |
| Current Solution | No register; owners know some rules. |
| Security Requirements | A requirements register with owners; links to controls; a yearly review and a check when rules change. |
| Security Recommendations | Subscribe to exam board and regulator updates. |
| Mitigation controls | A.5.31 Legal, statutory, regulatory and contractual requirements |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.31 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual requirements review |
| Control Name | Legal, statutory, regulatory and contractual requirements (A.5.31) |
| Tester · Additional Stakeholders | Headteacher · data protection lead |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that the register is complete and current. |
| Approximate Time | 2 hours |
| Tags | legal, regulatory, compliance |

**Test Steps**

1. Review each register entry for changes this year.
2. Check the latest exam board instructions are referenced.
3. Check each requirement maps to at least one control.

**Expected Results** (the pass criteria)

- Every entry reviewed this year.
- Current exam board instructions referenced.
- Every requirement maps to a control.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The dated register.
- Mapping extract.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Rule change watch | When updates arrive | Owners | Outside SimpleRisk (register) |
| Annual requirements review (the audit) | Every 365 days, raised 30 days ahead | Headteacher | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Register review | Once a year | Headteacher | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
