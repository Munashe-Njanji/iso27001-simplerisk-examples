# A.5.37 Documented operating procedures

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Small IT teams depend on one person.** If they are away, nobody knows how things work.
- **Exam periods need repeatable steps.** Entries, results download and backups.
- **Written steps can be tested.** Someone else follows them.

## The control

In plain words, A.5.37 asks the organisation to document operating procedures for information processing facilities and make them available to the people who need them. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Documented operating procedures |
| Control Long Name | Key IT and exam tasks have written steps |
| Control Number | A.5.37 |
| Control Description | Critical routine tasks have short written procedures that someone other than the usual person can follow. |
| Supplemental Guidance | Procedures: backup and restore, user creation and removal, exam entry submission, results download, Wi-Fi password change, server restart. Kept in a shared folder with a printed copy. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · Medium |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 30 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Critical tasks fail when the usual person is away |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.37 |
| Affected Assets | IT operations, exam administration |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: procedures exist only in one person's head |
| Current Impact | Medium: delays or errors in backups and exam tasks |
| Risk Assessment | If procedures are not written down, critical tasks stop or go wrong when the usual person is absent or leaves. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.37 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Minor |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, exams officer |
| Mitigation Percent | 30 |
| Current Solution | No written procedures. |
| Security Requirements | One-page procedures for each critical task; a review date on each; a printed copy. |
| Security Recommendations | Have a colleague follow each new procedure once to test it. |
| Mitigation controls | A.5.37 Documented operating procedures |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.37 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly procedure walk-through |
| Control Name | Documented operating procedures (A.5.37) |
| Tester · Additional Stakeholders | Head of IT · exams officer |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that procedures exist, are current and can be followed by someone else. |
| Approximate Time | 1 hour |
| Tags | procedures, operations |

**Test Steps**

1. List critical tasks and check each has a procedure.
2. Have a colleague follow one procedure without help.
3. Check review dates.

**Expected Results** (the pass criteria)

- Every critical task has a procedure.
- The colleague completed the task.
- No procedure is past its review date.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The procedure list.
- Walk-through notes.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Procedure updates | When a process changes | Owners | Outside SimpleRisk (procedure folder) |
| Termly procedure walk-through (the audit) | Every 90 days, raised 14 days ahead | Head of IT | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Procedure set review | Once a year | Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
