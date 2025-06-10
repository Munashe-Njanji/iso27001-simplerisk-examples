# A.7.2 Physical entry

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Schools are busy, open places.** Parents, visitors and contractors come and go all day.
- **Some rooms need tighter control.** The server room and the exam paper store.
- **Logs and keys give evidence.** Visitor and key logs can be sampled.

## The control

In plain words, A.7.2 asks the organisation to protect secure areas with appropriate entry controls and access points. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Physical entry |
| Control Long Name | Controlled entry to the server room and exam store |
| Control Number | A.7.2 |
| Control Description | The server room and exam paper store are locked, entry is limited to named people, and visitors sign in and are escorted. |
| Supplemental Guidance | Keys or codes held by named staff only, with a key register. The exam store follows the exam board's secure storage rules. Visitors sign in at reception, wear a badge and are escorted beyond reception. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Unauthorised people enter the server room or exam store |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.2 |
| Affected Assets | Server room, exam paper store |
| Owner | Exams officer (the Owner's Manager is the bursar) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: keys are shared and the server room is sometimes left open |
| Current Impact | Very High: theft of the server or exam papers would be severe |
| Risk Assessment | If entry is not controlled, someone could tamper with or steal the server or exam papers, disrupting the school or compromising an exam series. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.2 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (locks and a key register) |
| Mitigation Owner · Team | Exams officer · Head of IT, bursar |
| Mitigation Percent | 50 |
| Current Solution | Server room keys held by several staff; no register; visitors walk in unescorted. |
| Security Requirements | Locks on both rooms; a key register; named key holders only; visitor sign-in and badges; an entry log for the exam store. |
| Security Recommendations | Change locks or codes when a key holder leaves. |
| Mitigation controls | A.7.2 Physical entry |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.2 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly physical entry check |
| Control Name | Physical entry (A.7.2) |
| Tester · Additional Stakeholders | Exams officer · bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that only named people can enter secure areas and visitors are controlled. |
| Approximate Time | 1 hour |
| Tags | physical, entry, exams |

**Test Steps**

1. Check that both rooms are locked during an unannounced visit.
2. Count keys and compare with the register.
3. Sample 10 entries from the visitor log for badge and escort details.
4. Check the exam store entry log against the exam timetable.

**Expected Results** (the pass criteria)

- Both rooms locked.
- All keys accounted for and held by named people.
- All 10 visitor entries complete.
- Every exam store entry has a reason.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The check notes with date and time.
- The key register.
- Copies of the sampled logs.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Visitor sign-in | Daily | Reception | Outside SimpleRisk (visitor log) |
| Entry check (the audit) | Every 90 days, raised 14 days ahead, plus before each exam series | Exams officer | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Bursar | Risk Management → Perform Reviews |
| Control review | Once a year, or after any break-in | Senior leadership | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
