# A.5.15 Access control

*ISO/IEC 27001:2022 Annex A · worked example in SimpleRisk Core · part of [the example set](../README.md)*

## Why this control

- **Shared logins are common in schools.** Two or three people often use one admin or office account.
- **Marks and exam data must be tightly held.** Who can change a mark or an exam entry matters at audit time.
- **Staff change roles often.** A teacher who becomes a head of department, or leaves, needs their access changed the same day.

## The control

In plain words, A.5.15 asks the organisation to set rules for who can reach which information and systems, based on business need, and to put those rules into practice. In SimpleRisk the control is entered under **Governance → Define Control Frameworks → Create Controls**.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Control Short Name | Access control |
| Control Long Name | Access is granted by role and removed when people leave |
| Control Number | A.5.15 |
| Control Description | Access to school systems is granted by role, approved by the data owner, and removed when a person leaves or changes role. |
| Supplemental Guidance | Covers the student information system, exams office files, finance, email and shared drives. Roles: teacher, head of department, exams office, finance, admin, IT. No shared accounts on systems that hold learner or exam data. |
| Control Class · Phase · Family · Priority | Administrative · Protect · Organisational · High |
| Mapped Control Frameworks | ISO/IEC 27001:2022, mapped by Add Mapping |
| Mitigation Percent | 50 |

## The linked risk

Entered under **Risk Management → Submit Risk**, with Classic scoring.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Subject | Staff keep or gain access to data they should not see |
| Category | Access management |
| Site/Location | Main campus |
| Control Regulation · Control Number | ISO/IEC 27001:2022 · A.5.15 |
| Affected Assets | Student information system, exams office files, finance system, email |
| Owner | Head of IT (the Owner's Manager is the deputy head) |
| Risk Source | People |
| Risk Scoring Method | Classic |
| Current Likelihood | High: shared passwords, leavers not removed on the day, and role changes not updated |
| Current Impact | High: marks could be changed or learner data exposed, with no way to tell who did it |
| Risk Assessment | If access is not tied to roles and removed promptly, former or current staff can view or change marks, exam entries or finance records without authority, and shared accounts hide who did it. |

## The mitigation plan

Planned on the risk's **Mitigation** tab, with A.5.15 attached in the Mitigation controls card so a failed test shows against this risk.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Planning Strategy | Mitigate |
| Planned Mitigation Date | End of the current term |
| Mitigation Effort | Considerable |
| Mitigation Cost | Your lowest cost range (staff time) |
| Mitigation Owner · Team | Head of IT · IT, with data owners in each office |
| Mitigation Percent | 50 |
| Current Solution | Accounts created on request by email, removed when someone remembers; two shared admin logins. |
| Security Requirements | A role matrix approved by the headteacher; a joiner, mover and leaver form signed by the line manager; leavers disabled on their last working day; shared accounts removed from learner, exam and finance systems. |
| Security Recommendations | Data owners review their users each term; IT staff use a separate admin account for admin work. |
| Mitigation controls | A.5.15 Access control |

## The compliance test

Defined under **Compliance → Define Tests**, against the A.5.15 control.

| Field in SimpleRisk | Entry for this example |
| --- | --- |
| Test Name | Termly user access review |
| Control Name | Access control (A.5.15) |
| Tester · Additional Stakeholders | Head of IT · exams officer, bursar |
| Schedule · Test Frequency | Interval · 90 days |
| Audit Lead-In Days | 14 |
| Objective | Show that only current staff have access, and only what their role needs. |
| Approximate Time | 3 hours |
| Tags | access, joiners-leavers |

**Test Steps**

1. Export the user lists from the student information system, finance system and email.
2. Compare them with the current staff list from HR or the office.
3. For each leaver this term, check the date their accounts were disabled.
4. Pick 10 users and check their access against the role matrix.
5. Search each system for shared or generic accounts.

**Expected Results** (the pass criteria)

- No active account belongs to a leaver.
- Every leaver was disabled within one working day of leaving.
- All 10 sampled users match the role matrix, or the difference has a recorded approval.
- No shared accounts exist on the learner, exam or finance systems.

Any missed criterion means **Fail**. A test that could not be run at all is **Inconclusive**.

**Evidence to upload on the audit**

- User list exports from each system, dated within the audit window.
- The term's leavers list with disable dates.
- Each data owner's signed confirmation of their review.

If the result is Fail, link the audit to the risk above so the failure shows on the risk register.

## Review cadence

| What | How often | Who | Where |
| --- | --- | --- | --- |
| Joiner, mover and leaver changes | On the day of the change | IT | Outside SimpleRisk (the form and each system) |
| Access review (the audit) | Every 90 days, raised 14 days ahead | Head of IT, with data owners | Compliance → Manage Audits (Active Audits) |
| Risk management review | As the risk's Next Review Date sets it, at least each term | Deputy head | Risk Management → Perform Reviews |
| Role matrix review | Once a year, or when the staff structure changes | Headteacher and Head of IT | Governance (control) |

## Entering it in SimpleRisk

Follow the [eight steps in the README](../README.md#entering-an-example-in-simplerisk), using the tables above. For a portfolio, screenshot the control, the mitigation, the test and the first audit.
