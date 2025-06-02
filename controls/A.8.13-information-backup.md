# A.8.13 Information backup

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Every school depends on it.** Marks, exam entries, timetables and finance records all live in a few systems, and losing one in the middle of an exam season is a real and familiar risk.
- **Its evidence is concrete.** A backup either restores or it does not, so the test can have clear pass criteria.
- **It touches the whole organisation.** The data owners are the exams office, the bursar and heads of department.

## The control

In plain words, A.8.13 asks the organisation to keep backup copies of its information, software and systems, to follow an agreed backup policy, and to test those copies regularly. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Information backup |
| Control Long Name | Backup copies are kept and restore-tested |
| Control Number | A.8.13 |
| Control Description | Critical school data is backed up daily under the backup policy, with one copy kept off site, and restores are tested on a schedule. |
| Supplemental Guidance | Covers the student information system, exams office files and finance system. Recovery target: back in use within one working day, losing no more than one day of data. |
| Control Class · Phase · Family · Priority | Technical · Recover · Technological · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 60 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Critical school data cannot be restored after loss |
| Category | Business continuity |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.8.13 |
| Affected Assets | Student information system, exams office files, finance system |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | System |
| Risk Scoring Method | Classic |
| Current Likelihood | Medium: one copy on one drive, open to theft, fire, drive failure or ransomware reaching it |
| Current Impact | Very High: lost exam entries or results near a deadline cannot be rebuilt by hand |
| Risk Assessment | If the server fails, is stolen or is hit by ransomware, the school may lose marks and exam records with no tested way to recover them, which would disrupt reporting and exam administration. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.8.13 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (an encrypted cloud backup service and one external drive) |
| Mitigation Owner · Team | Head of IT · IT, with the exams officer and bursar as data owners |
| Mitigation Percent | 60 |
| Current Solution | Nightly copy to one USB drive in the server room; never restore-tested. |
| Security Requirements | Daily automated backup of the three systems; one encrypted off-site copy; backup alerts reach the Head of IT; a restore test each term, and before each exam series. |
| Security Recommendations | Keep one copy offline or immutable so ransomware cannot reach it; write a one-page restore procedure that someone other than the Head of IT can follow. |
| Mitigation controls | A.8.13 Information backup |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.8.13 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly restore test: critical school data |
| Control Name | Information backup (A.8.13) |
| Tester · Additional Stakeholders | Head of IT · exams officer, bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that each critical system can be restored from backup within the recovery targets. |
| Approximate Time | 3 hours |
| Tags | backup, recovery, exam-readiness |

**Test Steps**

1. Export the backup job report for the last 30 days and note any failed nights.
2. Pick one restore point per system: the student information system, the exams office files and the finance system.
3. Restore each one from the **off-site** copy into a test folder or test machine, not over live data, and time it.
4. Have the data owner open a sample (a class mark sheet, a candidate entry list, a recent receipt) and confirm it is complete and readable.
5. Record the restore point date, the time taken and the owner's confirmation.

**Expected Results** (the pass criteria)

- Backups succeeded on at least 28 of the last 30 nights, and each failure was followed up within one working day.
- All three systems restored from the off-site copy.
- Each restore finished within one working day, and the newest restore point was no more than one day old.
- Each data owner confirmed their sample in writing.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- The backup job report for the 30 days, named for the audit period.
- A restore log or screenshots showing date, source copy and time taken.
- The data owners' sign-off, by email or a short signed form.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Backup job alerts | Daily | Head of IT | Outside SimpleRisk (backup tool alerts) |
| Restore test (the audit) | Every 90 days, raised 14 days ahead, plus before each exam series | Head of IT, with data owners | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Control and policy review | Once a year, or after a major change such as a new system | Head of IT and senior leadership | Governance (control) and the backup policy document |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
