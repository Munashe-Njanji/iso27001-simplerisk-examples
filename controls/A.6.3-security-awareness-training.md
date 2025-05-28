# A.6.3 Information security awareness, education and training

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Most incidents start with a person.** A phishing email or a mislaid mark sheet.
- **School staff are educators, not IT specialists.** Short, regular training changes habits.
- **It produces clear numbers.** Training completion and phishing results are easy to track.

## The control

In plain words, A.6.3 asks the organisation to give its people appropriate security awareness, education and training, with regular updates on relevant policies. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security awareness, education and training |
| Control Long Name | All staff are trained when they join and once a year |
| Control Number | A.6.3 |
| Control Description | All staff complete security awareness training when they join and once a year, with short reminders during the year. |
| Supplemental Guidance | Covers phishing, passwords and multi-factor authentication, handling learner data, clear desk, exam confidentiality and how to report an incident. A training record is kept for each staff member. |
| Control Class · Phase · Family · Priority | Administrative · Protect · People · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Staff fall for phishing or mishandle data through lack of awareness |
| Category | People |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.6.3 |
| Affected Assets | Staff email, learner data, exam materials |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: no training, and phishing emails reach staff every week |
| Current Impact | High: one stolen login can expose email and learner data |
| Risk Assessment | Without training, staff are more likely to open phishing emails, reuse passwords, or share learner data carelessly, which can lead to account takeover or a data breach. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.6.3 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · senior leadership |
| Mitigation Percent | 30 |
| Current Solution | No training; occasional warning emails after an incident. |
| Security Requirements | An induction module for new staff; a 30-minute session each year; a one-page reminder each term; a phishing simulation each term; a training register. |
| Security Recommendations | A tailored session for the exams office and finance; thank staff publicly when they report phishing. |
| Mitigation controls | A.6.3 Information security awareness, education and training |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.6.3 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly awareness check |
| Control Name | Information security awareness, education and training (A.6.3) |
| Tester · Additional Stakeholders | Head of IT · deputy head |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that staff are trained and that it shows in their behaviour. |
| Approximate Time | 2 hours |
| Tags | awareness, training, phishing |

**Test Steps**

1. Compare the training register with the current staff list.
2. Check that each new joiner this term finished induction within two weeks of starting.
3. Get the results of this term's phishing simulation.
4. Ask five staff at random how they would report a suspicious email.

**Expected Results** (the pass criteria)

- At least 90% of current staff trained in the last 12 months.
- Every new joiner trained within two weeks.
- Phishing click rate below the target you set from your first simulation, or lower than last term.
- At least four of the five staff know the reporting route.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The training register export.
- The phishing simulation report for the term.
- Attendance sheets and the staff check notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Induction training | Within two weeks of each new joiner starting | Head of IT | Outside SimpleRisk (training register) |
| Awareness check (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Training content review | Once a year | Head of IT and senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
