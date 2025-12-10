# A.5.5 Contact with authorities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Incidents often need outside help or notice.** Police, the data protection regulator, the exam board.
- **Searching for numbers during an incident wastes time.** A ready list saves the first hour.
- **It is quick to set up and check.** A short contact list with a review date.

## The control

In plain words, A.5.5 asks the organisation to establish and maintain contact with relevant authorities. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Contact with authorities |
| Control Long Name | A current list of authorities and when to contact them |
| Control Number | A.5.5 |
| Control Description | The school keeps a current list of authorities to contact about security incidents, with named people who make contact and the situations that require it. |
| Supplemental Guidance | Contacts: police cybercrime unit, data protection regulator (POTRAZ in Zimbabwe), exam board, ministry of education, insurer, internet provider. Each entry has a phone, email and the trigger for contacting them. |
| Control Class · Phase · Family · Priority | Administrative · Respond · Organisational · Low |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 20 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | The school cannot reach the right authority quickly in an incident |
| Category | Incident management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.5 |
| Affected Assets | Incident response |
| Owner | Deputy head (the Owner's Manager is the headteacher) |
| Risk Source | Process |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: contacts are found by searching when needed |
| Current Impact | Medium: late notification can mean penalties or lost help |
| Risk Assessment | Without a current contact list, the school may notify authorities late or not at all, missing legal deadlines or support during an incident. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.5 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Deputy head · office |
| Mitigation Percent | 20 |
| Current Solution | No list; contacts looked up when needed. |
| Security Requirements | A contact list in the incident plan; a named person for each contact; a review date. |
| Security Recommendations | Keep a printed copy with the incident plan in case systems are down. |
| Mitigation controls | A.5.5 Contact with authorities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.5 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly authority contacts check |
| Control Name | Contact with authorities (A.5.5) |
| Tester · Additional Stakeholders | Deputy head · office |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that the contact list is current and usable. |
| Approximate Time | 30 minutes |
| Tags | authorities, incident |

**Test Steps**

1. Check the list's review date.
2. Phone or email two contacts to confirm the details work.
3. Check the printed copy is with the incident plan.

**Expected Results** (the pass criteria)

- The list was reviewed within the term.
- Both checked contacts are correct.
- The printed copy is present.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The dated contact list.
- Notes of the two checks.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Contact updates | When a contact changes | Office | Outside SimpleRisk (contact list) |
| Termly authority contacts check (the audit) | Every 90 days, raised 14 days ahead | Deputy head | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| List review | Once a year | Deputy head | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
