# A.7.3 Securing offices, rooms and facilities

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Offices hold sensitive files.** The bursary, HR and the exams office.
- **Doors are left open.** Busy staff prop them open.
- **Room checks are quick.** A walk-round after school.

## The control

In plain words, A.7.3 asks the organisation to design and put in place physical security for offices, rooms and facilities. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Securing offices, rooms and facilities |
| Control Long Name | Offices with sensitive information locked when empty |
| Control Number | A.7.3 |
| Control Description | Offices holding sensitive information are locked when unattended, and signs do not advertise what they contain. |
| Supplemental Guidance | Covers the bursary, HR office, exams office and headteacher's office. Doors self-close or are locked by the last person out. No 'exam papers' or 'cash' signs. |
| Control Class · Phase · Family · Priority | Physical · Protect · Physical · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 40 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Unattended offices are entered by unauthorised people |
| Category | Physical security |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.7.3 |
| Affected Assets | Bursary, HR office, exams office |
| Owner | Bursar (the Owner's Manager is the headteacher) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: doors left open during breaks |
| Current Impact | Medium: files seen or taken |
| Risk Assessment | If offices are left open, learners or visitors can see or take sensitive files and equipment. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.7.3 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Trivial |
| Mitigation Cost | Your lowest cost range (door closers if needed) |
| Mitigation Owner · Team | Bursar · office staff |
| Mitigation Percent | 40 |
| Current Solution | Office doors propped open all day. |
| Security Requirements | Lock-when-empty rule; door closers; neutral signs. |
| Security Recommendations | Add office doors to the end-of-day check (A.7.7). |
| Mitigation controls | A.7.3 Securing offices, rooms and facilities |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.7.3 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly office security check |
| Control Name | Securing offices, rooms and facilities (A.7.3) |
| Tester · Additional Stakeholders | Bursar · exams officer |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that sensitive offices are locked when empty. |
| Approximate Time | 30 minutes |
| Tags | offices, physical |

**Test Steps**

1. Check sensitive offices at break time and after school.
2. Check door signs.

**Expected Results** (the pass criteria)

- All sensitive offices locked when empty.
- No revealing signs.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The check sheet.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Lock-up | Daily | Office staff | Outside SimpleRisk (end-of-day check) |
| Termly office security check (the audit) | Every 90 days, raised 14 days ahead | Bursar | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least twice a year | Headteacher | Risk Management → Perform Reviews |
| Control review | Once a year | Bursar | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
