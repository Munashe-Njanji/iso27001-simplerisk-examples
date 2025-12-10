# A.5.24 Information security incident management planning and preparation

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Incidents will happen.** Phishing, a lost laptop or a leaked exam paper are all realistic in a school year.
- **The first hour decides the damage.** Staff need to know who to tell and what to do.
- **It is testable without a real incident.** A tabletop exercise gives clear evidence.

## The control

In plain words, A.5.24 asks the organisation to plan and prepare for handling security incidents, with defined roles, processes and responsibilities. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information security incident management planning and preparation |
| Control Long Name | A written incident plan with named roles and a reporting route |
| Control Number | A.5.24 |
| Control Description | The school has a written incident response plan with roles, contacts and reporting routes, and staff know how to report an incident. |
| Supplemental Guidance | The plan covers phishing, lost devices, ransomware, data breaches and exam paper leaks. It names an incident lead and a deputy, escalation to the headteacher, and when to inform parents, the regulator and the exam board. In Zimbabwe a personal data breach goes to POTRAZ within 24 hours (SI 155 of 2024). |
| Control Class · Phase · Family · Priority | Administrative · Respond · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Incidents are handled late or badly because nobody owns the response |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.24 |
| Affected Assets | All school systems and records |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: incidents are reported informally, but serious ones are not frequent |
| Current Impact | High: a slow response to ransomware or a breach multiplies the harm and can miss legal or exam board deadlines |
| Risk Assessment | Without a plan, staff do not know who to tell or what to do, so incidents grow, evidence is lost, and required notifications to parents, the regulator or the exam board are late. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.24 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · senior leadership, with the Head of IT |
| Mitigation Percent | 50 |
| Current Solution | No written plan; incidents reported to whoever is around. |
| Security Requirements | A one-page plan; one reporting email address and phone number; an incident log; a contact list for the regulator, exam board and insurer; a staff briefing each year. |
| Security Recommendations | A tabletop exercise once a year; a short review after every real incident. |
| Mitigation controls | A.5.24 Information security incident management planning and preparation |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.24 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Annual incident tabletop exercise |
| Control Name | Information security incident management planning and preparation (A.5.24) |
| Tester · Additional Stakeholders | Deputy head · Head of IT, exams officer |
| Schedule · Test Frequency | Interval · 365 days |
| Audit Lead-In Days | 30 |
| Objective | Show that leaders follow the plan and that staff know how to report. |
| Approximate Time | 2 hours |
| Tags | incident, tabletop |

**Test Steps**

1. Run a 60-minute tabletop exercise with leadership on one scenario, such as ransomware in the week before exams.
2. Time how long it takes the group to name the incident lead and open the plan.
3. Check two entries on the contact list by phoning or emailing them.
4. Ask five staff at random how they would report an incident.
5. Check that every incident in the log this year is closed with a note, or still open with an owner.

**Expected Results** (the pass criteria)

- The group names the incident lead and follows the plan within 15 minutes.
- Both checked contacts are current.
- At least four of the five staff give the correct reporting route.
- Every logged incident is closed with a note or open with an owner.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- Exercise notes with date and attendance.
- The plan's current version and date.
- The staff check notes and an export of the incident log.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Incident log | Each incident, as it happens | Incident lead | Outside SimpleRisk (the incident log) |
| Tabletop exercise (the audit) | Every 365 days, raised 30 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Plan review | Once a year, and after every serious incident | Senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
